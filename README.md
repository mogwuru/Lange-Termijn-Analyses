# LTA-analyses: referentieniveaus rekenen naar conditie

Reproduceerbare analyse van de rekenreferentieniveaus (<1F / 1F / 1S) en de schooladviezen aan het einde van de basisschool: RF-scholen vergeleken met overige scholen met een schoolweging > 35 in Amsterdam, Rotterdam, Den Haag en Utrecht, over de toetsjaren 2023–2025 (en verkennend 2026).

Auteurs: Mike Ogwuru, Abe Hofman

> **Vanaf nu is de analyse op de nieuwe DUO-data (`data_new/`, de bestanden met `_new` in de naam) de voorkeursanalyse.** De oorspronkelijke analyse op `data/` blijft ongewijzigd in de map staan, ter vergelijking en voor de reproduceerbaarheid van eerdere rapportages. Gebruik voor nieuwe rapportages en conclusies de `_new`-versies.

## Waarom er nieuwe data zijn

De oorspronkelijke analyse gebruikte de open DUO-bestanden zoals die tot najaar 2026 werden gepubliceerd. Daarin werd om privacyredenen elke cel met 1–4 leerlingen als `<5` getoond. Dat had drie gevolgen:

1. Bij de referentieniveaus moest een onderdrukte categorie worden afgeleid uit het aantal toetsdeelnemers (`DS_N`). Dat lukte alleen als precies één van de drie categorieën was onderdrukt; rijen met twee of drie onderdrukte categorieën vielen af.
2. Die uitval was niet willekeurig: vooral kleine, relatief zwak scorende schooljaren vielen weg.
3. Bij de schooladviezen (twaalf categorieën, geen totaal) was zoveel onderdrukt dat er alleen onder- en bovengrenzen te berekenen waren. Of RF-scholen anders adviseren, was daardoor niet vast te stellen.

DUO heeft de regels aangepast en de bestanden opnieuw gepubliceerd (`data_new/raw/`). In de nieuwe bestanden wordt alleen nog onderdrukt als het **totaal** van een vestiging onder de 5 ligt; in de analysesteekproef komt dat niet voor. Verder bevatten de nieuwe bestanden een totaalkolom, een extra schooljaar (2025-2026, toetsjaar 2026), een andere notatie van de vestigingscode (BRIN + volgnummer, bijv. `13YZ00`) en geen categorie "advies niet mogelijk" meer.

Wat dat oplevert:

- Geen imputatie en geen selectieve uitval meer bij de referentieniveaus: de analysesteekproef groeit van 405 naar 458 schooljaren (na uitsluiting van 12WT, 14AI en 18WG).
- De schooladviezen zijn volledig bekend, zodat de vergelijking RF − Rest nu wel kan worden gemaakt.
- Toetsjaar 2026 kan (verkennend) worden meegenomen.

Hoe de uitkomsten en conclusies veranderen, staat in `LTA_vergelijking_oud_nieuw.qmd`. Kort: de hoofdlijn voor 2023–2025 blijft gelijk (alleen het verschil op ≥1F is significant op schoolniveau), het verschil op 1S binnen de IEP-scholen is niet meer significant, er is geen aanwijzing voor een verschil in advisering, en in 2026 is het verschil op ≥1F over alle RF-scholen verdwenen.

## Structuur

```
.
├── Voorkeursanalyse (nieuwe DUO-data)
│   ├── run_all_new.R                    # Draait de hele nieuwe pijplijn: data_new/raw -> dataset -> rapporten
│   ├── R/01_data_cleaning_new.R         # Bouwt data_new/processed/lta_data_new.rds
│   ├── LTA_analyses_new.qmd             # Hoofdrapport: beschrijvend, ordinale modellen, permutatietoetsen, power, 2026
│   ├── LTA_analyses_nomod_new.qmd       # Beschrijvend, zonder modellen (met cluster-bootstrap)
│   ├── LTA_adviezen_missings_new.qmd    # Schooladviezen: resterende missings, toets van de oude aannames, RF vs Rest
│   └── LTA_vergelijking_oud_nieuw.qmd   # Oude en nieuwe data en conclusies naast elkaar
├── Oorspronkelijke analyse (oude DUO-data, ongewijzigd)
│   ├── run_all.R
│   ├── R/01_data_cleaning.R             # Bouwt data/processed/lta_data.rds
│   ├── LTA_analyses.qmd
│   ├── LTA_analyses_nomod.qmd
│   └── LTA_adviezen_missings.qmd
├── R/00_packages.R                      # Installeert de benodigde R-pakketten (voor beide versies)
├── data/
│   ├── raw/                             # Oude DUO-bestanden + eindscores, schoolweging en RF-lijst
│   └── processed/                       # Gegenereerd door 01_data_cleaning.R (niet in git)
├── data_new/
│   ├── raw/                             # Nieuwe DUO-bestanden (schooladviezen, referentieniveaus)
│   └── processed/                       # Gegenereerd door 01_data_cleaning_new.R (niet in git)
├── LTA.Rproj
└── README.md
```

