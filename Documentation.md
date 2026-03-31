This is a Documentation for Data Visualization Project 2
Team members: Dylan Bok, Sam Winkelmann, Yu Jou Chang, Huy Nguyen

Huy (Leo) is taking:
- Project motivatation bullet point
- Challenges

Yuru is taking:
- Process - Libraries used bullet point
- AI

Sam:
- Sketches 
- Discover

Dylan:
- Section of Data
- Visualization component bullet point

ALL:
- Who did what
- Video (maybe) or 1-2 people can take it

## Motivation For the Project

We were motivated by the need to better understand spatial patterns and trends within large datasets, especially those involving geographic information systems such as potholes service requests. Raw data tables make it a bit difficult to identify meaningful insights when there are thousands of records that include location, time, neighborhood, and such. By visualizing this data on a leaflet map, users can absolutely understand the ease of exploring patterns like response times, priority, neighborhoods, and departments.

Another key motivation was to create an interactive user experience. Instead of using static charts, we created this project to expose users with engaging data visualizations through filtering, brushing, and animation. This interactivity helps them uncover insights like how service requests evolve over time or how specific subsets of data compare to the overall dataset. The goal of this project is to transform complex data into meaningful visual exploration tools.

---

## Data

### Data Selection Rationale

Our project intentionally goes far beyond the minimum set of fields required to build a basic 311‑service visualization. While the core attributes—**SR_TYPE, SR_TYPE_DESC, PRIORITY, DEPT_NAME, METHOD_RECEIVED, NEIGHBORHOOD, TIME_RECEIVED, DATE_CREATED, PLANNED_COMPLETION_DAYS, DATE_CLOSED**—are sufficient for a simple plot‑and‑filter map, they do not capture the full operational context of how Cincinnati’s service requests move through the system.

To support deeper analysis, future expansion, and more meaningful visualizations, we retained a significantly broader set of fields, including:

- **Service metadata:** SR_TYPE, SR_TYPE_DESC, PRIORITY  
- **Departmental structure:** DEPT_CODE, DEPT_NAME, DEPT_DIVISION  
- **Location detail:** ADDRESS, LOCATION, NEIGHBORHOOD, ZIPCODE, LATITUDE, LONGITUDE, COMMUNITY_COUNCIL_NEIGHBORHOOD  
- **Submission details:** METHOD_RECEIVED, DATE_TIME_RECEIVED, TIME_RECEIVED  
- **Lifecycle timestamps:** DATE_CREATED, DATE_CLOSED, DATE_STATUS_CHANGE, TIME_STATUS_CHANGE, DATE_LAST_UPDATE, TIME_LAST_UPDATE  
- **Operational planning fields:** PLANNED_RESPONSE_TIME, PLANNED_END_DATE, PLANNED_COMPLETION_DAYS, DATE_REVISED_COMPLETION, DATE_REVISED_COMPLETION_REASON  
- **Dispatch and collection fields:** DATE_DISPATCHED, TIME_DISPATCHED, COLLECTION_DAY, COLLECTION_ROUTE, COLLECTION_DIST, COLLECTION_SPECIAL_DATE  
- **Property and street attributes:** PROPTY_CITY_OWNED_YN, PROPTY_CITY_DEPT_OWNER, STREET_NO, STREET_DIRECTION, STREET_NAME  
- **Specialized fields:** REQUEST_RETURN_CALL, NUM_POTHOLES, POLICE_DISTRICT, POLICE_RPT_AREA  

### Why We Kept More Than the Minimum

Keeping this expanded set of fields served several purposes:

- **Future‑proofing the project:** The additional fields allow us to build richer views—such as departmental performance dashboards, neighborhood‑level comparisons, or temporal analyses—without re‑extracting or re‑cleaning the dataset.  
- **Supporting exploratory analysis:** Many insights discovered during development came from fields not included in the minimum requirements. Retaining them gave us flexibility to test hypotheses, validate assumptions, and better understand the data’s structure.  
- **Enabling multi‑dimensional visualizations:** Fields like dispatch times, revised completion dates, or police district boundaries open the door to layered maps, timelines, and performance metrics that go beyond simple point plotting.

### Data Reduction and Cleaning

Although we kept a wide range of fields, the dataset was not used “as‑is.” A PowerShell script was used to systematically remove columns that were clearly irrelevant, redundant, or unusable. This ensured that the final dataset remained manageable while still preserving analytical depth.

---

## Sketches
Basic Sketch concept - 
<img width="887" height="463" alt="image" src="https://github.com/user-attachments/assets/da9c1fb9-8e8d-4adc-bf23-6657172d29a7" />


## Visualization Components

### Map Interactions

- **Color‑By Control** — A dropdown that changes how each point on the map is colored. Users can switch between attributes such as priority, neighborhood, or time‑to‑close to reveal different patterns in the data.  

