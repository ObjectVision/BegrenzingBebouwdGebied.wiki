# Validatie

De implementatie is op drie manieren getoetst: tegen het **officiële VROM-bestand**, tegen de **CBS-bevolkingskernen**, en op **interne consistentie**.

## Vergelijking met het officiële BG2000

Het originele VROM-product (`bg00.shp`) telt landelijk 368.054 ha — het rapport noemt 368.010 ha (tabel 2), dus dat is aantoonbaar hetzelfde bestand. Om appels met appels te vergelijken is met deze configuratie ook een **BG2000** doorgerekend: zelfde peiljaar, zelfde bron, en dezelfde regels als onze BG2012-run (inclusief de afwijkingen die hieronder terugkomen).

In het Amsterdam-venster:

| | oppervlak | overlap |
|---|---|---|
| Onze BG2000 | 19.445 ha | 93% ligt binnen VROM |
| VROM BG2000 | 19.891 ha | 91% ligt binnen die van ons |

De gemeenschappelijke oppervlakte is 18.162 ha, oftewel een Jaccard-overeenkomst van ~86%. Belangrijker dan het percentage: alle grote verschillen zijn verklaarbaar, er zit geen onbegrepen systematiek in.

**Wat VROM wel heeft en wij niet** (~1.730 ha): ~500 ha breed water (onze bewuste [[Keuzes en afwijkingen|afwijking]]), de Sloterplas (114 ha, hun kaartblad-artefact), en enkele vlakken op het randje van de verhardingsdrempel — waaronder de stortplaats Diemerzeedijk (70 ha), die op hun satellietkaart uit 2000 kaal terrein was en op onze IMD-kaart een gesaneerd park.

**Wat wij hebben en VROM niet** (~1.280 ha): vooral gebieden waar een corridor net anders uitvalt, zoals Jagersveld bij Zaandam (71 ha). Dat zijn de inherente dubbeltjes-op-hun-kant van de 25 ha/32 m-regels.

Voor **BG2003** (tegen `BBG_2003.shp`, 377.682 ha landelijk) geeft dezelfde vergelijking een vrijwel identiek beeld. Let op: dat `BBG_2003.shp` inderdaad de officiële BG2003 is, blijkt niet uit het bestand zelf (het heeft geen herkomstattributen); de identificatie berust op de identieke bounding box en een passend oppervlak.

Landsdekkend, tegen de BG2012: **89% van het officiële BG2000 valt binnen onze BG2012** (327.558 van 368.054 ha). Dat is geen gelijkjarige vergelijking — bebouwd gebied groeit — maar het laat wel zien dat er geen grote gebieden zijn die het officiële bestand wél als bebouwd ziet en onze reeks structureel mist.

## Vergelijking met de CBS-bevolkingskernen 2011

De bevolkingskernen zijn een *ander* concept (morfologische kernen, zonder de omsloten-logica), en dus geen waarheid maar een plausibiliteitstoets. Landelijk:

* **86%** van het kernoppervlak (402.484 ha) ligt binnen onze BG2012;
* van de 2.168 kernen raken er **81 helemaal geen** bebouwd gebied, samen 480 ha.

Die 81 zijn geen artefacten maar definitieverschillen. Verreweg de grootste is bungalowpark Molenheide bij Lieshout (113 ha): verblijfsrecreatie is per tabel 1 buitengebied, terwijl CBS zulke parken wel als kern telt. De overige 80 zijn samen 367 ha — gemiddeld 4,6 ha per kern, dus gehuchten die op de 5 ha-ondergrens stuklopen.

## Interne consistentie

* `Analysis/Resultaat/FindOverlap` controleert of het eindresultaat overlappende vlakken bevat (dat hoort niet zo te zijn).
* De kleinste kern in de landelijke BG2012 is exact 5,0 ha — de ondergrens werkt.
* De grootste kernen zijn in de verwachte volgorde: Amsterdam (14.152 ha), Den Haag, Rotterdam, Eindhoven.

## De reeks

| Jaar | Bron | Oppervlak | Kernen |
|---|---|---|---|
| 2000 | VROM (officieel) | 368.054 ha | 2.814 |
| 2003 | VROM (officieel) | 377.682 ha | 2.855 |
| 2012 | **deze implementatie** | **415.600 ha** | **3.068** |

Van 2003 naar 2012 is dat +10,0%, oftewel ~1,07% per jaar — in lijn met het historische tempo uit het rapport (4,9% over 1996–2000). Twee kanttekeningen: de laatste stap loopt over een **bronbreuk** (2003 is een VROM-bestand, 2012 een eigen run), en deze implementatie levert systematisch iets minder oppervlak dan VROM (in het Amsterdam-venster −2,2%, vooral door de breed-water-afwijking). De genoemde groei is daarmee eerder een ondergrens dan een precieze meting; voor een methode-consistente reeks kun je 2000 en 2003 met deze configuratie herberekenen.

## Voorbeeld: 2000 → 2012 in beeld

Onderstaande kaart vergelijkt twee runs van deze configuratie (dus zonder methodeverschillen) voor het Amsterdam-venster. Groen is nieuw bebouwd gebied, rood is vervallen.

![Verschil BG2012 t.o.v. BG2000](img/BG2012_vs_BG2000_Amsterdam.png)

De patronen die je hier ziet zijn typerend voor de methodiek en helpen bij interpretatie:

* **Echte verstedelijking**: IJburg, Green Park Aalsmeer, Afrikahaven, HoogTij — bouwterrein of agrarisch dat woon- of bedrijfsterrein werd.
* **Omsloten-flips**: Sloterplas, Ouderkerkerplas, volkstuinen langs de Amstel. De klasse veranderde niet; het gebied raakte ingesloten doordat de verbinding met het buitengebied werd doorgeknipt.
* **Verdwenen door sloop**: Zeeburgereiland, Overhoeks/Buiksloterham, SugarCity. Deze werden *bouwterrein*, en dat is per methodiek buitengebied — na herontwikkeling komen ze vanzelf terug. Het rapport beschrijft hetzelfde effect voor de Maasvlakte (§3.1).