De nieuwe pijplijn gebruikt naast `data_new/raw/` ook drie ongewijzigde bestanden uit `data/raw/`: de eindscores van de doorstroomtoets (05), de schoolweging en `Doorstroom_duo.ods`. Van die bestanden is geen nieuwe versie.

## Reproduceren

Benodigd: [R](https://cran.r-project.org) (versie 4.1 of hoger) en [Quarto](https://quarto.org). RStudio of Positron is handig maar niet verplicht.

1. Clone of download deze map en open `LTA.Rproj` (of zet de werkmap op de projectmap).
2. Installeer de pakketten (eenmalig):
   ```r
   source("R/00_packages.R")
   ```
3. Draai de voorkeursanalyse:
   ```r
   source("run_all_new.R")
   ```
   Dit maakt eerst `data_new/processed/lta_data_new.rds` en rendert daarna de vier `_new`-rapporten en `LTA_vergelijking_oud_nieuw.html`. Voor de vergelijking wordt zo nodig ook `data/processed/lta_data.rds` gemaakt.

De oorspronkelijke analyse draai je met `source("run_all.R")`.

De stappen kunnen ook los worden gedraaid: `source("R/01_data_cleaning_new.R")` voor alleen de dataset, of bijvoorbeeld `quarto render LTA_analyses_new.qmd` in de terminal voor één rapport. Als de dataset nog niet bestaat, wordt het cleaningscript vanuit het rapport automatisch eerst gedraaid.

De permutatietoetsen en de powersimulatie in `LTA_analyses_new.qmd` en de kernberekening in `LTA_vergelijking_oud_nieuw.qmd` duren enkele minuten. De resultaten worden gecachet in `LTA_analyses_new_cache/` en `LTA_vergelijking_oud_nieuw_cache/`. Verwijder die mappen om alles opnieuw te berekenen.

### Controlegetallen (nieuwe data)

Een correcte reproductie van de voorkeursanalyse geeft onder meer:

| Controle | Waarde |
|---|---|
| Rijen in `lta_data_new.rds` | 663 (vestiging × toetsjaar, 2023–2026), 166 vestigingen |
| Rijen met een doorstroomtoets (`DS_N` niet leeg, 2023–2025) | 467, 159 vestigingen |
| Na cleaning (consistentiecontrole tegen `DS_N`) | 461 rijen, 157 vestigingen (7 RF, 150 Rest) |
| Analysesteekproef na uitsluiting van 12WT, 14AI en 18WG | 458 rijen, 156 vestigingen (6 RF, 150 Rest) |
| Leerlingen per niveau in de analysesteekproef (<1F / 1F / 1S) | 1689 / 7121 / 4807 |

## Pijplijn (voorkeursanalyse)

**`R/01_data_cleaning_new.R`** (tidyverse, readxl, readODS):

1. Schoolweging (driejaarsgemiddelde) inlezen en koppelen aan BRIN + vestigingscode.
2. Vestigingen selecteren in de vier grote steden met schoolweging > 35 (plaatsnaam uit het nieuwe adviesbestand 2024-2025).
3. Conditie bepalen: vestigingen uit `Doorstroom_duo.ods` zijn `RF`, alle andere `Rest`.
4. Schooladviezen en rekenreferentieniveaus uit `data_new/raw/` koppelen (toetsjaren 2023–2026). De rijen komen uit het adviesbestand óf het referentiebestand, zodat vestigingen zonder adviesrij hun referentieniveaus behouden.
5. Eindscores van de doorstroomtoets (Cito of IEP) uit `data/raw/` koppelen (toetsjaren 2023–2025).
6. Controleren (geen dubbele rijen; categorieën tellen op tot het totaal) en opslaan als `data_new/processed/lta_data_new.rds` en `.csv`.

**`LTA_analyses_new.qmd`**: dezelfde analysestappen, modellen en seeds als `LTA_analyses.qmd` (consistentiecontroles, beschrijvende statistiek, cumulatieve link modellen met `ordinal::clm`/`clmm`, drempelspecifieke binomiale GLMM's met `lme4`, gevoeligheidsanalyses, permutatietoetsen op schoolniveau, power). Nieuw: een gevoeligheidsanalyse zonder consistentiecontrole (6.1) en een verkennende uitbreiding met toetsjaar 2026 (sectie 10).

## Databronnen

### `data_new/raw/` (voorkeursanalyse)

| Bestand | Bron | Inhoud |
|---|---|---|
| `04.-leerlingen-bo-sbo-schooladviezen-<schooljaar>.xlsx` | DUO Open Onderwijsdata (nieuwe publicatie) | Schooladviezen per vestiging, met `TOTAAL_ADVIES`; ook bron voor plaatsnaam en vestigingsnaam |
| `leerlingen-bo-referentieniveaus-<schooljaar>.xlsx` | DUO Open Onderwijsdata (nieuwe publicatie) | Aantal leerlingen per referentieniveau, met `TOTAAL_REFERENTIENIVEAUS` |

Schooljaren 2022-2023 t/m 2025-2026 (toetsjaren 2023–2026).

### `data/raw/` (oorspronkelijke analyse; deels ook gebruikt door de nieuwe)

| Bestand | Bron | Inhoud |
|---|---|---|
| `04-leerlingen-bo-sbo-schooladviezen-<schooljaar>.csv` | DUO Open Onderwijsdata (oude publicatie) | Schooladviezen per vestiging |
| `05.-gemiddelde-eindscores-bo-sbo-<schooljaar>.csv` | DUO Open Onderwijsdata | Aantal deelnemers en gemiddelde score per doorstroomtoets (ook gebruikt door de nieuwe analyse) |
| `10.-leerlingen-bo-referentieniveaus-<schooljaar>.csv` | DUO Open Onderwijsdata (oude publicatie) | Aantal leerlingen per referentieniveau |
| `schoolweging-2022-2023-2024.ods` | Inspectie van het Onderwijs | Schoolweging, gemiddelde 2022/2023–2024/2025 (tabblad `Driejaarsgemiddelde`; ook gebruikt door de nieuwe analyse) |
| `Doorstroom_duo.ods` | Eigen overzicht | Scholen die deelnemen aan RF (BRIN + vestigingscode; ook gebruikt door de nieuwe analyse) |

Schooljaren 2022-2023, 2023-2024 en 2024-2025 (toetsjaren 2023, 2024, 2025). DUO-bestanden: [duo.nl/open_onderwijsdata](https://duo.nl/open_onderwijsdata/).

## Pakketversies vastleggen met renv (aanbevolen)

Om te zorgen dat anderen exact dezelfde pakketversies gebruiken, legt de auteur de versies één keer vast:

```r
install.packages("renv")
renv::init()      # kies de optie om de pakketten uit de huidige bibliotheek te gebruiken
renv::snapshot()  # schrijft renv.lock
```

Commit daarna `renv.lock`, `.Rprofile` en `renv/activate.R`. Iemand anders draait dan `renv::restore()` in plaats van `source("R/00_packages.R")`.

## Aandachtspunten

- Toetsjaar 2026 is verkennend: de eindscorebestanden (05) voor 2025-2026 zitten nog niet in de map. Voor 2026 is daarom aangenomen dat een school dezelfde toets maakte als in 2025, en komt het aantal leerlingen uit het DUO-totaal; een consistentiecontrole tegen `DS_N` is voor 2026 niet mogelijk. Zodra het eindscorebestand voor 2025-2026 beschikbaar is, kan het aan `R/01_data_cleaning_new.R` worden toegevoegd.
- De nieuwe adviesbestanden bevatten geen prikdatum meer; niet meer te controleren is of 2023 het advies vóór heroverweging bevat. De categorie "advies niet mogelijk" ontbreekt.
- De koppeling tussen de vestigingscodes van de Inspectie (`C1`, `C2`, …) en die van DUO (`0`, `1`, …) is overgenomen uit het oorspronkelijke script (`C1 = 0`, `C2 = 1`, `C3 = 3`, `C4 = 4`). Vestigingen met DUO-code `2` krijgen daardoor geen schoolweging en vallen buiten de selectie. Controleer deze koppeling als de selectie wordt uitgebreid.
- Een onderdrukt aantal deelnemers (`<5`) bij een doorstroomtoets telt niet mee bij het bepalen van de toets (Cito of IEP).
- Inhoudelijke keuzes en beperkingen van de voorkeursanalyse staan in sectie 11 (Beperkingen) van `LTA_analyses_new.qmd`.
