# Tableau Build Guide

## Data model

Connect to `data/raw/AB_NYC_2019.csv` and retain the original 16 fields.

### Hierarchies

- **Neighbourhood Hierarchy:** Neighbourhood Group → Neighbourhood
- **Room Type Hierarchy:** Room Type → Room Category

### Calculations

Create the five expressions documented in [Calculated Fields](Calculated_Fields.md). Format Occupancy Rate as a percentage and the three price/value calculations as USD currency.

## Worksheets

### Price vs Reviews

- Columns: Reviews Per Month
- Rows: AVG(Price)
- Marks: Line
- Filter Reviews Per Month to non-null values

### NYC Listing Map

- Columns: AVG(Longitude)
- Rows: AVG(Latitude)
- Marks: Circle
- Color: Neighbourhood Group
- Size: SUM(Price)
- Detail: Neighbourhood, Id
- Tooltip: Name, Room Type, Calculated Host Listings Count, Price Difference, Total Revenue, Occupancy Rate, Price, Minimum Nights

### Borough Price Comparison

- Rows: Neighbourhood Group
- Columns: AVG(Average Price per Night)
- Marks: Bar
- Color: Neighbourhood Group
- Label: AVG(Average Price per Night)
- Sort descending

## Dashboard

Title: **NYC Airbnb Market Intelligence | 2019**

Place the listing map on the left and the borough price chart on the right. Keep the borough legend visible and use a short instruction explaining selection behavior.

### Actions

- **Filter Map by Borough:** source Borough Price Comparison; run on Select; target NYC Listing Map; map Neighbourhood Group to Neighbourhood Group; clearing selection shows all values.
- **Highlight Borough Listings:** source Borough Price Comparison; target NYC Listing Map; selected field Neighbourhood Group.

## Publishing

Open the dashboard, clear all selections, then use `Server → Tableau Public → Save to Tableau Public`. The published workbook is available through the URL stored in `submission/Tableau_Public_Link.txt`.
