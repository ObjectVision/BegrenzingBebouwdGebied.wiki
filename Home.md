# Begrenzing Bebouwd Gebied

Deze repository bevat een GeoDMS-implementatie van de methodiek **"Begrenzing Bebouwd Gebied 2000"** van Odijk, van Bleek & Louwerse (VROM/DG Ruimte, 2004). Daarmee kan voor elk peiljaar van het CBS BestandBodemGebruik (BBG) een begrenzing van het bebouwd gebied worden afgeleid — waar het oorspronkelijke bestand alleen voor 1996, 2000 en 2003 bestond.

Het rapport (inclusief het originele AML-script in bijlage 2) staat in de repository-root: `Odijk M, van Bleek B, Louwerse P. (2004) Begrenzing Bebouwd Gebied 2000.pdf`.

## Status

| | |
|---|---|
| Geïmplementeerd | Stap 0 t/m 6, landsdekkend doorgerekend |
| Peiljaren beschikbaar | 1996, 2000, 2003, 2006, 2008, 2010, 2012, 2015, 2017 (mutatiebestand BBG) en 2020, 2022 (NBBG-reeks) |
| Meest recente run | **BG2022 landsdekkend: 3.106 kernen, 460.885 ha** (BG2012: 3.068 kernen, 415.600 ha) |
| Validatie | 89% van het officiële VROM-BG2000 valt binnen onze BG2012; 86% dekking van de CBS-bevolkingskernen |

![Begrenzing Bebouwd Gebied 2022](img/BG2022_NL.png)

## Wegwijzer

* **[[Methodiek]]** — de zes stappen, met de regels uit het rapport en hoe ze hier zijn geïmplementeerd
* **[[Implementatie in GeoDMS]]** — configuratiestructuur, parameters en hoe je een run start
* **[[Keuzes en afwijkingen]]** — waar en waarom deze implementatie afwijkt van het AML-origineel, plus bekende beperkingen
* **[[Validatie]]** — vergelijking met het officiële BG2000/BG2003 en met de CBS-bevolkingskernen
* **[[Bronbestanden]]** — welke data nodig is en waar die vandaan komt

## Snel een run starten

Zet het peiljaar en het rekengebied in `cfg/main/ModelParameters.dms`:

```
parameter<string> StudyAreaName := 'NL';      // of 'Amsterdam' voor een testgebied
parameter<string> BBG_Year      := '2022';
```

en reken het eindresultaat door (schrijft een GeoPackage naar `%LocalDataDir%`):

```
"C:\Program Files\ObjectVision\GeoDms20.12.0.m\GeoDmsRun.exe" cfg\main.dms /Analysis/Resultaat/Export_gpkg
```

Zie **[[Implementatie in GeoDMS]]** voor details, rekentijden en valkuilen.

## Wat is "bebouwd gebied" hier?

Het bebouwd gebied is *niet* simpelweg "alle bebouwing". Het is een contour rond stedelijke kernen, waarbij:

* woongebied, detailhandel/horeca en bedrijfsterrein altijd meetellen (**primair** gebied);
* parken, sportvelden, begraafplaatsen e.d. (**secundair** gebied) alleen meetellen als ze *ingesloten* zijn door stedelijk gebied of voldoende verhard zijn;
* wegen, spoor en water (**infrastructuur**) meetellen voor zover ze binnen de bebouwde kom vallen;
* kleine ingesloten stukken buitengebied (< 25 ha) worden opgevuld en kleine kernen (< 5 ha) afvallen.

Het resultaat sluit daarmee aan op beleidsbegrippen als "bestaand bebouwd gebied" uit de Nota Ruimte, en is geschikt voor monitoring van verstedelijking over de tijd.
