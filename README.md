# Global Airbnb Performance Dashboard

## Project overview

This Power BI project analyzes Airbnb listings and review activity across multiple cities. It combines listing and host attributes with review dates and review scores to present summary indicators and comparisons.

The report has three pages: **Overview**, **Ratings**, and **Reviews**. The supplied dataset contains 10 cities; the dashboard shows selected city comparisons.

## Project files

| File | Description |
|---|---|
| `Airbnb.pbix` | Power BI dashboard and data model |
| `Listings.csv` | Listing, host, location, price, room, amenity, and rating data |
| `Listings_data_dictionary.csv` | Field descriptions for `Listings.csv` |
| `Reviews.csv` | Review IDs, related listing IDs, review dates, and reviewer IDs |
| `Reviews_data_dictionary.csv` | Field descriptions for `Reviews.csv` |

## Data overview

| Dataset | Rows | Columns | Summary |
|---|---:|---:|---|
| Listings | 279,712 | 33 | Listing-level data; every `listing_id` is unique |
| Reviews | 5,373,143 | 4 | Review-level data from November 2008 to March 2021 |

The datasets join through `listing_id`. Every review’s listing ID matches a listing in `Listings.csv`.

There are 182,024 distinct hosts across 10 cities. Reviews are associated with 193,556 listings, about 69.2% of all listings. For listings with reviews, the median number of review records is 8 and the mean is 27.8. The most reviewed listing has 891 review records.

Both data dictionaries include definitions for every column in their corresponding CSV.

## Dashboard pages and visuals

### Overview

- A line chart tracks listing counts by host join year, with a total listing series and separate series for Entire place, Hotel room, Private Room, and Shared room.
- Summary cards display Listings, Cities, Hosts, Reviews, and Property Types.

### Ratings

- A city-by-city table compares Cleanliness, Communication, Accuracy, Location, and Value ratings.
- Column charts compare Average Rating by city.
- A bar chart compares Average Price by room type.
- A line and stacked column combo chart compares Superhost Listings and No Superhost Listings by city, with Cumulative % as the line series.

### Reviews

- A ribbon chart shows the monthly share of reviews by city.
- Column charts compare Average Rating by city.
- Summary cards show the share of hosts in four verification and profile-picture categories: verified with a profile picture, verified without one, not verified with a profile picture, and not verified without one.
- Text callouts highlight observed review and host-profile patterns.

## Data dictionary: Listings

| Field | Description |
|---|---|
| `listing_id` | Listing ID |
| `name` | Listing name |
| `host_id` | Host ID |
| `host_since` | Date the host joined Airbnb |
| `host_location` | Location where the host is based |
| `host_response_time` | Estimate of how long the host takes to respond |
| `host_response_rate` | Percentage of times the host responds |
| `host_acceptance_rate` | Percentage of times the host accepts a booking request |
| `host_is_superhost` | Binary field indicating whether the host is a Superhost |
| `host_total_listings_count` | Total listings the host has on Airbnb |
| `host_has_profile_pic` | Binary field indicating whether the host has a profile picture |
| `host_identity_verified` | Binary field indicating whether the host’s identity is verified |
| `neighbourhood` | Neighborhood the listing is in |
| `district` | District the listing is in |
| `city` | City the listing is in |
| `latitude` | Listing latitude |
| `longitude` | Listing longitude |
| `property_type` | Type of property |
| `room_type` | Type of room |
| `accommodates` | Number of guests the listing accommodates |
| `bedrooms` | Number of bedrooms |
| `amenities` | Amenities included in the listing |
| `price` | Listing price in the currency used in that country |
| `minimum_nights` | Minimum nights per booking |
| `maximum_nights` | Maximum nights per booking |
| `review_scores_rating` | Overall listing rating, out of 100 |
| `review_scores_accuracy` | Accuracy score, out of 10 |
| `review_scores_cleanliness` | Cleanliness score, out of 10 |
| `review_scores_checkin` | Check-in experience score, out of 10 |
| `review_scores_communication` | Host communication score, out of 10 |
| `review_scores_location` | Location score within the city, out of 10 |
| `review_scores_value` | Value score relative to the price, out of 10 |
| `instant_bookable` | Binary field indicating whether the listing can be booked instantly |

## Data dictionary: Reviews

| Field | Description |
|---|---|
| `listing_id` | Listing ID associated with the review |
| `review_id` | Review ID |
| `date` | Review date |
| `reviewer_id` | Reviewer ID |

## Key findings

- **Cities:** Paris has the most listings (64,690), followed by New York (37,012) and Sydney (33,630).
- **Room types:** 182,005 listings are Entire place, 86,988 are Private room, 5,857 are Hotel room, and 4,862 are Shared room.
- **Property types:** Entire apartment is the most common property type, with 138,989 listings.
- **Review coverage:** About 69.2% of listings have at least one associated review. Review volume is highest in 2019.
- **Ratings:** The median overall listing rating is 96 out of 100 among listings with a rating. The median individual review score is generally 10 out of 10.
- **Price distribution:** The median listing price is 150 and the mean is about 608.8. The observed range is 0 to 625,216.
- **Host data:** The dataset includes host response, Superhost, identity verification, and profile-picture fields, which support the dashboard’s host analysis.

## Data quality and interpretation notes

- About 91,000 listings have no overall review score. Individual review score fields also have about 91,000 missing values.
- The `district` field is blank for 242,700 listings.
- Host response time and response rate are blank for 128,782 listings.
- The Reviews dataset contains 160 repeated `review_id` occurrences.
- Prices are recorded in each country’s local currency. A single average across cities is therefore not a like-for-like price comparison.
- The review history ends in March 2021, so the data does not describe more recent Airbnb activity.
- The model’s “Reviews per Reviewer” metric is based on review IDs rather than reviewer IDs, so it should not be interpreted as a count of reviews per person without checking the underlying calculation.

## Conclusion

The datasets provide broad coverage of Airbnb listings and review activity across 10 cities, and all review records link to a listing. The dashboard summarizes listing composition, ratings, host attributes, and review patterns across its Overview, Ratings, and Reviews pages.

The findings should be read with the dataset’s limits in mind: substantial missingness in some listing fields, repeated review IDs, prices in different local currencies, and a review period ending in 2021. These factors affect how directly some city comparisons can be interpreted.
