# Data Dictionary

| Field | Type | Description |
|---|---|---|
| `id` | Integer | Unique Airbnb listing identifier. |
| `name` | String | Listing title. |
| `host_id` | Integer | Unique host identifier. |
| `host_name` | String | Host display name. |
| `neighbourhood_group` | String | NYC borough. |
| `neighbourhood` | String | Listing neighbourhood. |
| `latitude` | Decimal | Listing latitude. |
| `longitude` | Decimal | Listing longitude. |
| `room_type` | String | Entire home/apt, private room, or shared room. |
| `price` | Integer | Listed nightly price in USD. |
| `minimum_nights` | Integer | Minimum stay requirement. |
| `number_of_reviews` | Integer | Cumulative listing review count. |
| `last_review` | Date | Most recent review date. |
| `reviews_per_month` | Decimal | Average monthly review activity. |
| `calculated_host_listings_count` | Integer | Number of listings attributed to the host. |
| `availability_365` | Integer | Days available during a 365-day period. |

## Data-quality profile

- Rows: 48,895
- Original fields: 16
- Duplicate listing IDs: none observed
- Missing `name`: 16
- Missing `host_name`: 21
- Missing `last_review`: 10,052
- Missing `reviews_per_month`: 10,052
- Zero-price listings: 11
- Geographic coordinates: complete

The workbook embeds the source in a Tableau Hyper extract inside the packaged workbook.
