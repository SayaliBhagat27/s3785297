# Midterm Assignment – Answer Sheet

**Student name:** _Sayali Bhagat_
**Date:** _16 December 2026_

## Preparation: existing Digital Twins

### Example 1: _Helsinki Energy and Climate Atlas_

**Link for access:** _[URL](https://kartta.hel.fi/3d/atlas)_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _To support sustainable urban planning by assessing building energy consumption, renovation opportunities and renewable energy potential._ |
| What questions can it answer? | _What is a building's estimated energy demand? How much solar radiation reaches its roof and facades? How might heating demand change under future climatic conditions?_ |
| What is positive? | _It integrates continuously updated semantic 3D city models with building registers, consumption data and environmental simulations._ |
| What would you have done differently? | _I would introduce interactive building modifications to assess how proposed developments affect sunlight availability in surrounding buildings.._ |
| Who are the target audience and stakeholders? | _Municipal planners, housing companies, residents and energy service providers._ |
| How are outcomes measured? | _Energy consumption, simulated heating demand, solar radiation and geothermal energy potential._ |

**Reference:** [City of Helsinki – Helsinki 3D](https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d)

### Example 2: _Zürich 4D – Digital Twin of Zürich_

**Link for access:** [_URL_](https://www.stadt-zuerich.ch/de/stadtleben/stadtportraet/zuerich-digital/zuerich-vier-d.html)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _To support urban planning by representing the city's existing buildings, proposed developments and spatial changes over time._ |
| What questions can it answer? | _How will proposed developments influence the urban landscape? How has the built environment changed over time?_ |
| What is positive? | _It integrates regularly updated 3D geospatial data with planned developments and historical city models, supporting spatial and temporal analysis._ |
| What would you have done differently? | _would add quantitative scenario comparisons between additional housing capacity and cumulative sunlight loss at the neighbourhood level, so planners can compare several extensions at once instead of judging each proposal separately._ |
| Who are the target audience and stakeholders? | _Municipal planners, architects, developers, researchers and citizens._ |
| How are outcomes measured? | _Building heights, spatial relationships, development changes over time and simulation outputs such as shadow extent._ |

**Reference:** [The Digital Twin of the City of Zurich for Urban Planning (2020)](https://doi.org/10.1007/s41064-020-00092-2)

## 1. Decision Making

### 1.1 Your study case

**Study case:** _"A 3D Urban Digital Twin for Evaluating Vertical Housing Densification and Sunlight Trade-offs in Enschede"
Enschede's Woonvisie 2024 sets an ambition to add 9,300 homes by 2032, prioritising development within the existing city. Vertical densification (optoppen), which involves adding storeys to existing buildings, offers an opportunity to increase housing capacity without consuming additional land. However, increased building heights can reduce direct sunlight received by neighbouring homes, affecting residential liveability.
Mekkelholt, a residential neighbourhood in northern Enschede, is selected after a preliminary visual assessment of 3DBAG building models across five neighbourhoods: Wesselerbrink, Mekkelholt, Deppenbroek, Boddenkamp and Stroinkslanden. Mekkelholt presents a suitable combination of apparently flat-roofed apartment blocks, varying building heights, orientations and spacing. Approximately 10–20 buildings will be selected within a compact study area to investigate individual and cumulative sunlight impacts._
**Reference:** [Gemeente Enschede – Woonvisie 2024](https://zoek.officielebekendmakingen.nl/gmb-2024-148660.html)

**What is your Digital Twin goal?**

_The goal is to develop an interactive 3D web-based Digital Twin that supports municipal planners in identifying suitable buildings for vertical densification while minimising negative impacts on neighbouring sunlight availability. Users will be able to simulate additional storeys on individual or multiple buildings, estimate additional housing capacity and compare sunlight impacts under configurable assessment criteria.
Unlike a one-time 3D assessment, the Digital Twin maintains stored scenarios and supports reassessment following building data updates. It is intended for preliminary planning rather than structural feasibility or formal sunlight compliance assessment._

**What questions can your Digital Twin answer?**

 _-Which buildings are potential candidates for vertical densification based on their existing geometry and roof characteristics?_
 _- How do vertical extensions affect direct sunlight availability on neighbouring building façades?_
 _- What are the cumulative sunlight impacts when multiple buildings are extended simultaneously?_
 _- Which development scenarios offer the most favourable trade-off between additional housing capacity and sunlight loss?_
_- How do previously assessed development scenarios change when the underlying building data is updated?_
 

**Who are your target audience and stakeholders?**


| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| _Municipal spatial planners_ | _Professionals responsible for urban development and housing planning_ | _Increased housing capacity with limited negative impacts_ | _Updated building information, scenario comparison and measurable indicators_ | _High as they are familiar with GIS and spatial planning tools _ | _High as they have expertise in urban development and planning_ |
| _Housing corporations_ | _Organisations managing residential properties_ | _Identification of potential housing expansion opportunities_ | _Building-level screening and estimated housing capacity_ | _Medium as they are familiar with property maps and spatial information_ | _High as they have experience in housing development and management_ |
| _Local residents_ | _People living in and around the study area_ | _Preservation of sunlight and residential liveability_ | _Accessible visualisation of potential development impacts_ | _Low as they generally have limited experience with specialised geospatial tools_ | _Medium as they have first-hand knowledge of neighbourhood living conditions_ |

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Municipal spatial planners require an interactive decision-support tool which helps them to identify potential vertical densification opportunities, evaluate their impacts on neighbouring buildings and compare alternative development scenarios. _Municipal spatial planners require an interactive decision-support tool for identifying vertical densification opportunities and comparing development impacts. Essential functionalities include candidate selection, scenario generation, housing estimation, sunlight assessment, scenario comparison, dataset updates and API access. Threshold sensitivity analysis is a secondary functionality.__

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Additional floor area_ | _Footprint × added floors_ | _m²_ | _Per scenario_ |
| _Estimated additional homes_ | _Additional floor area multiplied by usable floor area share and divided by assumed dwelling size_ | _Number of dwellings_ | _Per scenario_ |
| _Direct sunlight duration_ | _Duration of unobstructed direct sunlight at representative façade points on selected assessment dates_ | _Hours/day_ | _Per scenario and assessment date_ |
| _Sunlight loss_ | _Existing minus proposed sun hours per point_ | _Hours/day and %_ | _Per scenario_ |
| _Affected façade points_ | _Number of façade points falling below the selected sunlight threshold following extension_ | _Count_ | _Per scenario_ |
| _Threshold sensitivity_ | _Number of buildings whose assessment outcome changes when the minimum sunlight threshold is adjusted_ | _Count_ | _Per threshold change_ |
| _Cumulative sunlight loss_ | _Total sunlight loss across assessed façade points when multiple buildings are extended together_ | _Point-hours/day_ | _Per combined scenario_ |
| _Housing–sunlight trade-off_ | _Comparison of estimated additional homes against cumulative sunlight loss_ | _Dwellings and point-hours/day_ | _Per scenario_ |
| _Model currency_ | _Release date and version of the building datasets used in the Digital Twin_ | _Date and version ID_ | _Monthly update check_ |


## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _3D building models (LoD1.2; LoD2.2 where roof shape matters)_ | _Existing building geometry, roof identification and sunlight analysis_ | _Yes_ | _Open data (CC BY 4.0)_ | _[3DBAG](https://3dbag.nl/en/download)_ | _Download CityJSON or GeoPackage tiles for the study area and record the release version_ |
| _Building footprints and attributes (BAG)_ | _Building identification, residential use, construction year and identifiers for joining to 3DBAG_ | _Yes_ | _Open data (Public Domain Mark 1.0)_ | _[PDOK BAG OGC API](https://api.pdok.nl/kadaster/bag/ogc/v2)_ | _Query building and residential-unit records by area and join using building identifiers_ |
| _Digital Terrain Model (AHN4)_ | _Ground elevation and terrain representation_ | _Yes_ | _Open data (CC0 1.0)_ | _[AHN](https://www.ahn.nl/dataroom)_ | _Download GeoTIFF elevation data covering the study area_ |
| _Neighbourhood boundaries_ | _Delineation of Mekkelholt and spatial context_ | _Yes_ | _Open data with CBS and Kadaster attribution_ | _[CBS Wijk- en Buurtkaart 2026](https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/wijk-en-buurtkaart-2026)_ | _Download GeoPackage boundaries and extract Mekkelholt_ |
| _Solar position data_ | _Calculation of solar azimuth and elevation for sunlight analysis_ | _Yes (computed)_ | _Open-source library (BSD 3-Clause)_ | _[pvlib Python](https://pvlib-python.readthedocs.io/)_ | _Calculate using geographical coordinates, dates and times_ |
| _Housing estimation parameters_ | _Define assumed dwelling size, storey height and usable floor area share to estimate additional housing capacity_ | _Partly_ | _Public documents and project-defined assumptions_ | _[Municipality of Enschede](https://www.enschede.nl/)_ | _Review housing documents and define adjustable parameters_ |
| _Sunlight assessment criteria_ | _Define sunlight thresholds and assessment dates based on the light TNO norm_ | _Partly_ | _Public guidelines_ | _[IPLO – Bezonning](https://iplo.nl/thema/licht/bezonning/), [Enschede municipal document, Section 4.19](https://api1.ibabs.eu/publicdownload.aspx?id=dad06179-be48-47fc-8c9b-5d4f32337e6d&site=enschede#page=35)_ | _Configure TNO-inspired thresholds for preliminary façade-based screening_ |
| _Proposed building extensions_ | _Simulation of individual and combined vertical densification scenarios_ | _No – generated within the project_ | _Project-generated data_ | _Digital Twin_ | _Extrude additional storeys programmatically using Python_ |
| _Scenario results and dataset versions_ | _Scenario comparison, historical records and reassessment following data updates_ | _No – generated within the project_ | _Project-generated data_ | _Digital Twin_ | _Store scenario definitions, calculated indicators and version metadata in an SQLite database_ |

**Data licensing and sharing**
Source datasets will retain their original licensing and attribution information. Dataset versions and access dates will be documented. Project-generated code and assessment results will be shared through GitHub, subject to source licensing conditions.
### Level of Detail (LoD)
LoD1.2 is sufficient for preliminary neighbourhood-scale sunlight analysis, while LoD2.2 provides detailed roof geometry for candidate selection and more accurate shadow calculations. Higher levels of detail are unnecessary for façade-based screening. This balances accuracy, computational efficiency and project feasibility.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_The 3DBAG building models will form the primary spatial representation of the Digital Twin. BAG attributes will be linked through unique building identifiers to identify residential buildings, while CBS neighbourhood boundaries will define the study area. AHN elevation data will provide terrain information where required. Spatial datasets will be aligned using a common coordinate reference system (EPSG:28992)._

_Proposed building extensions will interact with existing building geometries and computed solar positions to determine sunlight obstruction. Housing estimation parameters will be combine with additional floor area to estimate potential housing capacity. Calculated sunlight durations will be evaluated against configurable TNO-inspired thresholds._

_Building identifiers will connect development scenarios, assessment results and and dataset versions within a database. When updated building information become available, affected scenarios will be identified and reassessed, maintaining the connection between the physical neighbourhood and its Digital Twin._

### 3.2 How can you process the data?

_1. Download and integrate 3DBAG, BAG and supporting spatial datasets using a common coordinate reference system.
2. Identify potential candidate buildings based on residential use, roof shape and existing building height.
3. Generate one or two additional storeys using Python and create representative measurement points on neighbouring residential façades.
4. Calculate solar azimuth and elevation at regular time intervals for selected assessment dates using pvlib.
5. Apply 3D ray casting to calculate direct sunlight duration under existing and proposed building configurations.
6. Calculate additional floor area, estimated homes, sunlight loss and threshold attainment. Compare individual and combined extensions to evaluate housing–sunlight trade-offs.
7. Store scenarios and calculated indicators in SQLite and provide access through a REST API and an interactive 3D interface.
8. Periodically check for updated building datasets, identify changes and reassess affected development scenarios._

### 3.3 Flowchart

```mermaid
flowchart TD
    A[3DBAG and BAG] --> E[Data integration]
    B[AHN terrain data] --> E
    C[CBS neighbourhood boundary] --> E
    E --> F[Existing 3D neighbourhood model]
    F --> G[Candidate building selection]
    G --> H[Generate additional storeys]
    F --> J[Baseline sunlight analysis]
    H --> K[Proposed sunlight analysis]
    D[Solar positions] --> J
    D --> K
    H --> L[Housing capacity estimation]
    J --> M[Scenario comparison]
    K --> M
    L --> M
    N[Sunlight assessment criteria] --> M
    M --> O[(Scenario and results database)]
    O --> P[REST API]
    P --> Q[Interactive 3D interface]
    Q --> R[Planning decisions]
    Q --> H
    S[Periodic building data updates] --> E
    S --> T[Reassessment of stored scenarios]
    O --> T
    T --> H
    R -. Potential physical development .-> U[Physical neighbourhood]
    U -. Changes reflected in source datasets .-> S
```

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Data preparation | Spatial clipping, attribute joining and coordinate alignment | QGIS, GeoPandas, PyProj | Reproducible processing with visual checks in QGIS |
| Candidate selection | Filter by residential use, building height and roof geometry | GeoPandas, Shapely | Automated building-level screening |
| 3D geometry processing | Mesh processing and extrusion of additional storeys | Python, Trimesh | Programmatic generation of individual and combined extensions |
| Solar position calculation | Calculate solar azimuth and elevation | pvlib | Established solar position algorithms |
| Sunlight analysis | 3D ray casting from façade points towards the sun | Trimesh, NumPy | Supports automated scenario analysis and API integration, unlike a primarily desktop-based workflow using UMEP. Accelerated ray casting or reduced sampling density can improve performance |
| Threshold evaluation | Evaluate sunlight duration against configurable criteria | Python, YAML | Allows assessment criteria to be modified without changing the calculation code |
| Housing and scenario assessment | Floor area estimation and indicator comparison | Python, Pandas | Flexible housing calculations and scenario comparison |
| Data storage | Store scenarios, indicators and dataset versions | SQLite, GeoPackage | Lightweight, file-based storage without the server setup required by PostGIS |
| Data updates | Dataset version checking and change detection | Python, Requests | Supports periodic updates and scenario reassessment |
| Service provision | REST API with OpenAPI documentation | FastAPI | Direct integration with custom Python calculations, with less configuration than a broader geospatial service framework such as pygeoapi |
| 3D visualisation | Interactive web-based 3D interface | CesiumJS, HTML, CSS, JavaScript | Supports georeferenced 3D visualisation and scenario interaction. Streamlit with pydeck provides a simpler fallback |
| Validation | Visual checks and numerical testing | QGIS, pytest | Supports geometry verification, calculation testing and reproducibility |

**Related work**
Existing tools such as [Schaduwplan](https://schaduwplan.nl/) support building-level sunlight assessments. The proposed Digital Twin does not aim to introduce a new sunlight calculation method. Instead, it focuses on neighbourhood-scale screening, cumulative development scenarios, housing–sunlight trade-offs and reassessment following building data updates. Where comparable assessment conditions are available, selected results will be cross-checked against existing sunlight assessment tools.

### 3.5 System architecture and standards

```mermaid
flowchart TD
    subgraph A[Data sources]
        A1[3DBAG - CityJSON]
        A2[BAG - OGC API]
        A3[AHN - GeoTIFF]
        A4[CBS - GeoPackage]
    end
    subgraph B[Data storage]
        B1[Processed spatial data - GeoPackage]
        B2[Scenarios and results - SQLite]
        B3[Assessment criteria - YAML]
    end
    subgraph C[Processing layer - Python]
        C1[Data integration and update checks]
        C2[3D scenario generation]
        C3[Solar position and ray casting]
        C4[Housing and sunlight indicators]
    end
    subgraph D[Service layer]
        D1[FastAPI - REST API]
        D2[OpenAPI documentation]
    end
    subgraph E[Presentation layer]
        E1[CesiumJS 3D viewer]
        E2[Scenario controls and indicators]
        E3[Municipal spatial planner]
    end
    A --> C1
    C1 --> B1
    B1 --> C2
    C2 --> C3
    C3 --> C4
    B3 --> C4
    C4 --> B2
    B2 <--> D1
    D1 --> D2
    D1 <--> E1
    D1 <--> E2
    E3 <--> E1
    E3 <--> E2
    D1 --> C2
    C1 -->|Reassess stored scenarios| C2
```

The Digital Twin follows a layered architecture separating data storage, processing, services and visualisation. This allows individual components to be updated independently and supports reproducible analysis.

**Consumed and provided services**

| Service | Type | Standard | Purpose |
| --- | --- | --- | --- |
| PDOK BAG API | Consumed | OGC API – Features | Retrieve building footprints and attributes |
| 3DBAG data access | Consumed | CityJSON | Obtain semantic 3D building models |
| Digital Twin API | Provided | REST, OpenAPI, JSON and GeoJSON | Retrieve buildings, create scenarios and access assessment results |

A Python-based web architecture is preferred over a standalone QGIS or Blender workflow because it supports automated calculations, persistent scenarios, periodic data updates and access through external applications.

## 4. Insights

### 4.1 UI mockup 
![UI mockup of the Digital Twin](figures/ui-mockup.png)
*Interface mockup developed using HTML, CSS and JavaScript. Displayed assessment results are illustrative.*
### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

- Navigate the 3D neighbourhood model through zooming, panning and rotation.
- Select individual or multiple candidate buildings and specify the number of additional storeys.
- Configure assessment dates, sunlight thresholds and housing estimation parameters.
- Run the analysis and visualise proposed extensions and sunlight impacts.
- Save and compare development scenarios.
- Check dataset versions and reassess stored scenarios following building data updates.

**What are the expected outcomes?**

- Identification of potential buildings for vertical densification.
- Estimation of additional floor area and housing capacity.
- Spatial visualisation of sunlight loss and affected façade points.
- Comparison of individual and cumulative development impacts.
- Identification of favourable housing–sunlight trade-offs to support municipal planning decisions.
- Updated assessment results as the physical neighbourhood changes.
  
  ## 5. Work plan

| Week | Planned activities | Expected outcome |
| --- | --- | --- |
| 17–23 December | Collect datasets, define the study area and prepare building geometries | Integrated spatial dataset and candidate buildings |
| 24 December–3 January | Develop 3D geometry processing and additional storey generation | Existing and proposed building models |
| 4–10 January | Implement solar position calculations, ray casting and housing estimation | Sunlight and housing assessment indicators |
| 11–17 January | Develop scenario storage, dataset update mechanism and REST API | Functional backend and documented API |
| 18–21 January | Integrate the 3D interface, test calculations and prepare the presentation | Working Digital Twin prototype |
| 22 January | Submit presentation and demonstration video | Prototype demonstration |
| 23–29 January | Refine functionality, complete validation and final documentation | Final Digital Twin submission |

### Risks and fallback strategies

| Risk | Fallback strategy |
| --- | --- |
| Limited availability of 3DBAG data | Use an available dataset release or simplified building geometries |
| Slow ray casting calculations | Use an accelerated ray backend, simplified meshes or fewer measurement points |
| No new building dataset release | Test the update mechanism using controlled changes to building data |
| Difficulties integrating CesiumJS | Use Streamlit and pydeck as a simpler alternative |
| Limited development time | Reduce the study area and prioritise core functionalities |
