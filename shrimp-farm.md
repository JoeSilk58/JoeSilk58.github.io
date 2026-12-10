[Home](index.html) | [About](about.html) | [Resume](resume.html) | [COVID-19](covid19.html) | [Kilauea](kilauea.html) | [Urban Trees](urban-trees.html) | [Shrimp Farm](shrimp-farm.html)

---

# Shrimp Farm Site Suitability – Gulf of Nicoya, Costa Rica

**Tools:** ArcGIS Pro, Raster Calculator, Spatial Analysis

**Completed:** October 2026

![Shrimp farm suitability map showing potential sites around the Gulf of Nicoya in Costa Rica](images/shrimp_farm_sites.png)

*Interactive version, live as of December 2026: [View Shrimp Farm Suitability Map](https://arcg.is/1H5eOW7)*

## The question

Where are the most suitable locations for developing sustainable shrimp farms around the Gulf of Nicoya in Costa Rica?

## Data

The analysis used GIS data representing distance to salt water, rivers, and roads, along with slope and land cover. These factors were combined to identify areas that met the project's suitability objective.

## Method

I used ArcGIS Pro to perform a raster-based suitability analysis. Using Raster Calculator, I combined the five criteria with different weights:

- Salt water: 4
- Rivers: 3
- Slope: 2
- Land cover: 1
- Roads: 1

The resulting suitability map identifies locations that meet the target objective. The black areas on the map represent the areas that meet the selected criteria.

## A design choice I made and why

I used a color ramp to make differences in suitability easier to see across the study area. I also included a north arrow, scale bar, and a short explanation of the analysis so someone looking at the map could understand what it represents.

## A limitation of this map

The map is based on the GIS criteria included in the analysis. It does not account for every real-world factor involved in developing a shrimp farm, such as water quality, environmental impacts, land ownership, permitting, or the cost of construction. A location that meets the GIS suitability criteria would still need additional investigation before it could be considered a viable site.

## What I would do differently

I would add more environmental and economic information to the analysis. Looking at water quality, protected areas, land ownership, and permitting requirements would help make the results more realistic and useful for actual planning.

---

[Back to all projects](index.html)
