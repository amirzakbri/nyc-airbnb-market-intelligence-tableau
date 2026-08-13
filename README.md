# NYC Airbnb Market Intelligence | Tableau

[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Live%20Dashboard-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/NYC_Airbnb_Market_Intelligence_2019/NYCAirbnbMarketDashboard?:showVizHome=no)
![Dataset](https://img.shields.io/badge/Dataset-48%2C895%20listings-2F6B7C)
![Year](https://img.shields.io/badge/Market-NYC%202019-4E79A7)

An interactive Tableau analysis of New York City's 2019 Airbnb market, developed for a tourism-board scenario. The project explores listing concentration, pricing, room types, neighbourhood-level positioning, and review activity across all five boroughs.

![NYC Airbnb Market Intelligence dashboard](assets/nyc-airbnb-dashboard.png)

## Live dashboard

Explore the published workbook on [Tableau Public](https://public.tableau.com/views/NYC_Airbnb_Market_Intelligence_2019/NYCAirbnbMarketDashboard?:showVizHome=no).

Select a borough in the bar chart to filter the listing map. Hover over marks to inspect listing name, room type, price, minimum stay, neighbourhood price difference, minimum-booking revenue, availability rate, and host listing count.

## Business question

How can the NYC Tourism Board understand the distribution, price positioning, and accommodation mix of Airbnb listings to inform borough- and neighbourhood-level visitor promotion?

## Headline findings

- Manhattan and Brooklyn account for **85.4%** of the city's 48,895 listings, making them the core of market supply.
- Manhattan has the highest assignment-defined average price per night at **$86.95**, about **51% above Brooklyn's $57.43**.
- Entire homes/apartments represent **52.0%** of listings and average **$211.79** per listed nightly price, compared with **$89.78** for private rooms.
- Williamsburg has the largest neighbourhood inventory (**3,920 listings**), while Bedford-Stuyvesant records the highest total review volume (**110,352 reviews**).
- Queens and the Bronx offer lower median nightly prices—**$75** and **$65**, respectively—supporting value-oriented visitor positioning.

## Dashboard components

- **Listing map:** 48,895 marks positioned with latitude and longitude, colored by borough, sized by price, and detailed by neighbourhood and listing ID.
- **Borough comparison:** sorted bar chart of average price per night across the five boroughs.
- **Price–review analysis:** line view relating average listing price to monthly review activity.
- **Interactions:** borough filter action and borough highlight action from the bar chart to the map.
- **Tooltips:** listing-level details plus four calculated business metrics.

## Tableau techniques demonstrated

- Neighbourhood and room-type hierarchies
- IF/ELSE classification logic
- FIXED Level of Detail calculation
- Calculated measures and currency/percentage formatting
- Non-null filtering
- Geographic visualization with listing-level detail
- Custom tooltips
- Dashboard filter and highlight actions
- Packaged workbook and Tableau Public publishing

## Calculated fields

```tableau
// Room Category
IF [Room Type] = "Entire home/apt" THEN "Entire Place"
ELSEIF [Room Type] = "Private room" THEN "Private Room"
ELSEIF [Room Type] = "Shared room" THEN "Shared Room"
ELSE "Other"
END
```

```tableau
// Average Price per Night
[Price] / [Minimum Nights]
```

```tableau
// Price Difference
[Price] - { FIXED [Neighbourhood] : AVG([Price]) }
```

```tableau
// Total Revenue
[Price] * [Minimum Nights]
```

```tableau
// Occupancy Rate (assignment-defined)
[Availability 365] / 365
```

See [Calculated Fields](documentation/Calculated_Fields.md) for definitions and interpretation caveats.

## Repository structure

```text
.
├── README.md
├── dashboard/
│   └── NYC_Airbnb_Market_Intelligence_2019.twbx
├── assets/
│   └── nyc-airbnb-dashboard.png
├── data/raw/
│   └── AB_NYC_2019.csv
├── documentation/
│   ├── Calculated_Fields.md
│   ├── Data_Dictionary.md
│   ├── Executive_Summary.md
│   ├── Portfolio_Case_Study.md
│   └── Tableau_Build_Guide.md
└── submission/
    └── Tableau_Public_Link.txt
```

## Run locally

1. Install Tableau Desktop or Tableau Public.
2. Download `dashboard/NYC_Airbnb_Market_Intelligence_2019.twbx`.
3. Open the packaged workbook. The embedded Hyper extract makes the workbook portable.

## Data and limitations

The project uses the public **New York City Airbnb Open Data (2019)** dataset: 48,895 listing records, 221 neighbourhoods, and 16 source fields. `last_review` and `reviews_per_month` each contain 10,052 missing values. Eleven listings have a price of zero, and extreme prices affect averages.

The dataset describes listings rather than completed bookings. Therefore:

- `Availability 365 / 365` is an **availability rate**, despite the assignment name “Occupancy Rate.”
- `Price × Minimum Nights` is **minimum-booking revenue potential**, not verified revenue.
- Reviews are an activity proxy, not a direct measure of bookings or tourist demand.

## Author

**Amirreza Akbari** — Data Analyst & Business Intelligence Analyst

## License

Project documentation is released under the [MIT License](LICENSE). The source dataset is distributed as CC0/Public Domain by its original publisher.
