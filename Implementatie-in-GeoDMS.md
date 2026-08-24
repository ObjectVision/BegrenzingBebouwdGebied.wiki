# Implementatie in GeoDMS

## Configuratiestructuur

```
cfg/main.dms                        container BegrenzingBebouwdGebied (includes)
├── Units.dms                       m, ha, m2
├── Geography.dms                   rdc_meter, rdc_10m, StudyArea-vensters
├── ModelParameters.dms             peiljaar + rekengebied  ← hier stel je de run in
├── Classifications.dms
│   └── Classifications/BBG.dms     jaartal-schakelaar CBSKlasse + Hoofdklassen
│       ├── BBG/CBSKlasse.dms       CBS-indeling t/m 2017
│       └── BBG/CBSKlasse2020.dms   NBBG-indeling 2020/2022
├── SourceData.dms                  BBG-bronreeksen + verhardingskaart
├── Analysis.dms                    de methodiek: Stap0 … Resultaat
├── ConfigSettings.dms
└── ExportSettings.dms
```

## Een run instellen

Alles wordt gestuurd door twee parameters in `ModelParameters.dms`:

```
parameter<string> StudyAreaName := 'NL';      // of 'Amsterdam'
parameter<string> BBG_Year      := '2012';
```

`BBG_Year` stuurt drie dingen tegelijk:

* welke klassekolom uit het bronbestand wordt gelezen (`CBSKlasse_rel_<jaar>`);
* welke bronreeks (t/m 2017 het mutatiebestand 1996–2017, vanaf 2020 de NBBG-reeks);
* welke classificatieversie (2010-indeling dan wel NBBG-indeling) en welke verhardingskaart.

Nieuwe rekengebieden voeg je toe in `Geography.dms` als container met `x_min`/`x_max`/`y_min`/`y_max`.

## Draaien

```
"C:\Program Files\ObjectVision\GeoDms20.12.0.m\GeoDmsRun.exe" ^
    /LC:\temp\bg2012.log cfg\main.dms /Analysis/Resultaat/Export_gpkg
```

Het resultaat komt in `%LocalDataDir%/BegrenzingBebouwdGebied/BG<jaar>_<studyarea>.gpkg`.

Twee valkuilen bij het draaien:

* **Reken altijd een item met storage door** (zoals `Export_gpkg`). Vraag je een item zónder storage op, dan "voltooit" GeoDmsRun in 0 seconden zonder iets te berekenen — dat lijkt succes maar is het niet.
* Gebruik PowerShell of cmd, geen Git Bash: die laatste verminkt de `/Analysis/...`-itempaden tot bestandspaden.

Naast het eindresultaat zijn er twee QA-exports voor diagnose: `Export_QA_Infra_binnen_closing` (welke infrastructuur stap 4 toevoegt) en `Export_QA_KleineEnclaves` (welke gaten stap 5 opvult).

## Rekentijden

| Gebied | Peiljaar | Tijd | Geheugen |
|---|---|---|---|
| Amsterdam-venster (28 × 22 km) | elk | 1 – 5 minuten | ~2,5 GB |
| Nederland | 2012 (BBG-reeks) | ~4,5 uur | ~11 GB piek |
| Nederland | 2022 (NBBG-reeks) | ~9,5 uur | ~11 GB piek |

De landelijke run draait in één keer; de opdeling in kaartbladen uit het origineel was een beperking van ArcInfo uit 2004 en is niet overgenomen.

De NBBG-reeks is duurder dan de oudere BBG-reeks: het buitengebied telt daar 1,1 miljoen bronvlakken tegen 0,4 miljoen, vooral doordat het agrarisch gebied in drie klassen is gesplitst. Zie hieronder en bij [[Keuzes en afwijkingen]] wat daarvoor is gedaan.

## Rekenpatronen voor landsdekkende runs

Drie patronen bepalen of een landelijke run in uren of in dagen draait. Ze zijn alle drie ontdekt doordat een nationale run vastliep, en alle drie gevalideerd op het Amsterdam-venster (uitkomst tot op 0,1 ha gelijk).

### 1. Partitioneer aftrekkingen tegen een landsdekkende unie

Een bewerking tegen een unie-parameter (`geos_union_polygon` over alles) betekent dat elk van tienduizenden vlakken wordt afgetrokken van één multipolygoon met miljoenen coördinaten. Een eerste nationale run liep daarop na zes uur vast op geheugengebrek.

De oplossing: eerst `geos_overlay_polygon` om te bepalen wat elkaar *lokaal* raakt, dan een **gepartitioneerde** `geos_union_polygon(geometry, first_rel)`, en pas dan de aftrek per vlak:

```
unit<uint32> BG_x_Closing := geos_overlay_polygon(Buitengebied_bron/geometry
                                                , SamengesteldeBuffer_Primair/geometry);
attribute<rdc_meter> closing_lokaal   (Buitengebied_bron, poly)
    := geos_union_polygon(BG_x_Closing/geometry, BG_x_Closing/first_rel);
attribute<uint32>    NrClosingStukken (Buitengebied_bron)
    := pcount(BG_x_Closing/first_rel);
```

