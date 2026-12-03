# Snowflake Shot-Event Pipeline (Bronze to Silver)

A Snowflake and Python pipeline that cleans a messy raw shot-event table into an analytics-ready Silver table, then uses SQL on that table to test three hypotheses about what makes a shot succeed.

Built as an independent data engineering project.

## Results at a glance

| Measure | Result |
|---|---|
| Rows in / out | 30,697 / 30,697 (no rows dropped) |
| Columns | 28 raw, 26 in Silver |
| Null cells | 8.7% in Bronze, 1.5% in Silver |
| Shot IDs restored | 1,563 (every row now has a unique ID) |
| Team names restored | 1,535 |
| Unknown outcomes left unimputed | 6,268 (flagged, not guessed) |
| Shots with a verified outcome | 24,429 across 20 seasons and 1,559 matches |

For comparison, a plain `dropna()` on the raw table leaves **zero** rows, and dropping nulls only on the core columns would lose 56% of the data. The pipeline exists to avoid that loss.

Part of the drop in null percentage comes from consolidating columns (backup `*_2` columns and two shot-type columns), not only from filling values.

## Architecture

```
Raw table              Python (pandas on Snowpark)              Analysis
BRONZE.PUBLIC    --->  profile, clean, validate, type   --->    SILVER.PUBLIC
YDS_DATA_BRONZE        (silver_transformation.ipynb)            YDS_DATA_SILVER  --> SQL findings
```

## What the pipeline does

1. **Profile.** Null counts, range checks, value counts, and two hypotheses tested before cleaning (shot-type columns are complementary; match-level fields are constant within a match).
2. **Quantify the cost of dropping nulls.** Four scenarios compared before choosing a strategy.
3. **Clean.** Every fill is backed by a rule the data supports:
   - **Shot ID:** filled from `ROW_ID + 1`, after asserting the rule holds on every row where both exist.
   - **Team name:** filled from the one name the data already pairs with each `TEAM_ID` (asserted to be unique), with no hardcoded value.
   - **Match-level fields** (date, season, venue, knockout flag, coordinates): filled within each `MATCH_ID`.
   - **Backup `*_2` columns:** used to fill gaps only when whole-number and inside the legal range, then dropped.
   - **Shot type:** two columns with complementary gaps merged into `UNIFIED_SHOT_TYPE`, plus a `SHOT_TYPE_GRANULARITY` flag.
   - **Text parsing:** `HOME/AWAY` becomes `MATCH_VENUE` and `OPPONENT_CODE`; `LAT/LNG` becomes numeric `LATITUDE` and `LONGITUDE`.
   - **Target left alone:** `IS_GOAL` is never imputed. `HAS_OUTCOME_LABEL` marks which rows have a known outcome.
4. **Validate.** Assertions fail the run if rows are lost, shot IDs repeat, key columns contain nulls, or values leave their legal ranges.
5. **Write** to `SILVER.PUBLIC.YDS_DATA_SILVER` and check the row count matches Bronze.
6. **Analyse** with SQL on the Silver table.

## Findings

All rates use only the 24,429 shots with a verified outcome (overall conversion 44.5%).

| Hypothesis | Result |
|---|---|
| Closer shots convert more | **Confirmed.** 57.4% under 8 ft vs 33.2% at 24+ ft |
| Home shots convert more | **Weak.** 45.4% home vs 43.7% away |
| Knockout games convert more | **Not supported.** 44.6% vs 44.5% |

Shots in the final minute of a period convert less often (38.2%, against about 45-47% earlier). These are descriptive rates, not a causal model. A logistic regression combining distance, area and venue is the natural next step.

## Data notes

- The data is not included in this repository.
- Column values are used as provided. Some fields are consistent with a different sport than the category labels suggest (distances in feet, 0 to 11 minutes remaining per period, 20 seasons), so the analysis relies on the numeric fields and treats the text labels as given.
- `PLAYER_NAME` is a constant taken from the source brief; the raw file has no player column.
- Opponent codes are kept as supplied and not mapped to full names.

## Run it

1. Load the raw CSV into `BRONZE.PUBLIC.YDS_DATA_BRONZE` (column names `ROW`, `HOME/AWAY` and `LAT/LNG` as in the raw file).
2. Open `silver_transformation.ipynb` in a Snowflake notebook and run all cells top to bottom.
3. The SQL cells at the end read from `SILVER.PUBLIC.YDS_DATA_SILVER`.

Requires: Snowflake account, Snowpark, pandas.

## Silver schema (26 columns)

Identifiers: `SHOT_ID_NUMBER`, `MATCH_ID`, `MATCH_EVENT_ID`, `TEAM_ID`, `TEAM_NAME`, `PLAYER_NAME`
Match context: `DATE_OF_GAME`, `GAME_SEASON`, `MATCH_VENUE`, `OPPONENT_CODE`, `IS_KNOCKOUT_MATCH`, `LATITUDE`, `LONGITUDE`
Shot detail: `LOCATION_X`, `LOCATION_Y`, `DISTANCE_OF_SHOT`, `RANGE_OF_SHOT`, `AREA_OF_SHOT`, `SHOT_BASICS`, `UNIFIED_SHOT_TYPE`, `SHOT_TYPE_GRANULARITY`, `POWER_OF_SHOT`, `REMAINING_MIN`, `REMAINING_SEC`
Outcome: `IS_GOAL`, `HAS_OUTCOME_LABEL`

## Possible next steps

- Add a Gold layer (aggregated conversion tables) managed with dbt and tests.
- Schedule the pipeline with Airflow or Snowflake Tasks.
- Build a Power BI or Dash dashboard on the Gold layer.
- Fit a logistic regression on distance, area and venue.
