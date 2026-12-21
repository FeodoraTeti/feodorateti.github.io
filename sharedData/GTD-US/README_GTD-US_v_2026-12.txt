# Global Tariff Database: U.S. Trade War Extension (GTD - U.S. Trade War), v_2026-12

The Global Tariff Database: U.S. Trade War Extension (GTD - U.S. Trade War) provides daily,
product-level data on U.S. import tariffs and on the tariffs applied to U.S. exports abroad,
vis-a-vis all trading partners, from January 2018 through 31 May 2026. It builds on the
Global Tariff Database (v_beta1-2024-12) and consolidates all tariff measures of the 2018-2026
trade wars into one dataset. Construction: see the accompanying paper and its Online Appendix A.

## How to cite

If you use these data, please cite the dataset with its version, and both papers:

> The Global Tariff Database: U.S. Trade War Extension (v_2026-12) from Rodríguez-Clare et al. (2025), building on the Global Tariff Database and its methodology (Teti, 2024).

References:

- Rodríguez-Clare, Andrés, Teti, Feodora A., Ulate, Mauricio, Vásquez, José P., & Zárate, Román D. (2025). The 2025 Trade War: Dynamic Impacts Across U.S. States and the Global Economy. CESifo Working Paper No. 12179. https://www.ifo.de/en/cesifo/publications/2025/working-paper/2025-trade-war-dynamic-impacts-across-us-states-and-global-economy
- Teti, Feodora A. (2024). Missing Tariffs. CESifo Working Paper No. 11590. https://www.cesifo.org/en/publications/2024/working-paper/missing-tariffs

BibTeX:

```bibtex
@techreport{RodriguezClareEtAl2025,
  author       = {Rodríguez-Clare, Andrés and Teti, Feodora A. and Ulate, Mauricio and Vásquez, José P. and Zárate, Román D.},
  title        = {The 2025 Trade War: Dynamic Impacts Across U.S. States and the Global Economy},
  institution  = {CESifo},
  type         = {CESifo Working Paper},
  number       = {12179},
  year         = {2025},
  url          = {https://www.ifo.de/en/cesifo/publications/2025/working-paper/2025-trade-war-dynamic-impacts-across-us-states-and-global-economy},
  note         = {Global Tariff Database: U.S. Trade War Extension (v\_2026-12)}
}

@techreport{Teti2024,
  author       = {Teti, Feodora A.},
  title        = {Missing Tariffs},
  institution  = {CESifo},
  type         = {CESifo Working Paper},
  number       = {11590},
  year         = {2024},
  url          = {https://www.cesifo.org/en/publications/2024/working-paper/missing-tariffs},
  note         = {Feodora Teti's Global Tariff Database (v\_beta1-2024-12)}
}
```

Website: https://feodorateti.github.io/data.html#GTDUS

## Files

| Download | File | Formats | Content | Unit of observation |
|---|---|---|---|---|
| `GTD-tradeWar_hs6.7z` | `GTD-tradeWar_hs6_2018-2026_hs2017` | `.parquet`, `.dta` | Applied tariff levels (%), bilateral: U.S. imports from and U.S. exports to all countries, HS6 (HS2017) | importer x exporter x HS6 |
| `GTD-tradeWar_US-hts10.7z` | `GTD-tradeWar_US-hts10_2018-2026_hts2022` | `.parquet`, `.dta` | U.S. applied tariff levels (%), HTS10 (HTS2022) | HTS10 x exporter |
| `GTD-tradeWar_US-changes.7z` | `GTD-tradeWar_US-hts10-changes_2018-2021_hts2018` | `.parquet`, `.dta` | U.S. tariff changes 2018-2021 (percentage points), total per date, HTS10 (HTS2018, i.e. HS2017 at six digits), not converted | HTS10 x exporter |
| | `GTD-tradeWar_US-hts10-changes_2018-2026_hts2022` | `.parquet`, `.dta` | U.S. tariff changes 2018-2026 (percentage points), total per date, HTS10 (HTS2022) | HTS10 x exporter |
| | `GTD-tradeWar_US-hts10-byMeasure_2018-2021_hts2018` | `.parquet`, `.dta` | U.S. tariff changes 2018-2021 (percentage points), one column per measure, HTS10 (HTS2018), not converted | HTS10 x exporter |
| | `GTD-tradeWar_US-hts10-byMeasure_2018-2026_hts2022` | `.parquet`, `.dta` | U.S. tariff changes 2018-2026 (percentage points), one column per measure, HTS10 (HTS2022) | HTS10 x exporter |
| | `GTD-tradeWar_US-measures` | `.parquet`, `.dta`, `.csv` | List of all U.S. measures: date, legal authority, description, legal source, number of products and exporters affected, size of the tariff change | measure |

