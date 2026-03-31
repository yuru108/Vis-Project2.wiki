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

## Data

## Sketches

## Visualization Components

## Discovery Possibilities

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

## Challenges + Future Work

One of the challenges we ran into was handling performance issues when rendering a large number of data points on the leaflet map. Since each data point is represented as a visual element, updating their positions during map interactions like zooming and dragging caused big lags. We realized that optimizing rendering by limiting the number of displayed points was one thing that was necessary to make smooth interactions.

Another challenge was managing the integration between multiple components, which involves the map, user interactions like brushing and animation, data processing, etc. It is a little challenging to keep these components synchronized. One example is updating highlighted points correctly when brushing or filtering. This action requires careful state management. Additionally, implementing the timeline animation makes it complicated to control playback and update the visualization over time as we have to consider every bar chart, timeline, and map to update as the brushing slide from left to right.

One potential improvement is transitioning from SVG-based rendering to a canvas-based approach which could make visualization to handle significantly larger datasets without performance issues. Additionally, the timeline animation could also be expanded with better controls like adjustable playback speed and the ability to jump to specific time ranges.

## Use of AI

- Code Debugging: Assisting in identifying and resolving bugs.
- Drafting Documentation: Generate initial outlines and structural drafts for project documentation, ensuring all technical requirements are covered.

## Who did what- describe who did which part of the project

**Dylan:**

**Sam:**

**Yu Jou:**

**Huy:**

Level 1 - Set up the leaflet map

I configured the Leaflet map by centering it on Cincinnati and defining zoom levels. Also implemented interactive tooltips with improved styling and hover effects like enlarging data points on hover for better visibility. Additionally, I handled data quality issues by filtering out records without coordinates and displaying the number of missing data points below the map.

Level 4 - Added brushing methods

Implemented brushing functionality to allow users to filter subsets of the data. I also resolved issues with incorrectly displayed data outside Cincinnati during zooming and filtering.

Level 8 - Animate the timeline

I developed the animation for the timeline by adding play and pause controls to guide the brushing process over time. This feature updates the visualization to reflect changes in the dataset across time intervals. I also ensured smooth interaction between the animation and the map updates.

## Demo Video
