# Methodiek

De methodiek komt uit Odijk, van Bleek & Louwerse (2004). Het rapport beschrijft de regels in tekst; **bijlage 2 bevat het AML-script (`bg1_bbg.aml`) waarmee BG2000 daadwerkelijk is geproduceerd**. Waar rapporttekst en AML van elkaar afwijken is in deze implementatie de AML aangehouden — dat script is immers de feitelijke definitie van het product. Zulke gevallen staan hieronder expliciet vermeld.

Het beslisschema uit het rapport (figuur 1) vat de hele procedure samen:

![Beslisschema Odijk et al. 2004, figuur 1](img/fig1_procedure.png)

## Stap 0 — Voorbereiding: classificatie

Elke BBG-polygoon krijgt op basis van zijn CBS-bodemgebruiksklasse één van vier hoofdklassen (tabel 1 van het rapport):

| Hoofdklasse | CBS-klassen | Betekenis |
|---|---|---|
| **Primair bebouwd** | 20 woongebied, 21 detailhandel/horeca, 24 bedrijfsterrein | telt altijd mee als bebouwd gebied |
| **Secundair bebouwd (algemeen)** | 22, 23, 30, 31, 32, 40, 41, 42, 43, 75, 77 | voorzieningen, groen, recreatie: telt mee *afhankelijk van ligging en verharding* |
| **Secundair bebouwd (infrastructuur)** | 10 spoor, 11 hoofdweg, 71, 72, 73, 78 water | wordt in stap 4 op de rand van de kom afgesneden |
| **Buitengebied** | 12, 33, 34, 35, 44, 50, 51, 60, 61, 62, 70, 74, 76, 80–83, 90 | telt nooit mee als bebouwd gebied |

Let op enkele contra-intuïtieve toedelingen uit het rapport: **bouwterrein (34) is buitengebied** (een bouwput is nog geen stad — pas als er woningen staan verandert de klasse), evenals **vliegveld (12)**, **glastuinbouw (50)** en **verblijfsrecreatie (44)**.

Vlakken van dezelfde klasse die aan elkaar grenzen worden samengevoegd (dissolve), zodat de analyses in stap 1 en 2 per aaneengesloten gebied werken en niet per administratief deelvlak.

> **Implementatie:** `Analysis/Stap0`, klasse-indeling in `Classifications/BBG/CBSKlasse.dms` (peiljaren t/m 2017) en `CBSKlasse2020.dms` (NBBG 2020/2022, met o.a. de nieuwe klassen 13 metro/sneltram, 36 zonnepark en 52/53 agrarisch).

## Stap 1 — Ingesloten secundair bebouwd gebied

De kernvraag: welk secundair gebied ligt "binnen de kom"? Het rapport noemt drie situaties waarin secundair gebied als *omsloten* geldt:

1. het is geheel omgeven door primair bebouwd gebied;
2. het is van het buitengebied afgesloten door infrastructuur breder dan 32 m (waarbij water níet als afsluitende infrastructuur telt);
3. het grenst alleen aan buitengebied dat van zeer geringe omvang is (< 25 ha).

De AML operationaliseert dit *niet* door die drie gevallen los te toetsen, maar via één elegante complement-regel:

```
groot buitengebied  = buitengebied, gedissolved, doorgesneden op de rand van de
                      samengestelde buffer van het primair gebied; elk resulterend
                      deel afzonderlijk getoetst op > 25 ha
verbonden secundair = secundair gebied binnen 32 m van dat grote buitengebied
omsloten secundair  = al het overige secundair gebied
```

> **Rapport vs. AML:** de rapporttekst (§2.2.2) spreekt van buitengebied *buiten* de samengestelde buffer, maar de AML-selectie kent die conditie niet (`RES buiten1a = 1 AND area GT 250000`). Delen bínnen de buffercontour tellen dus ook mee zodra ze zelf groter zijn dan 25 ha — denk aan een aaneengesloten grachtennetwerk met primair gebied aan beide oevers. Deze implementatie volgt de AML.

Twee onderdelen verdienen toelichting.

### De samengestelde buffer

Rond het primair gebied wordt een **samengestelde buffer** van 16 m gelegd: een morfologische *closing* (+16 m, dissolve, −16 m). Vlakken die minder dan 2 × 16 = 32 m uit elkaar liggen groeien daardoor aan elkaar, terwijl de buitenrand terugkeert naar de oorspronkelijke grens. Zo is de 32 m-grens uit de methodiek (ongeveer een weg van 2×2 rijstroken) GIS-technisch geoperationaliseerd.

![Samengestelde buffer](img/samengestelde_buffer.svg)

Dit buitengebied wordt vervolgens met die buffercontour doorsneden: smalle stroken buitengebied *tussen* primaire vlakken raken zo losgeknipt van het buitengebied daarbuiten, en worden afzonderlijk op de 25 ha-drempel getoetst — een strook van enkele hectares valt daardoor af, een uitgestrekt grachtenstelsel niet.

### Water telt mee als buitengebied

Omdat infrastructuur alleen afsluit als het géén water is, laat de AML de waterklassen 71, 72, 73 en 78 in deze stap meetellen als buitengebied (selectie `buiten1`). Alleen spoor (10) en hoofdweg (11) — en in de NBBG-reeks ook metro/sneltram (13) — werken dus afsluitend. Een park aan een breed kanaal geldt daardoor als *verbonden* met het buitengebied, een park achter een snelweg als *omsloten*.

