# Calculated Fields

## Room Category

```tableau
IF [Room Type] = "Entire home/apt" THEN "Entire Place"
ELSEIF [Room Type] = "Private room" THEN "Private Room"
ELSEIF [Room Type] = "Shared room" THEN "Shared Room"
ELSE "Other"
END
```

Classifies source room types for the Room Type Hierarchy.

## Average Price per Night

```tableau
[Price] / [Minimum Nights]
```

Assignment-defined price normalization used in the borough bar chart. Because `Price` is already described as a nightly listing price in the source data, this should not be treated as a standard hospitality rate without confirming the business definition.

## Price Difference

```tableau
[Price] - { FIXED [Neighbourhood] : AVG([Price]) }
```

Calculates how far each listing's price is above or below the average price of its neighbourhood. Positive values indicate a premium; negative values indicate a discount.

## Total Revenue

```tableau
[Price] * [Minimum Nights]
```

Represents the listed value of the minimum permitted stay. It is more accurately described as **minimum-booking revenue potential** because the dataset contains no completed booking or realized revenue field.

## Occupancy Rate

```tableau
[Availability 365] / 365
```

Required by the project rubric. The calculation measures the share of days a listing is available, not confirmed occupancy. In a production model, name it `Availability Rate`; actual occupancy would require booked-night data.

## Workbook filters

Non-null filters are applied to:

- Price
- Minimum Nights
- Occupancy Rate

The Price vs Reviews worksheet additionally filters Reviews Per Month to non-null values.
