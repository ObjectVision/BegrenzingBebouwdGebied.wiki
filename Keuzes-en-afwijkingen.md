# Keuzes en afwijkingen

Deze implementatie volgt het AML-origineel op de voet, met een paar bewuste uitzonderingen. Ze staan hier bij elkaar zodat ze in een methodeverantwoording overgenomen kunnen worden.

## 1. Breed water wordt niet afgesneden (toevoeging)

**Wat de AML doet:** in stap 4 worden alle infrastructuurdelen binnen de 160 m-closing bebouwd gebied, ook water. Bij een breed vaarwater als het IJ betekent dat twee 160 m-stroken vanaf beide oevers — en doordat die stroken meebewegen met wat er langs de oever gebeurt, verspringt de waterbegrenzing per peiljaar.

**Wat hier gebeurt:** water breder dan `MaxWaterbreedte_Stap4` (64 m) wordt van de stap 4-toevoeging uitgesloten. Het brede deel wordt bepaald met een morfologische *opening* (eroderen met 32 m, terugdilateren): wat de erosie overleeft is breder dan de drempel.

**Waarom:** figuur 7 van het rapport toont het IJ als open corridor, terwijl de mechaniek 160 m-stroken zou toevoegen (in onze BG2000-run: ~300 ha IJ-water). Bovendien is de verspringende kniplijn ruis in elke tijdreeks. Grachten en binnenhavens (smaller dan 64 m) blijven wél meedoen, conform §3.2 van het rapport.

**Effect:** IJ-water in BG2000 van ~300 ha naar 92 ha; de grachtengordel blijft ongewijzigd (89 ha). De drempel is een parameter — heel groot zetten geeft exact het AML-gedrag terug.

## 2. Geen kaartbladen

De AML rekende Nederland kaartblad voor kaartblad door: een fishnet van 18 × 16 cellen van 17,5 × 17,5 km, waarvan 169 bladen daadwerkelijk zijn doorgerekend, elk met 1000 m buffer, waarna het resultaat weer aan elkaar werd geplakt. Dat was een capaciteitsbeperking van ArcInfo (bijlage 4 beschrijft crashes op de segmenttabel). Hier rekent Nederland in één keer door.

Dat is niet alleen praktischer, het voorkomt ook artefacten. Voorbeeld: in het officiële BG2000 is de **Sloterplas** bebouwd gebied. Binnen het toenmalige kaartblad was de grootste buitengebied-component binnen 32 m van de plas 20,9 ha — net onder de 25 ha-drempel, dus "omsloten". Landsdekkend gerekend loopt diezelfde component via de Osdorper- en Lutkemeerpolder door tot 697 ha, en is de plas dus *niet* omsloten. Onze BG2000 wijkt daar dus bewust af van het officiële bestand.

## 3. Stap 3 is geen aparte bewerking

De clusterstatistiek uit stap 3 (`oppvlbuf`) wordt in de AML berekend maar nergens gebruikt; de 5 ha-selectie in stap 5 werkt op gedissolvede vlakoppervlakten. Deze implementatie volgt die feitelijke werking. Zie [[Methodiek]], stap 3.

## 4. Agrarische klassen samen dissolven (NBBG)

De NBBG-reeks splitst agrarisch gebied in 51 (overig), 52 (akker) en 53 (grasland). Alle drie zijn buitengebied, en stap 1 voegt buitengebied toch over de klassegrenzen heen samen. Ze worden daarom al in stap 0 als één klasse gedissolved (`CBSKlasse/DissolveKlasse_rel`).

Het resultaat is identiek — gecontroleerd op het Amsterdam-venster, tot op 0,1 ha — maar het scheelt zeer veel rekentijd: zonder die samenvoeging bestaat het buitengebied uit 1,1 miljoen losse vlakken in plaats van ongeveer 0,4 miljoen. Voor de oudere BBG-reeks is `DissolveKlasse_rel` simpelweg de identiteit, want daar bestaat de splitsing niet.

## 5. Dissolve op detailklasse

Stap 0 dissolvet per CBS-detailklasse (zoals de AML met `DISSOLVE ... bbg<jaar>a POLY`), niet per hoofdklasse. Een park naast een sportterrein blijft dus twee aparte eenheden voor de omsloten- en verhardingstoets.

## 6. Codering van "buitenland"

Tabel 1 voert buitenland als klasse 90. Het mutatiebestand 1996–2017 codeert het echter als 0 — dezelfde code die de AML als nodata uitsloot. Omdat `invert()` bij dubbele codes de laatste rij pakt, worden 0-vlakken hier als buitenland → buitengebied behandeld, conform tabel 1. In de NBBG-reeks (2020/2022) is buitenland gewoon 90 en is code 0 alleen nodata.

## 7. Vervangende verhardingskaart

De originele binaire verhardingskaart uit satellietbeelden bestaat niet meer. Vervanger is Copernicus HRL Imperviousness Density (percentage per cel), zie [[Bronbestanden]]. Dit is de grootste inhoudelijke onzekerheid in de reeks: de kaart heeft een eigen meetsystematiek en is niet voor elk peiljaar beschikbaar.

## Nieuwe klassen in de NBBG-reeks (2020/2022)

De CBS-classificatie is vanaf 2020 gewijzigd. Toedeling van de nieuwe klassen, naar analogie van tabel 1:

| Klasse | Toedeling | Motivatie |
|---|---|---|
| 13 Metro en sneltram | Secundair (infra) | tram en metro vielen in BS96 onder klasse 41 "Spoor-, tram- en metrowegen", die volgens bijlage 6 als infra meetelde (niet te verwarren met BBG-klasse 41 Sportterrein) |
| 36 Zonnepark | Buitengebied | semi-bebouwd, analoog aan 33/34/35; maakt de omgeving niet stedelijk |
| 52 Akker, 53 Agrarisch grasland | Buitengebied | opsplitsing van 51 overig agrarisch |
| 31 Wrakkenopslag | *vervallen* | bestaat niet meer als klasse |

Let op: tussen 2017 en 2020 zit een **trendbreuk** — niet alleen de classificatie is anders, ook de geometrie is opnieuw ingewonnen. Vergelijkingen over die grens heen vragen een voetnoot, net zoals het rapport dat deed voor BG96-1 vs BG96-2 (§3.1).

## Bekende beperkingen

* **Randeffect bij deelgebieden.** Bij een `StudyAreaName` anders dan `NL` worden buitengebied-connectiviteit en de 25 ha-toets afgekapt op de selectierand. In het Amsterdam-venster wordt Spaarnwoude daardoor kunstmatig "omsloten". Voor productie: landsdekkend rekenen, of alleen het binnengebied gebruiken.
* **Puntrakende kernen.** Twee kernen die elkaar in precies één punt raken zijn voor GEOS losse componenten; een enclave daartussen wordt niet als gat herkend. Zeldzaam en lokaal.
* **Gevoeligheid voor smalle corridors.** De 25 ha/32 m-regels zijn scherp: een herclassificatie van een paar hectare kan een corridor doorknippen en daarmee een heel park of plas laten omslaan van buitengebied naar bebouwd. Dat is inherent aan de methodiek (het origineel had dit net zo goed), maar verklaart een deel van de jaar-op-jaar-verschillen.
