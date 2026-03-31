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

## Use of AI

- Code Debugging: Assisting in identifying and resolving bugs.
- Drafting Documentation: Generate initial outlines and structural drafts for project documentation, ensuring all technical requirements are covered.

## Who did what- describe who did which part of the project

## Demo Video
