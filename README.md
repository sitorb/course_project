# NYC Mobility, Air Quality and Economy Platform on Microsoft Fabric

An analytics platform that combines NYC Yellow Taxi trips, OpenAQ air quality, World Bank GDP and ECB USD/EUR rates in a Medallion architecture (Bronze, Silver, Gold, Reporting).

## Architecture and lineage

```mermaid
flowchart LR
  TLC[NYC TLC Parquet] -->|pipeline loading_files| BT[Bronze taxi files]
  ZONE[TLC zone lookup CSV] -->|notebook| BZ[bronze_taxi_zone_lookup]
  WB[World Bank API] -->|Dataflow Gen2 dev_worldbank| BW[bronze_worldbank_gdp]
  AQ[OpenAQ API v3] -->|notebook ingest_openaq| BA[bronze_openaq]
  ECB[ECB Data API] -->|notebook ingest_ecb_fx| BE[bronze_ecb_fx]

  BT -->|devmain| ST[silver_taxi_typed, silver_taxi, quarantine]
  BW -->|devmain| SW[silver_worldbank_gdp]
  BA -->|devmain| SA[silver_air_quality]
  BE -->|devmain| SE[silver_ecb_fx]

  ST --> G[Gold staging tables in Lakehouse]
  BZ --> G
  SW --> G
  SA --> G
  SE --> G

  G --> WH[dev_course_warehouse: star schema and views]
  WH --> SM[Taxi_Air_Economy_Model]
  SM --> R[Report NYC_Mobility_Air_Economy]
```

| Fabric item | Name | Purpose |
|---|---|---|
| Workspace | `course project` | Holds all items |
| Lakehouse | `dev_course_lakehouse` | Bronze, Silver, Gold staging |
| Warehouse | `dev_course_warehouse` | Star schema and reporting views |
| Pipeline | `loading_files` | Taxi Parquet ingestion |
| Dataflow Gen2 | `dev_worldbank` | World Bank GDP ingestion |
| Notebooks | `ingest_openaq`, `ingest_ecb_fx`, `devmain` | API ingestion and transformations |
| Semantic model | `Taxi_Air_Economy_Model` | Reporting model |
| Report | `NYC_Mobility_Air_Economy` | Four pages |

## Data sources

| Source | Coverage | Volume |
|---|---|---|
| NYC TLC Yellow Taxi | Jan 2020 to Sep 2026 | 81 monthly files |
| TLC taxi zones | Lookup | 265 zones |
| OpenAQ API v3 | From Jan 2020, 4 sensors (PM2.5 and O3 at CCNY and Queens) | 9,072 sensor-days |
| World Bank `NY.GDP.MKTP.CD` (USA) | 2020 to 2025 | 6 rows |
| ECB `EXR/D.USD.EUR.SP00.A` | 2020-01-02 to 2026-11-20 | 1,766 rows |

## Transformations

**Taxi.** Each monthly file is standardised separately (names, types, schema drift) with a row-count check.

| Step | Rows |
|---|---:|
| `silver_taxi_typed` | 256,991,445 |
| Exact duplicates removed (`silver_taxi_dedup_log`) | 12,965 |
| `silver_taxi_quarantine` (with `reject_reasons`) | 99,674 |
| `silver_taxi` | 256,878,806 |

Quarantine rules: pickup month differs from file month; dropoff before pickup; duration over 24 hours; distance over 100 miles; fare over $500 or below -$500; tip over $500.

Ambiguous rows are kept and flagged: `is_adjustment`, `is_zero_fare`, `is_nonpositive_distance`, `is_zero_duration`, `passenger_count_valid`.

**Air quality.** Date is taken from the New York local timestamp. Days with under 75% of expected hours are flagged `is_low_coverage`, not deleted.

**FX.** `DimFX` has one row per calendar day. Weekends and holidays carry the last published rate, and `rate_source_date` records its date.

**GDP.** Typed, one row per country, indicator and year, positive values only.

## Warehouse model

| Table | Grain | Rows |
|---|---|---:|
| `FactTaxiDaily` | pickup date x pickup zone | 568,297 |
| `FactAirQualityDaily` | sensor x day | 9,072 |
| `AggTaxiHourlyProfile` | year x hour x weekend flag x borough | |
| `DimDate` | day, 2020 to 2026 | 2,557 |
| `DimZone` | taxi zone | 265 |
| `DimFX` | day | 2,515 |
| `DimGDP` | year | 6 |

Views: `vw_MonthlyMobilityEconomy`, `vw_TopZonesYearly`, `vw_AirQualityMonthly`, `vw_TaxiVsPm25Daily`, `vw_YearlySummary`, `vw_TaxiDailyEUR`, `vw_TaxiVsGdpYearly`.

## Metric definitions

- **Trips** = `trip_count - adjustment_trip_count`
- **Revenue USD** = `sum_total_amount - sum_adjustment_total_amount`
- **Revenue EUR** = Revenue USD / `usd_per_eur`
- **Average metered fare** = `sum_fare_amount` / all rows, including adjustments
- **Monthly air quality average** = mean of daily averages for days with at least 75% coverage
- Daily taxi data is aggregated to year before comparison with annual GDP.

## Results

- Taxi trips fell sharply in April 2020 and then recovered.
- Nine of the top ten pickup zones are in Manhattan; the exception is JFK Airport.
- Manhattan weekday pickups peak around 18:00.
- Ozone peaks in summer; PM2.5 shows winter elevation and wildfire smoke spikes.
- No stable relationship between daily Manhattan taxi trips and CCNY PM2.5:

| Year | Qualifying days | Pearson r |
|---|---:|---:|
| 2020 | 204 | 0.38 |
| 2021 | 181 | -0.15 |
| 2022 | 328 | -0.26 |
| 2023 | 297 | -0.01 |
| 2024 | 352 | -0.22 |
| 2025 | 343 | 0.00 |
| 2026 (Jan to Sep) | 266 | 0.02 |

- Trips did not fall during the June 2023 or July 2026 smoke events. June 7 and 8, 2023 had 21% and 46% coverage, so they are not plotted; Manhattan trips were 109,422 and 105,769.

These are associations only and do not show causation.

## Data quality findings and limitations

- 1,197 sensor-days are low coverage (685 O3, 512 PM2.5); 7,875 qualify.
- Queens PM2.5 has a gap from 2021-01-25 to 2022-05-31, so its 2021 average rests on 17 days.
- All four sensors share a gap from 2023-02-15 to 2023-03-18.
- Queens O3 stops on 2026-09-17.
- Three daily averages are null, all on low-coverage days.
- No NYC station in the OpenAQ search reported NO2, so NO2 is excluded.
- Station borough labels (CCNY: Manhattan; Queens station: Queens) have not been verified against coordinates.
- Two corrupted taxi rows on 2022-12-14 led to the negative-fare quarantine rule.
- Negative-fare rows surged from January 2025, and revenue per trip stepped up in December 2025. Causes are unknown.
- 2026 taxi data covers January to September, while the 2026 yearly PM2.5 averages include later days (305 qualifying CCNY days against 266 matched to taxi data).
- No 2026 GDP value was returned.
- January 1, 2020 has no exchange rate and is excluded from EUR analysis.
- The correlation uses one station, daily data and no weather controls.

## Orchestration status

Taxi files are loaded by a pipeline. Ingestion and transformation runs have been started manually; no daily scheduled pipeline is in place yet. OpenAQ and ECB use PySpark notebooks, while the project scope names Dataflow Gen2 for them.

## Documentation

- [Governance policies](GOVERNANCE.md)
- [Data dictionary](DATA_DICTIONARY.csv)
