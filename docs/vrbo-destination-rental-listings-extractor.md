# Vrbo, Evolve, RedWeek & Airbnb Vacation Rental Listings: free n8n workflow

A free n8n workflow that runs the [Vrbo, Evolve, RedWeek & Airbnb Vacation Rental Listings](https://apify.com/nimbryxo-studio/vrbo-destination-rental-listings-extractor) Apify Actor and returns `source`, `name`, `price`, `totalPrice`, `originalPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Vrbo, evolve, RedWeek
- Platform: Airbnb
- Workflow file: [workflows/vrbo-destination-rental-listings-extractor.json](../workflows/vrbo-destination-rental-listings-extractor.json) (import link: `https://scraperfinder.com/n8n/vrbo-destination-rental-listings-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/vrbo-destination-rental-listings-extractor/
- Actor: https://apify.com/nimbryxo-studio/vrbo-destination-rental-listings-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/vrbo-destination-rental-listings-extractor/

## Watch the Short

- [Public rental listings, ready to compare](https://www.youtube.com/shorts/AI7QWQE1hKU)

## What it does

Search vacation rentals on Vrbo, Evolve and Airbnb by destination, dates, guests and price, plus RedWeek timeshare resort rentals and resales, with nightly prices, fees, ratings, reviews, bedrooms, amenities, photos and availability.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect: a destination search, a list of property URLs, or a list of property IDs. |
| `destination` | string | no | Orlando, FL | City, region, area or landmark to search (mode=search), e.g. 'Orlando, FL', 'Paris, France', 'Miami Beach'. |
| `storefront` | string | no | vrbo.com | Vrbo-family site to search. Partner storefronts return their local inventory, language and currency; records carry a source field. |
| `checkIn` | string | no |  | Check-in date in YYYY-MM-DD format. Blank, malformed or past dates roll forward to today + 30 days. |
| `checkOut` | string | no |  | Check-out date in YYYY-MM-DD format. Blank or before check-in means check-in + 2 days. |
| `adults` | integer | no | 2 | Number of adult guests (1-16). Affects availability and pricing. |
| `children` | integer | no | 0 | Number of child guests (0-20). Vrbo requires ages; the actor sends each child as age 10 when only a count is supplied. |
| `sortBy` | string | no | RECOMMENDED | Order of the destination search results (mode=search). |
| `minBedrooms` | integer | no | 0 | Only return properties with at least this many bedrooms (0 = no minimum). |
| `minBathrooms` | integer | no | 0 | Only return properties with at least this many bathrooms (0 = no minimum). |
| `minBeds` | integer | no | 0 | Only return properties with at least this many beds (0 = no minimum). |
| `propertyType` | string | no |  | Only return one property type (mode=search). |

19 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "byPropertyIds",
  "calendarDays": 30,
  "maxItems": 3,
  "propertyIds": [
    "4889910"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 10, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's README (Output section), build 3.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `propertyId` | Property Id |
| `expediaPropertyId` | Expedia Property Id |
| `lodgingType` | Lodging Type |
| `name` | Name |
| `url` | Url |
| `title` | Title |
| `headline` | Headline |
| `price` | Price |
| `totalPrice` | Total Price |
| `originalPrice` | Original Price |
| `currency` | Currency |
| `nights` | Nights |
| `totalIncludesTaxes` | Total Includes Taxes |
| `discountPercent` | Discount Percent |
| `distance` | Distance |
| `rating` | Rating |
| `ratingValue` | Rating Value |
| `ratingCount` | Rating Count |
| `reviewCount` | Review Count |
| `averageRating` | Average Rating |
| `bedrooms` | Bedrooms |
| `beds` | Beds |
| `totalBeds` | Total Beds |
| `bathrooms` | Bathrooms |
| `sleeps` | Sleeps |
| `maxOccupancy` | Max Occupancy |
| `propertyType` | Property Type |
| `location` | Location |
| `address` | Address |
| `city` | City |
| `state` | State |
| `country` | Country |
| `metroArea` | Metro Area |
| `locality` | Locality |
| `region` | Region |
| `streetAddress` | Street Address |
| `postalCode` | Postal Code |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `images` | Images |
| `imageUrl` | Image Url |
| `imageGallery` | Image Gallery |
| `photoUrl` | Photo Url |
| `mapUrl` | Map Url |
| `amenities` | Amenities |
| `amenitiesDetailed` | Amenities Detailed |
| `propertyFeatures` | Property Features |
| `amenityCount` | Amenity Count |
| `listingFlags` | Listing Flags |
| `badges` | Badges |
| `highlights` | Highlights |
| `description` | Description |
| `houseRules` | House Rules |
| `importantInfo` | Important Info |
| `specialFeatures` | Special Features |
| `checkInTime` | Check In Time |
| `checkOutTime` | Check Out Time |
| `hostName` | Host Name |
| `hostDescription` | Host Description |
| `hostImageUrl` | Host Image Url |
| `hostIsSuperhost` | Host Is Superhost |
| `isInstantBook` | Is Instant Book |
| `urgencyMessage` | Urgency Message |
| `cancellationPolicy` | Cancellation Policy |
| `nearbyPlaces` | Nearby Places |
| `areaDescription` | Area Description |
| `reviews` | Reviews |
| `availabilityCalendar` | Availability Calendar |
| `destination` | Destination |
| `checkIn` | Check In |
| `checkOut` | Check Out |
| `petsAllowed` | Pets Allowed |
| `nightlyPrice` | Nightly Price |
| `totalPriceAmount` | Total Price Amount |
| `priceQualifier` | Price Qualifier |
| `isGuestFavorite` | Is Guest Favorite |
| `spaceType` | Space Type |
| `isNewListing` | Is New Listing |
| `isLuxe` | Is Luxe |
| `listingId` | Listing Id |
| `averagePerNight` | Average Per Night |
| `pricePerDaySample` | Price Per Day Sample |
| `fees` | Fees |
| `status` | Status |
| `stage` | Stage |
| `policies` | Policies |
| `minimumBookingAge` | Minimum Booking Age |
| `rentalAgreementUrl` | Rental Agreement Url |
| `createdDate` | Created Date |
| `lastModifiedDate` | Last Modified Date |
| `totalApprovedImages` | Total Approved Images |
| `imageCount` | Image Count |
| `units` | Units |
| `resortId` | Resort Id |
| `resortUrl` | Resort Url |
| `resortName` | Resort Name |
| `brand` | Brand |
| `rentalCount` | Rental Count |
| `rentalPriceMinUsd` | Rental Price Min Usd |
| `rentalPriceMaxUsd` | Rental Price Max Usd |
| `resaleCount` | Resale Count |
| `resalePriceMinUsd` | Resale Price Min Usd |
| `resalePriceMaxUsd` | Resale Price Max Usd |
| `priceMinUsd` | Price Min Usd |
| `priceMaxUsd` | Price Max Usd |
| `priceRangeDisplay` | Price Range Display |
| `postingId` | Posting Id |
| `postingUrl` | Posting Url |
| `view` | View |
| `unitDescription` | Unit Description |
| `pricePerNightUsd` | Price Per Night Usd |
| `priceTotalUsd` | Price Total Usd |
| `priceUsd` | Price Usd |
| `weekType` | Week Type |
| `weekNumber` | Week Number |
| `useType` | Use Type |
| `ownershipType` | Ownership Type |
| `verified` | Verified |
| `isNew` | Is New |
| `postingDate` | Posting Date |
| `datesText` | Dates Text |
| `collection` | Collection |

The full dataset has 4 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/vrbo-destination-rental-listings-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
