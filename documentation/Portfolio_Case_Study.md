# Portfolio Case Study

## NYC Airbnb Market Intelligence — Tableau

### Scenario

Acting as a consultant to the New York City Tourism Board, I developed an interactive Tableau dashboard to explain how Airbnb price, location, room type, and listing activity vary across the city. The goal was to turn a large listing-level dataset into a decision-friendly geographic view for borough and neighbourhood promotion.

### Dataset

- 48,895 listing records
- 37,457 unique hosts
- 221 neighbourhoods
- Five boroughs
- 16 original fields
- 2019 market snapshot

### Analytical approach

1. Connected Tableau Public to the NYC Airbnb CSV and verified field roles and data types.
2. Built a drillable Neighbourhood Hierarchy and a calculated room category hierarchy.
3. created calculated fields for price normalization, neighbourhood-relative price, availability, and minimum-booking value.
4. Applied non-null filters to price, minimum nights, and the assignment-defined occupancy rate.
5. Created a listing-level map, borough price comparison, and price-versus-review view.
6. Added structured listing tooltips and dashboard guidance.
7. Implemented filter and highlight actions linking the borough bar chart to the map.
8. Published the finished workbook to Tableau Public and packaged the genuine `.twbx` workbook for reproducibility.

### Design decisions

- Used a consistent borough palette across map and bar chart.
- Made the map the dominant visual because location is central to tourism decisions.
- Sorted the borough price chart from highest to lowest for rapid comparison.
- Used listing ID at map detail level to preserve one mark per listing.
- Kept metric definitions visible in project documentation to distinguish assignment terminology from real-world interpretation.

### Results

The dashboard shows that Manhattan and Brooklyn dominate inventory but represent different visitor propositions. Manhattan has the clearest price premium; Brooklyn combines substantial supply with lower prices and high review volume. Queens and the Bronx extend the value segment. Neighbourhood-level exploration reveals that the largest inventory area is not necessarily the area with the most cumulative engagement.

### Skills demonstrated

Tableau Desktop/Public, hierarchy design, calculated fields, FIXED LOD expressions, data filtering, geographic visualization, visual hierarchy, dashboard actions, tooltip design, analytical storytelling, and portfolio documentation.

### Limitations and next iteration

The dataset does not contain booking transactions, guest origin, property capacity, or attraction/travel-time measures. A production version should add booking occupancy, realized revenue, seasonal demand, transit access, and tourism points of interest. It should also use robust price bands or median-focused views to reduce outlier sensitivity.
