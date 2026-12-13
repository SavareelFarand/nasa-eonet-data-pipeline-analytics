# NASA EONET Data Pipeline & Analytics (NEDPA)
 
## Video Demo
[Click here!](https://www.youtube.com/watch?v=vCGIdU1Tm2U)
 
## Overview
NASA EONET Data Pipeline & Analytics (NEDPA) is my first applied project, built after finishing *Python for Everybody (PY4E)*. It is a three-stage Extract, Transform, Load (ETL) pipeline that fetches, cleans and visualises natural and man-made disaster event data from NASA's Earth Observatory Natural Event Tracker (EONET) API. It stores raw and processed data in SQLite, maps coordinates with GeoPandas, and creates charts by country, category and month.
 
## Key Findings
Data from 2020 to 2021, retrieved on 13 December 2026:
 
- The United States had 356 events, while Indonesia had 8.
- These counts show what EONET has catalogued, not the true number of disasters.
 
[EONET](https://eonet.gsfc.nasa.gov/event-curation) may reprocess its sources, so counts can differ if the data is fetched again.
 
## Sample Outputs
 
### Country Ranking
![Country Ranking Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/country_ranking.png)
 
### Category Ranking
![Category Ranking Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/category_ranking.png)
 
### Events Over Time
 
**Trellis graph**
 
![Events Over Time Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/timeline_trellis.png)
 
**Separate line graphs**
 
![Sea and Lake Ice Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/timeline_sea_and_lake_ice.png)
![Severe Storms Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/timeline_severe_storms.png)
![Volcanoes Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/timeline_volcanoes.png)
![Wildfires Graph](https://raw.githubusercontent.com/SavareelFarand/nasa-eonet-data-pipeline-analytics/refs/heads/main/image/timeline_wildfires.png)
 
## How It Works
The pipeline is split into three programs that run in sequence:
 
- `fetch.py`: Streams event data from the EONET API and stores the raw data in SQLite. It uses exponential backoff for rate limits (429/503) and network problems, reuses connections through a persistent session, and streams JSON with ijson to handle numerous events without loading the whole response into memory.
- `parse.py`: Cleans and restructures the raw data. A GeoPandas spatial join against EEZ and land boundary shapefiles matches each coordinate to a sovereign territory, with separate handling for the [Antarctic Treaty (Article VI)](https://2009-2017.state.gov/t/avc/trty/193967.htm) area and the open ocean.
- `graph.py`: Creates ranking charts by country and category in linear and log scales, plus monthly trend graphs (individual and trellis layouts). A command-line interface (CLI) lets users filter by a custom date range.
 
```mermaid
flowchart TB
    id1(fetch.py) -->
    id2[(raw_data.sqlite)] -->
    id3(parse.py) -->
    id4[(parsed_data.sqlite)] -->
    id5(graph.py) --> id6(PNG results)
```
 
## Design Decisions
 
### Why use an auto-incrementing ID instead of `event_id` as the primary key?
At first, I used `event_id` as the primary key for coordinate data because each event has its own `event_id`. However, this silently broke multi-point events. A single event, such as a cyclone, can have dozens of entries tracking its path over time, but only the last point of each event was stored.
 
I discovered this by manually inspecting a multi-point cyclone ([EONET_12376, Cyclone Dikeledi](https://zoom.earth/maps/satellite-hd/#view=-26.9,48,4.67z/date=2025-01-16,am)) and comparing its expected number of points with what was actually in the database. I fixed it in `fetch.py` by using an auto-incrementing `id` column with a composite `UNIQUE(event_id, lon, lat)` constraint.
 
### Why label unmatched coordinates as Antarctica or high seas instead of dropping them?
The EEZ and land boundaries only cover the territories of sovereign states. Coordinates outside them, such as those in Antarctica or the high seas, would otherwise be lost.
 
### Why use a spatial join instead of a simple loop?
A simple loop would work, but the spatial join processes the events much faster.
 
### Why use a trellis chart instead of one line chart with a shared axis?
On a shared axis, the dominant category flattened most other categories into nearly invisible lines near zero. The trellis layout gives each category its own y-axis, so each trend is visible while the shapes can still be compared side by side.
 
### Why use both linear and log scales?
EONET data is highly skewed. The linear scale shows the true proportions, while the log scale makes small values easier to see.
 
### Why offer both CLI arguments and input prompts in `graph.py`?
CLI arguments are faster and more flexible for users who know them. Input prompts are an alternative for users who do not.
 
## Features
- Handles user input, query parameters, database operations and common runtime errors.
- Warns users when the number of returned events reaches the query limit, as the data may be truncated.
- Processes data in batches during the spatial join and stores the results in a separate database.
 
## Technologies Used
 
- **Python 3.14.5**: programming language
- **SQLite 3.46.1**: storage for raw and processed data
- **Pandas 3.0.3**: data manipulation and analysis
- **GeoPandas 1.1.3**: geospatial analysis (spatial joins)
- **ijson 3.5.0**: memory-efficient JSON parsing
- **Requests 2.34.2**: HTTP requests to the EONET API
- **Matplotlib 3.11.0**: bar and line charts
- **EEZ_land_union v4**: land and sea boundaries for point-to-polygon mapping
- **Built-in libraries**: `json`, `time`, `datetime` and `logging`
 
## Installation
 
### Prerequisites
- Python 3.11 or later
- Git (optional, for cloning the repository)
- DB Browser for SQLite (optional, for viewing the databases)
 
### Install Python Dependencies
 
```bash
pip install -r requirements.txt
```
 
The EEZ Land Union dataset is already included in this repository.
 
## Usage
Run the three programs in this order:
 
```bash
python3 fetch.py   # fetches EONET data into raw_data.sqlite
python3 parse.py   # cleans and maps the data into parsed_data.sqlite
python3 graph.py   # saves the charts in the result_graph folder
```
 
Run time depends on the device, data size and internet connection. At best, all three programs finished in about 20 seconds.
 
## Current Limitations
- EONET does not publish an official API rate limit, so this project limits each query to, currently 20,000 events to avoid straining the server.
- The EEZ_land_union dataset is less accurate than a geospatial API.
- The point-to-polygon method only determines whether a coordinate falls within a territory.
- Country counts depend on what EONET's sources report, so they may be imbalanced.
- Polygon centroids are approximated by averaging the polygon's points, which is not a true geometric centroid.
 
NEDPA only processes what other sources report. It does not measure conditions on the ground.