![getsitecontrol__compress-gif__free](https://github.com/user-attachments/assets/9008d53e-ac92-4ab8-b517-820f688c7b31)

- **Heatmap Toggle** — A button that transforms the individual points into a heatmap representation, making it easier to see clusters and density patterns across the city.  

![getsitecontrol__compress-gif__free (1)](https://github.com/user-attachments/assets/f7decae8-1196-480d-a63a-33e8c0fef028)

- **Brush Tool** — When activated, the brush allows users to click‑and‑drag across the map to isolate a specific region. Only the selected points remain active, and the timeline and bar charts automatically update to reflect that subset.  

![getsitecontrol__compress-gif__free (2)](https://github.com/user-attachments/assets/09888196-c7d0-46e8-ba96-a7b5f1c9278b)

- **Service Type Selector & Search** — A dropdown paired with a search bar that lets users quickly filter which service types appear on the map and bar charts. This avoids scrolling through a long list and makes it easy to focus on a single category or a small group.  

![getsitecontrol__compress-gif__free (3)](https://github.com/user-attachments/assets/181e5bb8-edd3-4bb7-9985-8e8a06450585)

### Timeline Interaction

The timeline provides a temporal view of the dataset and is tightly linked to the map and bar charts.

- Users can drag across the timeline to limit the visible data to a specific date range.
- The play button animates the data over time, allowing users to watch how service requests evolve across the city.  

![getsitecontrol__compress-gif__free (5)](https://github.com/user-attachments/assets/e4816672-16f6-4cf2-964d-2fa846d4aa0a)

![getsitecontrol__compress-gif__free (4)](https://github.com/user-attachments/assets/380b8c77-6431-457c-a6c1-5bd4081d6d1c)

### Bar Chart Interaction

The bar charts offer a summarized view of the data and are fully synchronized with the map and timeline.

- Each bar represents a grouped value, such as counts by neighborhood or service type.
- Clicking a bar filters the entire system, updating the map and timeline to show only the selected subset.
- The bar charts support both broad overviews and precise filtering, making them useful for exploring patterns at multiple levels.  

![getsitecontrol__compress-gif__free (6)](https://github.com/user-attachments/assets/5bb7ee3b-ecdf-4111-8968-f9828c3236b9)

---

## Discovery Possibilities
The customization options in our project allow the user to explore and discover many patterns relating to the 311 data.  
By selecting one of the bars at the bottom, it will filter the data on the map and in the timeline, which allows the user to see more specific data, especially relating to individual neighborhoods.  It's very easy to see the difference between neighborhoods by toggling between them.  An interesting discovery here is the very large spike in September for East Price Hill.  The overall activity for this time period was pretty low, so we can tell something happened locally to cause all the activity.
<img width="2201" height="1222" alt="image" src="https://github.com/user-attachments/assets/a0b3d72a-1fb2-4569-a9ba-0d0e1c2aef50" />
Brushing on the map affects the other visualizations, so you can see how certain time periods distribute according to neighborhood, contact method, department, and priority.  The user can also combine these filters, by highlighting the map and then highlighting the timeline to see how the data reflects in the bar charts, or they could select a bar and brush the map to see how the distribution looks on the timeline.  The customization allows the user to see many different patterns however they can think to combine them.

<img width="969" height="536" alt="image" src="https://github.com/user-attachments/assets/c400f9e1-6be6-47d3-b9d6-53a549ca493b" />
<img width="2185" height="1241" alt="image" src="https://github.com/user-attachments/assets/cbb5838b-59d3-4f42-a272-b1610eaaff8b" />


## Process, Libraries, Code Structure, Link to Code

### Libraries
* D3.js (v7): The primary engine for data binding, scale transformations, and rendering SVG-based charts (Timeline, Stacked Bar Charts) and complex brushing interactions.
* Leaflet.js: Powering the interactive map, handling basemap layer toggling, and managing geographic coordinate projections.
* Leaflet.heat: A specialized plugin used to aggregate thousands of points into a performant Heatmap mode for density analysis.
* Google Fonts (Inter): Integrated to ensure clean, modern, and highly legible typography across all dashboard UI elements.


### Structure

```
Vis-Project2/
├─ index.html          # Main dashboard entry point and layout
├─ css/
│  ├─ style.css        # Global dashboard layout and UI components
│  └─ timeline.css     # Specific styling for the D3 timeline
├─ data/
│  └─ Cincinnati311.csv # Source dataset of 311 service requests
├─ js/
│  ├─ main.js          # App controller: data loading, cleaning, and global state
│  ├─ leafletMap.js    # Map logic: point styling, map brush, and heatmap toggle
│  ├─ timeline.js      # Timeline: rendering, hover tooltips, and playback
│  └─ barchart.js      # Attributes: stacked bar charts and category selection
└─ powerScript.ps1     # The Script used for initial data preprocessing
```

### How to Access & Run

* Direct Access: Open [this page](https://yuru108.github.io/Vis-Project2/)
* Local Execution:
  1. Clone the repo from [Github](https://github.com/yuru108/Vis-Project2)
  2. Run it with any local server

---

## Challenges + Future Work

One of the challenges we ran into was handling performance issues when rendering a large number of data points on the leaflet map. Since each data point is represented as a visual element, updating their positions during map interactions like zooming and dragging caused big lags. We realized that optimizing rendering by limiting the number of displayed points was one thing that was necessary to make smooth interactions.

Another challenge was managing the integration between multiple components, which involves the map, user interactions like brushing and animation, data processing, etc. It is a little challenging to keep these components synchronized. One example is updating highlighted points correctly when brushing or filtering. This action requires careful state management. Additionally, implementing the timeline animation makes it complicated to control playback and update the visualization over time as we have to consider every bar chart, timeline, and map to update as the brushing slide from left to right.

One potential improvement is transitioning from SVG-based rendering to a canvas-based approach which could make visualization to handle significantly larger datasets without performance issues. Additionally, the timeline animation could also be expanded with better controls like adjustable playback speed and the ability to jump to specific time ranges.

## Use of AI

- Code Debugging: Assisting in identifying and resolving bugs.
- Drafting Documentation: Generate initial outlines and structural drafts for project documentation, ensuring all technical requirements are covered.

## Who did what- describe who did which part of the project

**_Dylan_:**

Level 1 – Environment Setup and Data Preparation

I was responsible for getting the project off the ground by setting up the initial development environment, integrating the starter code, and ensuring the project structure was ready for collaborative work. A major part of this phase involved preparing the dataset. The raw 311 data contained many unnecessary or inconsistent fields, so I created a PowerShell script to clean, filter, and standardize the data into a format that was easier to work with throughout the rest of the project.

Level 6 – Additional Service Types

My primary responsibility for this milestone was expanding the system to support multiple service types beyond the initial example. I refined the existing codebase and implemented a selection mechanism that allows users to choose which service categories they want to visualize. This selection dynamically updates both the map and the bar charts, ensuring the interface stays consistent across all views. I also built the key UI component that displays the names of all available service types, making the system more intuitive and scalable.

Additional Contributions – Bug Fixes

Throughout development, I frequently handled bug‑fixing tasks, especially issues introduced during branch merges or from inconsistencies in the starter code. Some bugs were minor visual glitches, while others affected data flow or rendering. Even when the issues weren’t critical, I prioritized resolving them to keep the project stable and maintain a clean user experience.

Additional Contributions – Styling and Visual Design

I was also responsible for shaping the final look and feel of the webpage. While the project would have functioned without these improvements, I felt it was important for the interface to reflect the quality of the work behind it. I refined the layout, styling, and visual presentation so the final product felt cohesive and polished rather than empty or unfinished. These changes helped ensure that the visual design supported the functionality instead of distracting from it.


**_Sam_:**

Level 3: I was first responsible for adding in the bar chart visualizations of the other data attributes.  I pulled the data in and transferred it into the bar charts, since that data was not available visibly on the map, so this allows the users to see more detail without having to hover for tooltips.

Level 4: I also worked on the Linked interactions relating to the bar charts, so that interacting with the map and the timeline would affect the data on the bar charts in real time.  I also added in the ability to filter a single bar to single out that subset of the data on the map and the timeline.

Level 7: I was also primarily responsible for the implementation of the heatmap functionality.  This allows the user to see the relative distribution of the data, especially when coupled together with brushing on either the timeline or the selection of a single bar from a bar chart. It looks especially good when combined with the timeline play feature, as it shows how the concentration changes over time for the year.

**_Yu Jou_:**

Level 2 – Timeline Visualization
I was responsible for designing and implementing the Timeline component, which serves as the primary view for temporal analysis of the 311 service requests. I developed the core functionality and user interface for the daily trend chart, ensuring it accurately reflects call volumes over the year.

Level 4 & 5 – Linked Interactions and Cross-Filtering Logic
I also architected the interactive logic that connects visualization components. I implemented and refactored the cross-chart interaction system, allowing for seamless linked filtering across the timeline and map. This included developing the data filtration engine that updates the entire dashboard state when a selection is made. I also implemented the map brush mode toggle, enabling users to switch between different interaction states to explore spatial and attribute data simultaneously.

**_Huy_:**

Level 1 - Set up the leaflet map

I configured the Leaflet map by centering it on Cincinnati and defining zoom levels. Also implemented interactive tooltips with improved styling and hover effects like enlarging data points on hover for better visibility. Additionally, I handled data quality issues by filtering out records without coordinates and displaying the number of missing data points below the map.

Level 4 - Added brushing methods

Implemented brushing functionality to allow users to filter subsets of the data. I also resolved issues with incorrectly displayed data outside Cincinnati during zooming and filtering.

Level 8 - Animate the timeline

I developed the animation for the timeline by adding play and pause controls to guide the brushing process over time. This feature updates the visualization to reflect changes in the dataset across time intervals. I also ensured smooth interaction between the animation and the map updates.

## Demo Video
