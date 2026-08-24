# Bronbestanden

Alle paden zijn relatief aan de GeoDMS-placeholder `%SourceDataDir%` (in te stellen via de GeoDMS-GUI; staat in het register onder `HKCU\Software\ObjectVision\...\GeoDMS`).

## 1. CBS BestandBodemGebruik

Twee reeksen, automatisch geselecteerd op peiljaar:

| Peiljaren | Bestand | Kolommen |
|---|---|---|
| 1996, 2000, 2003, 2006, 2008, 2010, 2012, 2015, 2017 | `CBS/BestandBodemGebruik/CBS_MutatiebestandBBG1996_2017_v1.gpkg` | `BG96`, `BG00`, `BG03`, `BG06`, `BG08`, `BG10`, `BG12`, `BG15`, `BG17` |
| 2020, 2022 | `CBS/BestandBodemGebruik/CBS_Mutatiebestand_NBBG2022_v1_def_z3d.gpkg` | `NBBG20`, `NBBG22` |

Een mutatiebestand bevat één geometrie met per peiljaar een klassekolom, zodat wijzigingen exact te volgen zijn. Alleen bovenstaande peiljaren bestaan; een tussenliggend jaar als 2013 is niet beschikbaar.

**Let op bij de 1996–2017-reeks:** de polygoongrenzen volgen één (late) stand. Voor de klassen maakt dat niet uit — landaanwinning draagt in de vroege kolommen gewoon klasse 70 (binnenwater) en pas later een landklasse, zodat oppervlaktes per peiljaar historisch correct zijn. Bij IJburg is bijvoorbeeld te zien: `BG96 = BG00 = BG03 = 70` (water) en `BG12 = 20/34` (woongebied resp. bouwterrein).

## 2. Verhardingskaart

Copernicus HRL **Imperviousness Density** (IMD): percentage verhard oppervlak per cel, met 254 = unclassifiable en 255 = buiten gebied.

| Peiljaren | Bestand | Bron |
|---|---|---|
| t/m 2015 | `Overig/imperviousness_2012_010m_NL_rdc.tif` | IMD 2012, 20 m EU-mozaïek |
| 2017, 2018 | `Overig/imperviousness_2018_010m_NL_rdc.tif` | IMD 2018, 10 m |
| 2020 en later | `Overig/imperviousness_2021_010m_NL_rdc.tif` | IMD 2021, 10 m (16 tegels) |
| *beschikbaar, nog niet in gebruik* | `Overig/imperviousness_2024_010m_NL_rdc.tif` | IMD 2024, 10 m (16 tegels) |

De brondata staat bij de [Copernicus Land Monitoring Service](https://land.copernicus.eu/en/products/high-resolution-layer-imperviousness) en in `Overig/Imperviousness/`. Referentiejaren: 2006, 2009, 2012, 2015, 2018, 2021 en 2024; voor de vroege peiljaren kunnen 2006/2009 op dezelfde manier worden toegevoegd.

> **Let op bij het downloaden.** De jaren t/m 2018 komen als één EU-mozaïek via de gewone CLMS-download. De nieuwere jaren (2021, 2024) zijn daar *niet* te vinden: die lopen via **WEkEO** en worden geleverd als losse tegels van 100 × 100 km. Voor Nederland zijn dat er zestien (E38–E41 × N30–N34). Voeg ze samen met een VRT en warp die:
>
> ```bash
> gdalbuildvrt IMD_2021_10m_NL_tiles.vrt CLMS_HRLNVLCC_IMD_S2021_R10m_*.tif
> ```
>
> De VRT is maar enkele tientallen KB — een verwijslijst, geen data. De losse tegels moeten dus blijven staan.

> **Methodische kanttekening.** De lagen van 2021 en 2024 zijn gemaakt met een nieuwere modelgeneratie (U-Net CNN) met naar eigen zeggen betere detectie van lineaire elementen zoals wegen. Dat kan de verhardingsgraad anders uitvallen dan bij 2012/2018. Gemeten effect op het Amsterdam-venster voor peiljaar 2022: met IMD 2018 68&nbsp;kernen / 23.198 ha, met IMD 2021 68 kernen / 23.140 ha — een verschil van 58 ha (0,25%), en licht dempend in plaats van verhogend.

### Warp-recept

De EU-lagen staan in LAEA (EPSG:3035) en moeten naar het exacte 10 m RD-grid dat GeoDMS gebruikt (`rdc_10m`). Zonder die stap leest GeoDMS het raster met een *Factor difference*-waarschuwing en liggen de waarden ruimtelijk verschoven:

```bash
gdalwarp -t_srs EPSG:28992 -te -60650 223320 341920 637060 -tr 10 10 \
         -r near -ot UInt16 -dstnodata 255 \
         -co COMPRESS=DEFLATE -co PREDICTOR=2 -co TILED=YES -co BIGTIFF=IF_SAFER \
         IMD_2012_20m_eu_03035_d03_full.tif imperviousness_2012_010m_NL_rdc.tif
```

Belangrijk daarbij: `-r near` (de waarden zijn percentages plus codes 254/255 — niet interpoleren), en `-dstnodata 255` zodat zee en buitenland echt als nodata gelden in plaats van als "255% verhard".

> De 2018-laag draagt nog een oudere warp met celgrootte 10,2046 m en zonder nodata-declaratie. Voor peiljaren vanaf 2018 is het aan te raden die met bovenstaand recept opnieuw te maken.

## 3. Referentiebestanden (alleen voor validatie)

| Bestand | Inhoud |
|---|---|
| `CBS/Begrenzing_Bebouwd_Gebied/bg00.shp` | het officiële VROM BG2000 (368.054 ha) |
| `CBS/Begrenzing_Bebouwd_Gebied/BBG_2003.shp` | BG2003 (377.682 ha) |
| `CBS/bevolkingskern_2011.shp` | CBS-bevolkingskernen, plausibiliteitstoets |

Deze bestanden zijn geen invoer voor de berekening; zie [[Validatie]].

## Uitvoer

Runs schrijven naar `%LocalDataDir%/BegrenzingBebouwdGebied/`:

* `BG<jaar>_<studyarea>.gpkg` — het eindresultaat (polygonen + `area_ha`)
* `QA_InfraBinnenClosing_<jaar>_<studyarea>.gpkg` en `QA_KleineEnclaves_<jaar>_<studyarea>.gpkg` — diagnoselagen

Dit is puur uitvoer: de bestanden mogen weg zodra je ze niet meer nodig hebt en zijn met een nieuwe run te reproduceren (een landelijke run kost wel ruim vier uur).