Every download also contains this README and the license. Parquet files do not carry variable labels; all
variables are described below.

## Baseline tariffs: one rate per year

The baseline tariff (MFN, preferential or column 2 rate) is a snapshot of 1 January and is held constant until
the next 1 January. Countries also change these rates during the year (e.g. China's MFN cuts in 2018), but
these changes cannot be observed for all countries. To keep the data comparable across countries, they are not
included.

The only exceptions are eight U.S. changes: the suspension, reinstatement or end of preferences for India,
Rwanda, Thailand, Turkey and Ukraine (2018-2020), and the loss of normal trade relations for Russia and Belarus
(2022). They are included from the day they enter into force.

The files by measure also list 12 preference changes dated 1 January. These are already in the baseline tariff,
so do not add them to the levels.

## Variables

All data files have one row per product and country pair, and one column per date or measure.

### Tariff levels, bilateral (U.S. imports and U.S. exports)

File: `GTD-tradeWar_hs6_2018-2026_hs2017`

| Variable | Description |
|---|---|
| `importer`, `exporter` | Importer and exporter (ISO3) |
| `hs6` | Product code, HS6 (HS2017) |
| `t_YYYYMMDD` | Tariff (%) in force from this date until the next `t_` date; `t_20170101` is the level before the trade war |
| `eu1` | Year the importer joined the EU (missing: not an EU member) |
| `v2017` | Import value 2017 (1000 USD, CEPII BACI) |

### Tariff levels, U.S. imports

File: `GTD-tradeWar_US-hts10_2018-2026_hts2022`

| Variable | Description |
|---|---|
| `partner_iso3` | Exporter to the U.S. (ISO3) |
| `hts10`, `hts10_string` | Product code, HTS10 (HTS2022), as number and as text |
| `hts8` | Product code, HTS8 (HTS2022) |
| `t_YYYYMMDD` | Tariff (%) in force from this date until the next `t_` date; `t_20170101` is the level before the trade war |

### Tariff changes, U.S. imports

Files with the total change per date:
`GTD-tradeWar_US-hts10-changes_2018-2021_hts2018`,
`GTD-tradeWar_US-hts10-changes_2018-2026_hts2022`

Files with one column per measure:
`GTD-tradeWar_US-hts10-byMeasure_2018-2021_hts2018`,
`GTD-tradeWar_US-hts10-byMeasure_2018-2026_hts2022`

| Variable | Description |
|---|---|
| `partner_iso3` | Exporter to the U.S. (ISO3) |
| `hts10`, `hts10_string` | Product code, HTS10 (HTS2018 or HTS2022, see end of file name), as number and as text |
| `c_YYYYMMDD` | Only in the files with the total change per date: tariff change (percentage points) on this date, all measures together |
| `c_YYYYMMDD_<measure>` | Only in the files with one column per measure: tariff change (percentage points) due to this measure, in force from this date; 0 = no change |

- **From changes to levels:** tariff on a date = baseline tariff of that year + all total changes
  (`c_YYYYMMDD`) up to that date.
- **Products:** the HTS2022 files with changes contain the same products as the levels. Special provisions
  without a baseline tariff (almost all in chapter 99) are left out. The HTS2018 files leave out chapters 98
  and 99, which no measure of 2018-2021 changes.

### List of measures

File: `GTD-tradeWar_US-measures` (one row per measure)

| Variable | Description |
|---|---|
| `measure_id` | Name of the measure = name of its column (`c_YYYYMMDD_<measure>`) in the files with one column per measure |
| `effective_date` | Date the measure enters into force |
| `authority`, `authority_label` | Legal authority, short and full name |
| `description` | What the measure does |
| `legal_source` | Proclamation, executive order or Federal Register notice |
| `n_cells`, `n_hts10`, `n_partners` | Number of product-exporter pairs, products and exporters whose tariff changes (0: no change in the data, see `description`) |
| `mean_change`, `min_change`, `max_change` | Mean, smallest and largest change over these pairs (percentage points) |

The numbers refer to `GTD-tradeWar_US-hts10-byMeasure_2018-2026_hts2022`.

## Product codes of the U.S. HTS10 files

In all U.S. HTS10 files the importer is the United States, so a row is a product and an exporter.

HTS2018 and HTS2022 are the U.S. tariff schedules of 2018 and 2022 (10 digits). Their first six digits are
the international HS codes: HS2017 in HTS2018, and HS2022 in HTS2022.

- **2018-2021:** these measures were coded at HTS10 in the HTS2018 nomenclature. The exact changes are in
  `GTD-tradeWar_US-hts10-changes_2018-2021_hts2018` and `GTD-tradeWar_US-hts10-byMeasure_2018-2021_hts2018`.
- **From 2022:** these measures were coded at HTS10 in the HTS2022 nomenclature. The exact changes are in
  `GTD-tradeWar_US-hts10-changes_2018-2026_hts2022` and `GTD-tradeWar_US-hts10-byMeasure_2018-2026_hts2022`.
- **Conversion:** to obtain one panel in HTS2022, the 2018-2021 changes were converted from HTS2018 to
  HTS2022 at the HS6 level: for each measure, the simple average over all HTS10 codes of the same HS6 code
  and exporter, assigned to every HTS10 code of that HS6 code. In
  all HTS2022 files, the 2018-2021 changes therefore do not vary across HTS10 codes within an HS6 code and exporter. This also
  affects the levels after 2021, as long as a measure of 2018-2021 is in force (e.g. Section 301, China).

## Changes relative to v_2025-10

- Coverage extended from 15 August 2025 to 31 May 2026.
- U.S. HTS10 levels: one file for 2018-2026 in the HTS2022 nomenclature,
  `GTD-tradeWar_US-hts10_2018-2026_hts2022` (v_2025-10: two files, 2018-2021 in HTS2018 and 2022-2025 in
  HTS2022). For 2018-2021 in HTS2018, this release provides the tariff changes instead of the levels:
  `GTD-tradeWar_US-hts10-changes_2018-2021_hts2018` and `GTD-tradeWar_US-hts10-byMeasure_2018-2021_hts2018`.
- Corrected in `GTD-tradeWar_hs6_2018-2026_hs2017`: tariffs on U.S. exports in countries
  other than the EU, the UK, Canada, China, India, Mexico, Russia and Turkey. They now follow each year's rates for 2018-2021 (2021 rates afterwards);
  v_2025-10 repeated the same rates in all years. Extreme rates (up to 3000% in v_2025-10) are now
  winsorized at the 95th percentile of each importer and year.
- New: tariff changes, as total per date and by measure, and the list of measures.
- New: parquet format. CSV is only provided for the list of measures (file size).

## Sources

U.S. Harmonized Tariff Schedule (USITC), Federal Register, presidential proclamations and
executive orders; partner tariffs: see paper, Online Appendix A. Trade values (`v2017`): CEPII BACI.

## License

Data: CC BY 4.0 (see LICENSE.txt). Please cite as described in "How to cite".

## Previous releases

v_2025-10 remains available on the website.