> **Implementatie:** `Analysis/Stap1`. De samengestelde buffer is de template `Closing_T`; `Groot_Buitengebied` bevat het buitengebied > 25 ha (aan beide zijden van de buffercontour) met een 32 m-buffer; `IsOmsloten` is het complement van `IsVerbondenMetGrootBuitengebied`; `CBSKlasse/IsBuitengebied_OmslotenAnalyse` regelt het meetellen van water.

## Stap 2 — De verhardingsgraad

Secundair gebied dat *niet* omsloten is, kan alsnog bij het bebouwd gebied horen als het voldoende verhard is: de grens ligt op **30% verharding** (rapport voetnoot 3, AML: `seca = 1 AND omsloten <> 1 AND verh_graad > 0.3`).

![Stap 2 voor Amsterdam, figuur 4 uit het rapport](img/fig4_verhardingsgraad.jpg)

Het origineel gebruikte een binaire verhardingskaart uit satellietbeelden (wel/niet verhard per cel). Die kaart bestaat niet meer; als vervanger dient de **Copernicus HRL Imperviousness Density**, die per cel een verhardingspercentage geeft. Per vlak wordt het gemiddelde genomen, waarbij cellen zonder data (254 = unclassifiable, 255 = buiten gebied) als onverhard tellen — net als in de AML, die het verharde oppervlak deelt door de tótale vlakoppervlakte.

> **Implementatie:** `Analysis/Stap2`. De verhardingskaart schakelt mee met het peiljaar (zie [[Bronbestanden]]).

## Stap 3 — Ondergrens en clustering

Het rapport beschrijft een clusterstap: vlakken kleiner dan 5 ha die door 16 m-buffers aan elkaar geregen worden, tellen samen mee voor de 5 ha-ondergrens.

**In de AML is deze stap effectief inactief**: de daar berekende clusteroppervlakte (`oppvlbuf`) wordt in geen enkele selectie gebruikt. De uiteindelijke 5 ha-toets in stap 5 werkt op de oppervlakte van de gedissolvede bebouwde vlakken, waarbij de clustering feitelijk ontstaat doordat stap 4 tussenliggende infrastructuur aan het bebouwd gebied toevoegt. Deze implementatie volgt die feitelijke werking en kent dus geen aparte stap 3.

## Stap 4 — Afsnijding infrastructuur

Wegen, spoor en water lopen als doorgaande vlakken door het landschap. Ze horen bij het bebouwd gebied *voor zover ze binnen de kom liggen* en moeten dus worden afgesneden. Dat gebeurt met een tweede samengestelde buffer, nu met een afstand van **160 m** rond het tot dan toe bepaalde bebouwd gebied (primair + omsloten secundair + voldoende verhard secundair). Infrastructuurdelen binnen die contour worden bebouwd gebied, delen erbuiten niet.

Dat water hier meedoet is bewust: 3,4% van BG2000 bestaat uit binnenwater (tabel 4). Van het *nieuwe* bebouwd gebied 1996–2000 was zelfs 6,7% binnenwater, wat het rapport verklaart doordat "een (flink) deel van de grachten, kanalen, rivieren, ed. in een plaats worden meegenomen" (§3.2).

Deze implementatie voegt hier één regel aan toe: **water breder dan 64 m wordt nooit toegevoegd**. Zie [[Keuzes en afwijkingen]] voor de onderbouwing.

> **Implementatie:** `Analysis/Stap4`. `KandidaatBebouwd` → `Closing_KandidaatBebouwd` (±160 m) → `Infra_binnen_closing`, waarna `Infra_toevoeging` het brede water eraf haalt.

## Stap 5 — Ingesloten buitengebied en ondergrens

Twee slotbewerkingen, in deze volgorde (conform AML):

1. **Enclaves opvullen**: niet-bebouwd gebied dat volledig door bebouwd gebied wordt omsloten en kleiner is dan **25 ha**, wordt bebouwd gebied. Grotere enclaves (stadsparken, plassen) blijven buitengebied.
2. **Ondergrens toepassen**: aaneengesloten bebouwde clusters kleiner dan **5 ha** vervallen alsnog naar buitengebied. Zo blijven verspreide agrarische bebouwing en gehuchten buiten het bebouwd gebied.

> **Implementatie:** `Analysis/Stap5`. Enclaves worden bepaald als de "gaten" in de aaneengesloten bebouwde vlakken (`outer_multi_polygon` minus de bebouwde geometrie).

## Stap 6 — Eindresultaat

Het resultaat is één laag met bebouwd-gebied-polygonen plus hun oppervlakte. In het origineel werden hier de 50 losse kaartbladen aan elkaar geplakt; dat is hier niet nodig (zie [[Keuzes en afwijkingen]]).

![Resultaat voor Amsterdam, figuur 7 uit het rapport](img/fig7_amsterdam.jpg)

> **Implementatie:** `Analysis/Resultaat/BebouwdGebied`, met `Export_gpkg` als GeoPackage-export en `FindOverlap` als QA-controle op overlappende vlakken.

## Parameters in één overzicht

| Parameter | Waarde | Herkomst |
|---|---|---|
| Samengestelde buffer | 16 m | rapport §2.2.2 / voetnoot 1 (operationaliseert de 32 m-grens) |
| Aangrenzingsafstand | 32 m | AML stap 1 (`REGIONBUFFER 32`) |
| Minimum buitengebied | 25 ha | rapport voetnoot 2 |
| Verhardingsgrens | 30% | rapport voetnoot 3 |
| Ondergrens bebouwd | 5 ha | rapport voetnoot 4 |
| Infra-closing | 160 m | AML stap 4 (`REGIONBUFFER +160 / −160`) |
| Max. waterbreedte stap 4 | 64 m | *toevoeging*, zie [[Keuzes en afwijkingen]] |