Vlakken zónder overlap gaan via een aparte selectie ongewijzigd door — een aftrek tegen een null-geometrie zou anders het hele vlak wissen. Dat is nodig in stap 1 en stap 4; in stap 5 niet, omdat elk vlak per definitie zichzelf overlapt.

### 2. Knip vóór je dissolvet, niet erna

Dit is het belangrijkste patroon. GeoDMS parallelliseert `geos_overlay_polygon` over **de datatiles van het eerste argument** — zie `geo/dll/src/BoostPolygon.cpp`:

```cpp
for (tile_id u = 0, ue = domain2Unit->GetNrTiles(); u != ue; ++u)   // sequentieel over arg2
    parallel_tileloop(domain1Unit->GetNrTiles(), [&](tile_id t)     // parallel over arg1
        { if (IsIntersecting(t, u, ...)) Calculate(...); });
```

Een tile is 65.536 elementen. De werkverdeling telt dus *objecten*, niet *geometrische complexiteit*. Een net-gedissolveerde laag is misschien een paar honderd features met miljoenen vertices: één tile, dus één thread, hoe zwaar het werk ook is.

Concreet gemeten in stap 1:

| formulering | tiles arg1 | duur |
|---|---|---|
| overlay op het **gedissolveerde** buitengebied | 1 | >10 uur, niet afgerond |
| overlay op de **losse bronvlakken**, dissolve erna | 2 | 5,5 minuut |

Semantisch identiek, want doorsnede en verschil distribueren over de unie: `dissolve({Aᵢ ∩ B}) = (∪Aᵢ) ∩ B`. Als bijvangst verdween de landsdekkende dissolve die er eerst aan voorafging.

Praktische vuistregels:

* zet de laag met de **meeste elementen** als eerste argument;
* overlay nooit rechtstreeks op de uitvoer van een `geos_split_union_polygon`;
* dissolves (`geos_split_union_polygon`) schalen wél over tiles — daar zie je `sequences of tile n / 13` in de log.

### 3. Gebruik connectivity als je alleen de relatie nodig hebt

`geos_polygon_connectivity` is blijkens dezelfde broncode dezelfde operator als de overlay, maar met `MustProduceGeometries = false`. Waar het antwoord "raken deze vlakken elkaar?" volstaat — zoals bij de toets of secundair gebied de 32 m-buffer om groot buitengebied raakt — scheelt dat de complete constructie van doorsnede-geometrieën. In de landelijke 2022-run kostte die ene stap als overlay 3,5 uur.

Over de vraag of GeoDMS deze werkverdeling zelf slimmer zou kunnen doen, loopt [ObjectVision/GeoDMS#1205](https://github.com/ObjectVision/GeoDMS/issues/1205).

## GeoDMS-aandachtspunten

Enkele zaken die tijdens de bouw tijd hebben gekost (versie 20.12.0.m):

* `geos_overlay_polygon` en `geos_polygon_connectivity` leveren hun relaties als **`first_rel`/`second_rel`** — de documentatie noemt voor connectivity `F1`/`F2`, wat niet klopt.
* Operator-gegenereerde subitems zoals `org_rel` resolveren niet altijd binnen een `Template`-instantiatie; `FindOverlap` staat daarom inline uitgeschreven.
* `geos_buffer_multi_polygon` accepteert een negatieve afstand — daarmee is de closing te bouwen (`Closing_T`).
* `invert()` pakt bij dubbele waarden de *laatste* index. Relevant omdat het mutatiebestand 1996–2017 buitenland als code 0 voert (de NBBG-reeks gebruikt daar 90).
* Tree-item-namen zijn niet hoofdlettergevoelig.

## Dataflow

```mermaid
flowchart TD
    BBG[BBG-bronreeks<br/>per peiljaar] --> S0[Stap0<br/>dissolve per CBS-klasse]
    S0 --> P[PrimairBebouwdGebied]
    S0 --> SA[SecundairBebouwdGebied_A]
    S0 --> SB[SecundairBebouwdGebied_B<br/>infra + water]
    S0 --> BG[Buitengebied_bron<br/>incl. binnenwater]
    P --> CL[SamengesteldeBuffer_Primair<br/>closing 16 m]
    CL --> GB[Groot_Buitengebied<br/>knip per bronvlak, dissolve,<br/>&gt; 25 ha, buffer 32 m]
    BG --> GB
    GB --> OMS[IsOmsloten<br/>= niet verbonden]
    SA --> OMS
    OMS --> KAND[KandidaatBebouwd]
    OMS --> VH[Stap2<br/>niet-omsloten met<br/>verharding &gt; 30%]
    SA --> VH
    VERH[Verhardingskaart IMD] --> VH
    VH --> KAND
    KAND --> CL2[Closing 160 m]
    CL2 --> INFRA[Infra_toevoeging<br/>excl. breed water]
    SB --> INFRA
    INFRA --> RUW[Bebouwd_ruw]
    KAND --> RUW
    RUW --> ENC[Enclaves &lt; 25 ha opvullen]
    ENC --> MIN[Kernen &lt; 5 ha laten vervallen]
    MIN --> RES[Resultaat/BebouwdGebied]
```
