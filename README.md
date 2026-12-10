# Scraping n8n Workflows

A collection of free, runnable n8n workflows that pull public web data from Google Maps, Amazon, Shopify, Zillow, Airbnb, Indeed, TikTok, Reddit and 60 more sources through Apify Actors, then clean, dedupe and send the rows to Google Sheets or the next node.

**89 workflows** · 79 with a YouTube Short · last updated 2026-12-10 · MIT licence

Reviewed by n8n and listed in the official template gallery: [Amazon Multi-Domain Product Price & Detail Scraper](https://n8n.io/workflows/22594), [Google Maps Business Lead & Email Finder](https://n8n.io/workflows/22413).

## Quick start

1. Pick a workflow below and copy its import link, for example `https://scraperfinder.com/n8n/google-maps-business-lead-and-email-finder.json` (every workflow with its link: https://scraperfinder.com/n8n/).
2. In n8n, open a new workflow, then **⋯ → Import from URL** (or **Import from file** with the downloaded JSON).
3. Create a **Query Auth** credential: name `token`, value your Apify API token ([where to find it](https://console.apify.com/settings/integrations)). Select it in the **Run Apify Actor** node.
4. Edit **Configure input** (city, keyword, URLs, limit) and click **Execute workflow**. The rows appear in **Rows ready**.
5. Optional: enable **Google Sheets (optional)**, pick your sheet, and keep the daily trigger on for a scheduled refresh.

**What the first run costs:** the workflow is free; the Actor bills your Apify account. Running the example as it ships (`max_results` = 20) costs about $0.42 on Apify's free plan ($0.40 to start a run with 4 GB of memory + $0.00099 per row), plus the run's platform usage. Each Actor's Pricing tab has its current price.

## Complete use cases

Each one keeps its state in Google Sheets, runs the Actor on a schedule, and only messages you when something changed. Set it up from the notes on its canvas.

| Use case | What it does | Actor | File |
|---|---|---|---|
| Monitor Amazon Buy Box, price and stock for your ASINs with Apify, Google Sheets and Slack | Checks your own Amazon listings every morning and tells Slack when the Buy Box, your price floor, stock or rating changes. | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | [JSON](use-cases/amazon-multi-domain-product-price-and-detail-scraper.json) |
| Screen new Indeed jobs from your saved searches against salary and employer-rating bars with Apify, Google Sheets and Gmail | Screens your saved Indeed searches against per-search salary, rating and title bars, keeps a verdict per job, and emails standouts and a ranked shortlist. | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | [JSON](use-cases/indeed-global-job-scraper-with-company-salary-reports.json) |
| Watch competitor Shopify prices, markdowns and stock per variant with Apify, Google Sheets and Slack | Watches competitors' Shopify catalogs per variant: urgent Slack alerts for price drops and store-wide sales, a digest and a change log for everything else. | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | [JSON](use-cases/shopify-store-catalog-and-pricing-extractor.json) |
| Find Zillow rental deals across your markets with cash-on-cash underwriting, Apify, Google Sheets and Gmail | Underwrites new Zillow listings in your markets with your financing (cash-on-cash, cap rate, cash flow) and emails the ranked deals and price cuts that clear your bar. | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | [JSON](use-cases/zillow-for-sale-rent-and-sold-listing-extractor.json) |

## Find a workflow by job

### Lead generation

| Job | Workflow | Returns |
|---|---|---|
| Google Maps leads with emails | [Google Maps Business Lead & Email Finder](docs/google-maps-business-lead-and-email-finder.md) | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` |
| Google Maps search beyond 120 results | [Google Maps Grid-Based Market Saturation Scanner](docs/google-maps-grid-based-market-saturation-scanner.md) | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` |
| New Jersey business entity search | [New Jersey Business Registry Lookup & Name Checker](docs/new-jersey-business-registry-lookup-and-name-checker.md) | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` |
| Find emails and phone numbers from a list of websites | [Website Contact Page Email & Phone Crawler](docs/website-contact-page-email-and-phone-crawler.md) | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` |

### E-commerce and price tracking

| Job | Workflow | Returns |
|---|---|---|
| AliExpress product search export | [AliExpress Multi-Region Search, Store & Review Scraper](docs/aliexpress-multi-region-search-store-and-review-scraper.md) | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` |
| Amazon brand store page scraper | [Amazon Brand Store Page & Merchandising Crawler](docs/amazon-brand-store-page-and-merchandising-crawler.md) | `brand`, `pageName`, `asin`, `title`, `url` |
| Amazon deals grid | [Amazon Deals Grid Tracker by Category & Discount](docs/amazon-deals-grid-tracker-by-category-and-discount.md) | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` |
| Amazon price tracking | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | `title`, `asin`, `price`, `stars`, `reviewsCount` |
| Amazon wishlist scraper | [Amazon Wishlist & Registry Scraper](docs/amazon-wishlist-and-registry-scraper.md) | `title`, `accessClassification`, `asin`, `price`, `rating` |
| Facebook Marketplace scraper | [Facebook Marketplace Listing & Price Extractor](docs/facebook-marketplace-listing-and-price-extractor.md) | `title`, `price`, `city`, `state`, `locationText` |
| Fiverr gig scraper | [Fiverr Gig & Seller Sitemap Directory Scraper](docs/fiverr-gig-and-seller-sitemap-directory-scraper.md) | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` |
| Google Shopping price comparison | [Google Shopping Price Comparison & Deal Finder](docs/google-shopping-price-comparison-and-deal-finder.md) | `title`, `price`, `merchant`, `rating`, `reviewCount` |
| Lowe's price, stock scraper | [Lowe's Price, Stock & Specification Scraper](docs/lowe-s-price-stock-and-specification-scraper.md) | `title`, `brand`, `price`, `originalPrice`, `rating` |
| Pinterest trending topics scraper | [Pinterest Trending Topics & Shopping Category Scraper](docs/pinterest-trending-topics-and-shopping-category-scraper.md) | `term`, `title`, `name`, `region`, `rank` |
| Scrape a Shopify store's products and prices | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | `title`, `price`, `compareAtPrice`, `available`, `vendor` |
| World Market product scraper | [World Market Product Scraper](docs/world-market-product-scraper.md) | `title`, `price`, `originalPrice`, `saleBadge`, `rating` |

### Real estate

| Job | Workflow | Returns |
|---|---|---|
| Apartments.com rental listing scraper | [Apartments.com Rental Listing & Floor Plan Scraper](docs/apartments-com-rental-listing-and-floor-plan-scraper.md) | `name`, `address`, `priceMin`, `priceMax`, `priceCurrency` |
| Crexi commercial property listings scraper | [Crexi Commercial Property Listings & Pricing Extractor](docs/crexi-commercial-property-listings-and-pricing-extractor.md) | `name`, `transaction_type`, `property_type`, `price`, `net_operating_income` |
| Walk Score for a list of addresses | [US Walkability, Transit & Bike Score Extractor](docs/us-walkability-transit-and-bike-score-extractor.md) | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` |
| Zillow for-sale, rental and sold listings | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | `address`, `price`, `soldPrice`, `beds`, `baths` |
| Zillow research county home value trend scraper | [Zillow Research County Home Value Trend Scraper](docs/zillow-research-county-home-value-trend-scraper.md) | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` |

### Travel and short-term rentals

| Job | Workflow | Returns |
|---|---|---|
| Airbnb price scraper | [Airbnb Listing Price & Location Finder](docs/airbnb-listing-price-and-location-finder.md) | `name`, `nightlyPrice`, `totalPrice`, `rating`, `reviewCount` |
| Booking.com hotel prices for your dates | [Booking.com Hotel Price & Amenity Search Scraper](docs/booking-com-hotel-price-and-amenity-search-scraper.md) | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` |

### Jobs and salaries

| Job | Workflow | Returns |
|---|---|---|
| Indeed job scraper with salaries | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | `positionName`, `displayTitle`, `company`, `rating`, `salary` |

### Social media and trends

| Job | Workflow | Returns |
|---|---|---|
| Dailymotion video discovery | [Dailymotion Video Discovery by Topic & Channel](docs/dailymotion-video-discovery-by-topic-and-channel.md) | `title`, `ownerUsername`, `views`, `likes`, `duration` |
| DeviantArt artwork search, gallery | [DeviantArt Artwork Search, Gallery & Trending Feed](docs/deviantart-artwork-search-gallery-and-trending-feed.md) | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` |
| Export Google Trends data | [Google Trends Interest & Related Query Scraper](docs/google-trends-interest-and-related-query-scraper.md) | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` |
| NetEase Cloud Music song, chart scraper | [NetEase Cloud Music Song, Chart & Playlist Scraper](docs/netease-cloud-music-song-chart-and-playlist-scraper.md) | `name`, `artist`, `album`, `rankPosition`, `playlistName` |
| Pexels stock media scraper | [Pexels Stock Media Scraper](docs/pexels-stock-media-scraper.md) | `title`, `photographerName`, `width`, `height`, `orientation` |
| Reddit posts and comments scraper | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](docs/reddit-multi-mode-scraper-for-posts-comments-and-profiles.md) | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` |
| Snapchat topic spotlight feed scraper | [Snapchat Topic Spotlight Feed & Content Tag Extractor](docs/snapchat-topic-spotlight-feed-and-content-tag-extractor.md) | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` |
| StockTwits ticker sentiment | [StockTwits Ticker Sentiment & Trending Symbol Feed](docs/stocktwits-ticker-sentiment-and-trending-symbol-feed.md) | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` |
| Threads public post, reply scraper | [Threads Public Post, Reply & Profile Data Extractor](docs/threads-public-post-reply-and-profile-data-extractor.md) | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` |
| TikTok explore feed trending post scraper | [TikTok Explore Feed Trending Post Scraper](docs/tiktok-explore-feed-trending-post-scraper.md) | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` |
| TikTok trending hashtags | [TikTok Hashtag Momentum & Top Creator Tracker](docs/tiktok-hashtag-momentum-and-top-creator-tracker.md) | `rankIndex`, `hashtagName`, `publishCnt`, `vv` |
| TikTok keyword search scraper | [TikTok Keyword Search & Discovery Scraper](docs/tiktok-keyword-search-and-discovery-scraper.md) | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok post scraper | [TikTok Post & Slideshow Detail Scraper](docs/tiktok-post-and-slideshow-detail-scraper.md) | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok verified mention | [TikTok Verified Mention Tracker](docs/tiktok-verified-mention-tracker.md) | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` |
| X broadcast viewer history scraper | [X Broadcast Viewer History & Replay Link Scraper](docs/x-broadcast-viewer-history-and-replay-link-scraper.md) | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` |
| X post, reply | [X Post, Reply & Profile Lookup by Link or ID](docs/x-post-reply-and-profile-lookup-by-link-or-id.md) | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` |
| YouTube caption scraper | [YouTube Caption & Whisper AI Transcript Extractor](docs/youtube-caption-and-whisper-ai-transcript-extractor.md) | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |
| YouTube channel video catalog scraper | [YouTube Channel Video Catalog & Profile Scraper](docs/youtube-channel-video-catalog-and-profile-scraper.md) | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` |
| YouTube community tab post scraper | [YouTube Community Tab Post & Poll Scraper](docs/youtube-community-tab-post-and-poll-scraper.md) | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` |
| YouTube search results scraper | [YouTube Search Results & Entity Type Scraper](docs/youtube-search-results-and-entity-type-scraper.md) | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` |
| YouTube trending feed scraper | [YouTube Trending Feed Extractor by Category & Market](docs/youtube-trending-feed-extractor-by-category-and-market.md) | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` |
| YouTube video comment scraper | [YouTube Video Comment & Reply Thread Scraper](docs/youtube-video-comment-and-reply-thread-scraper.md) | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` |
| YouTube video metadata scraper | [YouTube Video Metadata & Chapter Extractor](docs/youtube-video-metadata-and-chapter-extractor.md) | `url`, `title`, `viewCount`, `likeCount`, `commentCount` |

### Reviews

| Job | Workflow | Returns |
|---|---|---|
| Amazon review scraper | [Amazon Customer Review & Rating Summary Scraper](docs/amazon-customer-review-and-rating-summary-scraper.md) | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |
| Amazon reviews across marketplaces | [Amazon Review Aggregates & Extended History Scraper](docs/amazon-review-aggregates-and-extended-history-scraper.md) | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |
| Google workspace marketplace app review scraper | [Google Workspace Marketplace App Review Extractor by App ID](docs/google-workspace-marketplace-app-review-extractor-by-app-id.md) | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` |
| Steam game reviews scraper | [Steam Game Reviews & Playtime Extractor](docs/steam-game-reviews-and-playtime-extractor.md) | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` |

### Other public data

| Job | Workflow | Returns |
|---|---|---|
| Airline mileage chart redemption rate scraper | [Airline Mileage Chart Redemption Rate Scraper](docs/airline-mileage-chart-redemption-rate-scraper.md) | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` |
| Any news site article scraper | [Any News Site Article Extractor](docs/any-news-site-article-extractor.md) | `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate`, `articleModifiedDate` |
| Arbeitnow global job board scraper | [Arbeitnow Global Job Board Extractor](docs/arbeitnow-global-job-board-extractor.md) | `title`, `company`, `location`, `remote`, `jobTypes` |
| AutoScout24 car search across 9 european markets | [AutoScout24 Car Search Across 9 European Markets](docs/autoscout24-car-search-across-9-european-markets.md) | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` |
| Bulk email deliverability | [Bulk Email Deliverability & SMTP Verification](docs/bulk-email-deliverability-and-smtp-verification.md) | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` |
| Company intent scorer | [Company Intent Scorer: Hiring, Funding & News Signals](docs/company-intent-scorer-hiring-funding-and-news-signals.md) | `companyName`, `domain`, `grade`, `score`, `priorityFlag` |
| Coursera course scraper | [Coursera Course & Specialization Catalog Scraper](docs/coursera-course-and-specialization-catalog-scraper.md) | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` |
| CruiseMapper sailing search | [CruiseMapper Sailing Search by Destination & Date](docs/cruisemapper-sailing-search-by-destination-and-date.md) | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` |
| Crunchbase news scraper | [Crunchbase News & Funding Coverage Scraper](docs/crunchbase-news-and-funding-coverage-scraper.md) | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` |
| Decrypt crypto news | [Decrypt Crypto News Finder by Category & Keyword](docs/decrypt-crypto-news-finder-by-category-and-keyword.md) | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` |
| DexScreener token pair scraper | [DexScreener Token Pair & Boosted Token Scraper](docs/dexscreener-token-pair-and-boosted-token-scraper.md) | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` |
| Domain-Scoped site scraper | [Domain-Scoped Site Crawler for Markdown Datasets](docs/domain-scoped-site-crawler-for-markdown-datasets.md) | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |
| ESPN scores, standings, teams | [ESPN Scores, Standings, Teams & News by League](docs/espn-scores-standings-teams-and-news-by-league.md) | `mode`, `sport`, `league`, `homeScore`, `awayScore` |
| EURES Cross-Border job search | [EURES Cross-Border Job Search & Vacancy Lookup](docs/eures-cross-border-job-search-and-vacancy-lookup.md) | `title`, `employerName`, `countries`, `positionScheduleCodes`, `positionOfferingCode` |
| Expedia hotel rate | [Expedia Hotel Rate & Guest Rating Finder](docs/expedia-hotel-rate-and-guest-rating-finder.md) | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` |
| GitLab careers job listings scraper | [GitLab Careers Job Listings & Company Profile Extractor](docs/gitlab-careers-job-listings-and-company-profile-extractor.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Global B2B supplier | [Global B2B Supplier Finder by Product & Country](docs/global-b2b-supplier-finder-by-product-and-country.md) | `companyName`, `country`, `city`, `email`, `phone` |
| Goodreads book, author scraper | [Goodreads Book, Author & Listopia List Scraper](docs/goodreads-book-author-and-listopia-list-scraper.md) | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` |
| Google Flights fare scraper | [Google Flights Fare & Itinerary Filter Scraper](docs/google-flights-fare-and-itinerary-filter-scraper.md) | `price`, `airline`, `departureAirport`, `departureTime`, `arrivalAirport` |
| Google fonts library metadata scraper | [Google Fonts Library Metadata Extractor](docs/google-fonts-library-metadata-extractor.md) | `family`, `category`, `isVariable`, `weights`, `subsets` |
| Google image Search results scraper | [Google Image Search Results & Metadata Scraper](docs/google-image-search-results-and-metadata-scraper.md) | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |
| Google Maps address | [Google Maps Address & Coordinate Geocoding Lookup](docs/google-maps-address-and-coordinate-geocoding-lookup.md) | `mode`, `inputAddress`, `inputLocation`, `resolved`, `name` |
| Google Maps restaurant menu scraper | [Google Maps Restaurant Menu & Popular Dish Extractor](docs/google-maps-restaurant-menu-and-popular-dish-extractor.md) | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` |
| Google News keyword scraper | [Google News Keyword & Full-Text Article Scraper](docs/google-news-keyword-and-full-text-article-scraper.md) | `title`, `source`, `domain`, `publishedAt`, `url` |
| Google Scholar paper scraper | [Google Scholar Paper & Citation Search Scraper](docs/google-scholar-paper-and-citation-search-scraper.md) | `title`, `name`, `authors`, `year`, `publication` |
| Greenhouse ATS job board | [Greenhouse ATS Job Board Lookup by Company](docs/greenhouse-ats-job-board-lookup-by-company.md) | `title`, `companySlug`, `companyName`, `location`, `departments` |
| GulfTalent job listings across 16 middle east markets | [GulfTalent Job Listings Across 16 Middle East Markets](docs/gulftalent-job-listings-across-16-middle-east-markets.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Himalayas remote job | [Himalayas Remote Job Finder with Salary & Tech Stack](docs/himalayas-remote-job-finder-with-salary-and-tech-stack.md) | `title`, `company`, `salaryMin`, `salaryMax`, `salaryPeriod` |
| Lever job board postings | [Lever Job Board Postings by Company Slug](docs/lever-job-board-postings-by-company-slug.md) | `title`, `companySlug`, `location`, `salaryText`, `createdAt` |
| MLB teams, player search | [MLB Teams, Player Search & Season Schedule Lookup](docs/mlb-teams-player-search-and-season-schedule-lookup.md) | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` |
| Multi-League season results | [Multi-League Season Results & Team Lookup](docs/multi-league-season-results-and-team-lookup.md) | `homeTeam`, `awayTeam`, `homeScore`, `awayScore`, `matchDate` |
| OP.GG league of legends tier list | [OP.GG League of Legends Tier List & Win Rate Tracker](docs/op-gg-league-of-legends-tier-list-and-win-rate-tracker.md) | `championName`, `tier`, `tierNumber`, `tierRank`, `rankChange` |
| SofaScore live scores, standings | [SofaScore Live Scores, Standings & Team Search Data](docs/sofascore-live-scores-standings-and-team-search-data.md) | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| startup.jobs category scraper | [startup.jobs Category & Keyword Job Scraper](docs/startup-jobs-category-and-keyword-job-scraper.md) | `title`, `company`, `location`, `salary`, `postedAt` |
| Unsplash photo search | [Unsplash Photo Search by Topic, Collection & Creator](docs/unsplash-photo-search-by-topic-collection-and-creator.md) | `title`, `photographerName`, `orientation`, `width`, `likes` |
| Washington Trails Association hike | [Washington Trails Association Hike & Trip Report Finder](docs/washington-trails-association-hike-and-trip-report-finder.md) | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` |
| We Work Remotely job listings scraper | [We Work Remotely Job Listings & Salary Extractor](docs/we-work-remotely-job-listings-and-salary-extractor.md) | `title`, `company`, `category`, `salary`, `postedAt` |
| Workday careers site job listings scraper | [Workday Careers Site Job Listings Extractor](docs/workday-careers-site-job-listings-extractor.md) | `title`, `tenant`, `location`, `postedOn` |

## All workflows

Output fields are the Actor's own column names, read from its dataset schema at publish time.

| # | Workflow | Platform | Output fields | File | Short |
|---|---|---|---|---|---|
| 1 | [Airbnb Listing Price & Location Finder](docs/airbnb-listing-price-and-location-finder.md) | Airbnb | `name`, `nightlyPrice`, `totalPrice`, `rating`, `reviewCount` | [JSON](workflows/airbnb-listing-price-and-location-finder.json) | [Watch](https://www.youtube.com/shorts/aVEDRMB3vsU) |
| 2 | [Airline Mileage Chart Redemption Rate Scraper](docs/airline-mileage-chart-redemption-rate-scraper.md) | Airline | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` | [JSON](workflows/airline-mileage-chart-redemption-rate-scraper.json) | [Watch](https://www.youtube.com/shorts/1cUBzvvUkNk) |
| 3 | [AliExpress Multi-Region Search, Store & Review Scraper](docs/aliexpress-multi-region-search-store-and-review-scraper.md) | AliExpress | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` | [JSON](workflows/aliexpress-multi-region-search-store-and-review-scraper.json) | [Watch](https://www.youtube.com/shorts/lY2MQAk6oJA) |
| 4 | [Amazon Brand Store Page & Merchandising Crawler](docs/amazon-brand-store-page-and-merchandising-crawler.md) | Amazon | `brand`, `pageName`, `asin`, `title`, `url` | [JSON](workflows/amazon-brand-store-page-and-merchandising-crawler.json) | [Watch](https://www.youtube.com/shorts/aWrQO_A4nck) |
| 5 | [Amazon Customer Review & Rating Summary Scraper](docs/amazon-customer-review-and-rating-summary-scraper.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [JSON](workflows/amazon-customer-review-and-rating-summary-scraper.json) | [Watch](https://www.youtube.com/shorts/WhVOks5q4MU) |
| 6 | [Amazon Deals Grid Tracker by Category & Discount](docs/amazon-deals-grid-tracker-by-category-and-discount.md) | Amazon | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` | [JSON](workflows/amazon-deals-grid-tracker-by-category-and-discount.json) | [Watch](https://www.youtube.com/shorts/rbaQJ__OtNg) |
| 7 | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | Amazon | `title`, `asin`, `price`, `stars`, `reviewsCount` | [JSON](workflows/amazon-multi-domain-product-price-and-detail-scraper.json) | [Watch](https://www.youtube.com/shorts/SqsDoB0jyD8) |
| 8 | [Amazon Review Aggregates & Extended History Scraper](docs/amazon-review-aggregates-and-extended-history-scraper.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [JSON](workflows/amazon-review-aggregates-and-extended-history-scraper.json) |  |
| 9 | [Amazon Wishlist & Registry Scraper](docs/amazon-wishlist-and-registry-scraper.md) | Amazon | `title`, `accessClassification`, `asin`, `price`, `rating` | [JSON](workflows/amazon-wishlist-and-registry-scraper.json) | [Watch](https://www.youtube.com/shorts/iUm8vtUsx-4) |
| 10 | [Any News Site Article Extractor](docs/any-news-site-article-extractor.md) | Any | `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate`, `articleModifiedDate` | [JSON](workflows/any-news-site-article-extractor.json) | [Watch](https://www.youtube.com/shorts/FZq-57jyLMk) |
| 11 | [Apartments.com Rental Listing & Floor Plan Scraper](docs/apartments-com-rental-listing-and-floor-plan-scraper.md) | Apartments.com | `name`, `address`, `priceMin`, `priceMax`, `priceCurrency` | [JSON](workflows/apartments-com-rental-listing-and-floor-plan-scraper.json) | [Watch](https://www.youtube.com/shorts/YvLah5jotOg) |
| 12 | [Arbeitnow Global Job Board Extractor](docs/arbeitnow-global-job-board-extractor.md) | Arbeitnow | `title`, `company`, `location`, `remote`, `jobTypes` | [JSON](workflows/arbeitnow-global-job-board-extractor.json) | [Watch](https://www.youtube.com/shorts/PzTPHQU9U8g) |
| 13 | [AutoScout24 Car Search Across 9 European Markets](docs/autoscout24-car-search-across-9-european-markets.md) | AutoScout24 | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` | [JSON](workflows/autoscout24-car-search-across-9-european-markets.json) | [Watch](https://www.youtube.com/shorts/1r36QCIaT5w) |
| 14 | [Booking.com Hotel Price & Amenity Search Scraper](docs/booking-com-hotel-price-and-amenity-search-scraper.md) | Booking.com | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` | [JSON](workflows/booking-com-hotel-price-and-amenity-search-scraper.json) | [Watch](https://www.youtube.com/shorts/jQWhZPI54SI) |
| 15 | [Bulk Email Deliverability & SMTP Verification](docs/bulk-email-deliverability-and-smtp-verification.md) | Bulk | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` | [JSON](workflows/bulk-email-deliverability-and-smtp-verification.json) | [Watch](https://www.youtube.com/shorts/1JEKtYkrUQY) |
| 16 | [Company Intent Scorer: Hiring, Funding & News Signals](docs/company-intent-scorer-hiring-funding-and-news-signals.md) | Company | `companyName`, `domain`, `grade`, `score`, `priorityFlag` | [JSON](workflows/company-intent-scorer-hiring-funding-and-news-signals.json) | [Watch](https://www.youtube.com/shorts/ToA7X4D2VeM) |
| 17 | [Coursera Course & Specialization Catalog Scraper](docs/coursera-course-and-specialization-catalog-scraper.md) | Coursera | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` | [JSON](workflows/coursera-course-and-specialization-catalog-scraper.json) | [Watch](https://www.youtube.com/shorts/cgWw3sAeIOI) |
| 18 | [Crexi Commercial Property Listings & Pricing Extractor](docs/crexi-commercial-property-listings-and-pricing-extractor.md) | Crexi | `name`, `transaction_type`, `property_type`, `price`, `net_operating_income` | [JSON](workflows/crexi-commercial-property-listings-and-pricing-extractor.json) | [Watch](https://www.youtube.com/shorts/Zjhi7zCDPpU) |
| 19 | [CruiseMapper Sailing Search by Destination & Date](docs/cruisemapper-sailing-search-by-destination-and-date.md) | CruiseMapper | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` | [JSON](workflows/cruisemapper-sailing-search-by-destination-and-date.json) | [Watch](https://www.youtube.com/shorts/0AYPItXppgI) |
| 20 | [Crunchbase News & Funding Coverage Scraper](docs/crunchbase-news-and-funding-coverage-scraper.md) | Crunchbase | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` | [JSON](workflows/crunchbase-news-and-funding-coverage-scraper.json) | [Watch](https://www.youtube.com/shorts/lNlGkZZO5Rs) |
| 21 | [Dailymotion Video Discovery by Topic & Channel](docs/dailymotion-video-discovery-by-topic-and-channel.md) | Dailymotion | `title`, `ownerUsername`, `views`, `likes`, `duration` | [JSON](workflows/dailymotion-video-discovery-by-topic-and-channel.json) |  |
| 22 | [Decrypt Crypto News Finder by Category & Keyword](docs/decrypt-crypto-news-finder-by-category-and-keyword.md) | Decrypt | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` | [JSON](workflows/decrypt-crypto-news-finder-by-category-and-keyword.json) | [Watch](https://www.youtube.com/shorts/9wMkmbVIg3U) |
| 23 | [DeviantArt Artwork Search, Gallery & Trending Feed](docs/deviantart-artwork-search-gallery-and-trending-feed.md) | DeviantArt | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` | [JSON](workflows/deviantart-artwork-search-gallery-and-trending-feed.json) | [Watch](https://www.youtube.com/shorts/PWCUtkVE180) |
| 24 | [DexScreener Token Pair & Boosted Token Scraper](docs/dexscreener-token-pair-and-boosted-token-scraper.md) | DexScreener | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` | [JSON](workflows/dexscreener-token-pair-and-boosted-token-scraper.json) | [Watch](https://www.youtube.com/shorts/ZnW67ncXJLQ) |
| 25 | [Domain-Scoped Site Crawler for Markdown Datasets](docs/domain-scoped-site-crawler-for-markdown-datasets.md) | Domain-Scoped | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` | [JSON](workflows/domain-scoped-site-crawler-for-markdown-datasets.json) |  |
| 26 | [ESPN Scores, Standings, Teams & News by League](docs/espn-scores-standings-teams-and-news-by-league.md) | ESPN | `mode`, `sport`, `league`, `homeScore`, `awayScore` | [JSON](workflows/espn-scores-standings-teams-and-news-by-league.json) | [Watch](https://www.youtube.com/shorts/3l0-w6FeFis) |
| 27 | [EURES Cross-Border Job Search & Vacancy Lookup](docs/eures-cross-border-job-search-and-vacancy-lookup.md) | EURES | `title`, `employerName`, `countries`, `positionScheduleCodes`, `positionOfferingCode` | [JSON](workflows/eures-cross-border-job-search-and-vacancy-lookup.json) | [Watch](https://www.youtube.com/shorts/s-50u5Ehi1A) |
| 28 | [Expedia Hotel Rate & Guest Rating Finder](docs/expedia-hotel-rate-and-guest-rating-finder.md) | Expedia | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` | [JSON](workflows/expedia-hotel-rate-and-guest-rating-finder.json) | [Watch](https://www.youtube.com/shorts/SR9749Rg_YE) |
| 29 | [Facebook Marketplace Listing & Price Extractor](docs/facebook-marketplace-listing-and-price-extractor.md) | Facebook Marketplace | `title`, `price`, `city`, `state`, `locationText` | [JSON](workflows/facebook-marketplace-listing-and-price-extractor.json) |  |
| 30 | [Fiverr Gig & Seller Sitemap Directory Scraper](docs/fiverr-gig-and-seller-sitemap-directory-scraper.md) | Fiverr | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` | [JSON](workflows/fiverr-gig-and-seller-sitemap-directory-scraper.json) | [Watch](https://www.youtube.com/shorts/JsVKl5TOvJE) |
| 31 | [GitLab Careers Job Listings & Company Profile Extractor](docs/gitlab-careers-job-listings-and-company-profile-extractor.md) | GitLab | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [JSON](workflows/gitlab-careers-job-listings-and-company-profile-extractor.json) | [Watch](https://www.youtube.com/shorts/quwZz-RlL0I) |
| 32 | [Global B2B Supplier Finder by Product & Country](docs/global-b2b-supplier-finder-by-product-and-country.md) | Global | `companyName`, `country`, `city`, `email`, `phone` | [JSON](workflows/global-b2b-supplier-finder-by-product-and-country.json) | [Watch](https://www.youtube.com/shorts/DtERq3LcfPg) |
| 33 | [Goodreads Book, Author & Listopia List Scraper](docs/goodreads-book-author-and-listopia-list-scraper.md) | Goodreads | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` | [JSON](workflows/goodreads-book-author-and-listopia-list-scraper.json) | [Watch](https://www.youtube.com/shorts/e5x8QW7iaI4) |
| 34 | [Google Flights Fare & Itinerary Filter Scraper](docs/google-flights-fare-and-itinerary-filter-scraper.md) | Google Flights | `price`, `airline`, `departureAirport`, `departureTime`, `arrivalAirport` | [JSON](workflows/google-flights-fare-and-itinerary-filter-scraper.json) | [Watch](https://www.youtube.com/shorts/ntNLhXTe4VE) |
| 35 | [Google Fonts Library Metadata Extractor](docs/google-fonts-library-metadata-extractor.md) | Google | `family`, `category`, `isVariable`, `weights`, `subsets` | [JSON](workflows/google-fonts-library-metadata-extractor.json) | [Watch](https://www.youtube.com/shorts/tM3zUR3niAc) |
| 36 | [Google Image Search Results & Metadata Scraper](docs/google-image-search-results-and-metadata-scraper.md) | Google Search | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` | [JSON](workflows/google-image-search-results-and-metadata-scraper.json) |  |
| 37 | [Google Maps Address & Coordinate Geocoding Lookup](docs/google-maps-address-and-coordinate-geocoding-lookup.md) | Google Maps | `mode`, `inputAddress`, `inputLocation`, `resolved`, `name` | [JSON](workflows/google-maps-address-and-coordinate-geocoding-lookup.json) | [Watch](https://www.youtube.com/shorts/-0lOqfJ73XA) |
| 38 | [Google Maps Business Lead & Email Finder](docs/google-maps-business-lead-and-email-finder.md) | Google Maps | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` | [JSON](workflows/google-maps-business-lead-and-email-finder.json) | [Watch](https://www.youtube.com/shorts/ofD2844kDPQ) |
| 39 | [Google Maps Grid-Based Market Saturation Scanner](docs/google-maps-grid-based-market-saturation-scanner.md) | Google Maps | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` | [JSON](workflows/google-maps-grid-based-market-saturation-scanner.json) | [Watch](https://www.youtube.com/shorts/uom3-Fy_xFk) |
| 40 | [Google Maps Restaurant Menu & Popular Dish Extractor](docs/google-maps-restaurant-menu-and-popular-dish-extractor.md) | Google Maps | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` | [JSON](workflows/google-maps-restaurant-menu-and-popular-dish-extractor.json) | [Watch](https://www.youtube.com/shorts/4QaUxl0V_kY) |
| 41 | [Google News Keyword & Full-Text Article Scraper](docs/google-news-keyword-and-full-text-article-scraper.md) | Google News | `title`, `source`, `domain`, `publishedAt`, `url` | [JSON](workflows/google-news-keyword-and-full-text-article-scraper.json) | [Watch](https://www.youtube.com/shorts/Bjy20zqqfI0) |
| 42 | [Google Scholar Paper & Citation Search Scraper](docs/google-scholar-paper-and-citation-search-scraper.md) | Google Scholar | `title`, `name`, `authors`, `year`, `publication` | [JSON](workflows/google-scholar-paper-and-citation-search-scraper.json) | [Watch](https://www.youtube.com/shorts/jtGItT4Ff78) |
| 43 | [Google Shopping Price Comparison & Deal Finder](docs/google-shopping-price-comparison-and-deal-finder.md) | Google Shopping | `title`, `price`, `merchant`, `rating`, `reviewCount` | [JSON](workflows/google-shopping-price-comparison-and-deal-finder.json) |  |
| 44 | [Google Trends Interest & Related Query Scraper](docs/google-trends-interest-and-related-query-scraper.md) | Google Trends | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` | [JSON](workflows/google-trends-interest-and-related-query-scraper.json) | [Watch](https://www.youtube.com/shorts/gDZBpA25UB8) |
| 45 | [Google Workspace Marketplace App Review Extractor by App ID](docs/google-workspace-marketplace-app-review-extractor-by-app-id.md) | Google | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` | [JSON](workflows/google-workspace-marketplace-app-review-extractor-by-app-id.json) | [Watch](https://www.youtube.com/shorts/HsSSxfYWOAk) |
| 46 | [Greenhouse ATS Job Board Lookup by Company](docs/greenhouse-ats-job-board-lookup-by-company.md) | Greenhouse | `title`, `companySlug`, `companyName`, `location`, `departments` | [JSON](workflows/greenhouse-ats-job-board-lookup-by-company.json) |  |
| 47 | [GulfTalent Job Listings Across 16 Middle East Markets](docs/gulftalent-job-listings-across-16-middle-east-markets.md) | GulfTalent | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [JSON](workflows/gulftalent-job-listings-across-16-middle-east-markets.json) | [Watch](https://www.youtube.com/shorts/QleqU-hmQcI) |
| 48 | [Himalayas Remote Job Finder with Salary & Tech Stack](docs/himalayas-remote-job-finder-with-salary-and-tech-stack.md) | Himalayas | `title`, `company`, `salaryMin`, `salaryMax`, `salaryPeriod` | [JSON](workflows/himalayas-remote-job-finder-with-salary-and-tech-stack.json) | [Watch](https://www.youtube.com/shorts/OwuknGY8obI) |
| 49 | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | Indeed | `positionName`, `displayTitle`, `company`, `rating`, `salary` | [JSON](workflows/indeed-global-job-scraper-with-company-salary-reports.json) | [Watch](https://www.youtube.com/shorts/33f3pNEO6Oc) |
| 50 | [Lever Job Board Postings by Company Slug](docs/lever-job-board-postings-by-company-slug.md) | Lever | `title`, `companySlug`, `location`, `salaryText`, `createdAt` | [JSON](workflows/lever-job-board-postings-by-company-slug.json) | [Watch](https://www.youtube.com/shorts/Fj8lsPbASu0) |
| 51 | [Lowe's Price, Stock & Specification Scraper](docs/lowe-s-price-stock-and-specification-scraper.md) | Lowe's | `title`, `brand`, `price`, `originalPrice`, `rating` | [JSON](workflows/lowe-s-price-stock-and-specification-scraper.json) | [Watch](https://www.youtube.com/shorts/9XQOM-dOnq4) |
| 52 | [MLB Teams, Player Search & Season Schedule Lookup](docs/mlb-teams-player-search-and-season-schedule-lookup.md) | MLB | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` | [JSON](workflows/mlb-teams-player-search-and-season-schedule-lookup.json) | [Watch](https://www.youtube.com/shorts/4VOTofCYCmk) |
| 53 | [Multi-League Season Results & Team Lookup](docs/multi-league-season-results-and-team-lookup.md) | Multi-League | `homeTeam`, `awayTeam`, `homeScore`, `awayScore`, `matchDate` | [JSON](workflows/multi-league-season-results-and-team-lookup.json) | [Watch](https://www.youtube.com/shorts/-_kZpsDWfXw) |
| 54 | [NetEase Cloud Music Song, Chart & Playlist Scraper](docs/netease-cloud-music-song-chart-and-playlist-scraper.md) | NetEase Cloud Music | `name`, `artist`, `album`, `rankPosition`, `playlistName` | [JSON](workflows/netease-cloud-music-song-chart-and-playlist-scraper.json) | [Watch](https://www.youtube.com/shorts/k3LbS3Z4Eqc) |
| 55 | [New Jersey Business Registry Lookup & Name Checker](docs/new-jersey-business-registry-lookup-and-name-checker.md) | NJ business registry | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` | [JSON](workflows/new-jersey-business-registry-lookup-and-name-checker.json) | [Watch](https://www.youtube.com/shorts/tGV77V4rMqk) |
| 56 | [OP.GG League of Legends Tier List & Win Rate Tracker](docs/op-gg-league-of-legends-tier-list-and-win-rate-tracker.md) | OP.GG | `championName`, `tier`, `tierNumber`, `tierRank`, `rankChange` | [JSON](workflows/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json) | [Watch](https://www.youtube.com/shorts/8n_zHdGyO-4) |
| 57 | [Pexels Stock Media Scraper](docs/pexels-stock-media-scraper.md) | Pexels | `title`, `photographerName`, `width`, `height`, `orientation` | [JSON](workflows/pexels-stock-media-scraper.json) | [Watch](https://www.youtube.com/shorts/8eZdJt-fTS0) |
| 58 | [Pinterest Trending Topics & Shopping Category Scraper](docs/pinterest-trending-topics-and-shopping-category-scraper.md) | Pinterest | `term`, `title`, `name`, `region`, `rank` | [JSON](workflows/pinterest-trending-topics-and-shopping-category-scraper.json) | [Watch](https://www.youtube.com/shorts/14Wbs-96RPg) |
| 59 | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](docs/reddit-multi-mode-scraper-for-posts-comments-and-profiles.md) | Reddit | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` | [JSON](workflows/reddit-multi-mode-scraper-for-posts-comments-and-profiles.json) | [Watch](https://www.youtube.com/shorts/3TmxkUNaB0U) |
| 60 | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | Shopify | `title`, `price`, `compareAtPrice`, `available`, `vendor` | [JSON](workflows/shopify-store-catalog-and-pricing-extractor.json) | [Watch](https://www.youtube.com/shorts/398NV7q-K6w) |
| 61 | [Snapchat Topic Spotlight Feed & Content Tag Extractor](docs/snapchat-topic-spotlight-feed-and-content-tag-extractor.md) | Snapchat | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` | [JSON](workflows/snapchat-topic-spotlight-feed-and-content-tag-extractor.json) | [Watch](https://www.youtube.com/shorts/8X4vE4jUEWo) |
| 62 | [SofaScore Live Scores, Standings & Team Search Data](docs/sofascore-live-scores-standings-and-team-search-data.md) | SofaScore | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [JSON](workflows/sofascore-live-scores-standings-and-team-search-data.json) | [Watch](https://www.youtube.com/shorts/qMmkq9VlH8k) |
| 63 | [startup.jobs Category & Keyword Job Scraper](docs/startup-jobs-category-and-keyword-job-scraper.md) | startup.jobs | `title`, `company`, `location`, `salary`, `postedAt` | [JSON](workflows/startup-jobs-category-and-keyword-job-scraper.json) | [Watch](https://www.youtube.com/shorts/SOMB7J9-Iak) |
| 64 | [Steam Game Reviews & Playtime Extractor](docs/steam-game-reviews-and-playtime-extractor.md) | Steam | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` | [JSON](workflows/steam-game-reviews-and-playtime-extractor.json) | [Watch](https://www.youtube.com/shorts/SPN2mTIbS5M) |
| 65 | [StockTwits Ticker Sentiment & Trending Symbol Feed](docs/stocktwits-ticker-sentiment-and-trending-symbol-feed.md) | StockTwits | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` | [JSON](workflows/stocktwits-ticker-sentiment-and-trending-symbol-feed.json) | [Watch](https://www.youtube.com/shorts/Xv7gw9VMcEc) |
| 66 | [Threads Public Post, Reply & Profile Data Extractor](docs/threads-public-post-reply-and-profile-data-extractor.md) | Threads | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` | [JSON](workflows/threads-public-post-reply-and-profile-data-extractor.json) | [Watch](https://www.youtube.com/shorts/VrUu5YRxyMo) |
| 67 | [TikTok Explore Feed Trending Post Scraper](docs/tiktok-explore-feed-trending-post-scraper.md) | TikTok | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` | [JSON](workflows/tiktok-explore-feed-trending-post-scraper.json) | [Watch](https://www.youtube.com/shorts/EfkUb9StRys) |
| 68 | [TikTok Hashtag Momentum & Top Creator Tracker](docs/tiktok-hashtag-momentum-and-top-creator-tracker.md) | TikTok | `rankIndex`, `hashtagName`, `publishCnt`, `vv` | [JSON](workflows/tiktok-hashtag-momentum-and-top-creator-tracker.json) | [Watch](https://www.youtube.com/shorts/C3buLaYtlGg) |
| 69 | [TikTok Keyword Search & Discovery Scraper](docs/tiktok-keyword-search-and-discovery-scraper.md) | TikTok | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` | [JSON](workflows/tiktok-keyword-search-and-discovery-scraper.json) |  |
| 70 | [TikTok Post & Slideshow Detail Scraper](docs/tiktok-post-and-slideshow-detail-scraper.md) | TikTok | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` | [JSON](workflows/tiktok-post-and-slideshow-detail-scraper.json) | [Watch](https://www.youtube.com/shorts/ec-4Qn_JBjI) |
| 71 | [TikTok Verified Mention Tracker](docs/tiktok-verified-mention-tracker.md) | TikTok | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` | [JSON](workflows/tiktok-verified-mention-tracker.json) | [Watch](https://www.youtube.com/shorts/06JYF6pVjgE) |
| 72 | [Unsplash Photo Search by Topic, Collection & Creator](docs/unsplash-photo-search-by-topic-collection-and-creator.md) | Unsplash | `title`, `photographerName`, `orientation`, `width`, `likes` | [JSON](workflows/unsplash-photo-search-by-topic-collection-and-creator.json) | [Watch](https://www.youtube.com/shorts/X227KkxNLKE) |
| 73 | [US Walkability, Transit & Bike Score Extractor](docs/us-walkability-transit-and-bike-score-extractor.md) | Walk Score | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` | [JSON](workflows/us-walkability-transit-and-bike-score-extractor.json) | [Watch](https://www.youtube.com/shorts/yCT9c3LRopU) |
| 74 | [Washington Trails Association Hike & Trip Report Finder](docs/washington-trails-association-hike-and-trip-report-finder.md) | Washington Trails Association | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` | [JSON](workflows/washington-trails-association-hike-and-trip-report-finder.json) | [Watch](https://www.youtube.com/shorts/0sgh1HcSZeM) |
| 75 | [We Work Remotely Job Listings & Salary Extractor](docs/we-work-remotely-job-listings-and-salary-extractor.md) | We Work Remotely | `title`, `company`, `category`, `salary`, `postedAt` | [JSON](workflows/we-work-remotely-job-listings-and-salary-extractor.json) | [Watch](https://www.youtube.com/shorts/aJWSYR7WvXE) |
| 76 | [Website Contact Page Email & Phone Crawler](docs/website-contact-page-email-and-phone-crawler.md) | Any website | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` | [JSON](workflows/website-contact-page-email-and-phone-crawler.json) | [Watch](https://www.youtube.com/shorts/MHdeuiVwMZA) |
| 77 | [Workday Careers Site Job Listings Extractor](docs/workday-careers-site-job-listings-extractor.md) | Workday | `title`, `tenant`, `location`, `postedOn` | [JSON](workflows/workday-careers-site-job-listings-extractor.json) | [Watch](https://www.youtube.com/shorts/cP29fxKOpvM) |
| 78 | [World Market Product Scraper](docs/world-market-product-scraper.md) | World Market | `title`, `price`, `originalPrice`, `saleBadge`, `rating` | [JSON](workflows/world-market-product-scraper.json) | [Watch](https://www.youtube.com/shorts/Fkk6_86DIpM) |
| 79 | [X Broadcast Viewer History & Replay Link Scraper](docs/x-broadcast-viewer-history-and-replay-link-scraper.md) | X | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` | [JSON](workflows/x-broadcast-viewer-history-and-replay-link-scraper.json) | [Watch](https://www.youtube.com/shorts/qz4_2L_skN8) |
| 80 | [X Post, Reply & Profile Lookup by Link or ID](docs/x-post-reply-and-profile-lookup-by-link-or-id.md) | X | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` | [JSON](workflows/x-post-reply-and-profile-lookup-by-link-or-id.json) | [Watch](https://www.youtube.com/shorts/KNhmHdh3ySA) |
| 81 | [YouTube Caption & Whisper AI Transcript Extractor](docs/youtube-caption-and-whisper-ai-transcript-extractor.md) | YouTube | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` | [JSON](workflows/youtube-caption-and-whisper-ai-transcript-extractor.json) |  |
| 82 | [YouTube Channel Video Catalog & Profile Scraper](docs/youtube-channel-video-catalog-and-profile-scraper.md) | YouTube | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` | [JSON](workflows/youtube-channel-video-catalog-and-profile-scraper.json) | [Watch](https://www.youtube.com/shorts/xDHs0bY3IkI) |
| 83 | [YouTube Community Tab Post & Poll Scraper](docs/youtube-community-tab-post-and-poll-scraper.md) | YouTube | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` | [JSON](workflows/youtube-community-tab-post-and-poll-scraper.json) | [Watch](https://www.youtube.com/shorts/1C7fkD7-Irg) |
| 84 | [YouTube Search Results & Entity Type Scraper](docs/youtube-search-results-and-entity-type-scraper.md) | YouTube | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` | [JSON](workflows/youtube-search-results-and-entity-type-scraper.json) | [Watch](https://www.youtube.com/shorts/cENEfxTSy1Y) |
| 85 | [YouTube Trending Feed Extractor by Category & Market](docs/youtube-trending-feed-extractor-by-category-and-market.md) | YouTube | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` | [JSON](workflows/youtube-trending-feed-extractor-by-category-and-market.json) | [Watch](https://www.youtube.com/shorts/IntXPE8numc) |
| 86 | [YouTube Video Comment & Reply Thread Scraper](docs/youtube-video-comment-and-reply-thread-scraper.md) | YouTube | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` | [JSON](workflows/youtube-video-comment-and-reply-thread-scraper.json) |  |
| 87 | [YouTube Video Metadata & Chapter Extractor](docs/youtube-video-metadata-and-chapter-extractor.md) | YouTube | `url`, `title`, `viewCount`, `likeCount`, `commentCount` | [JSON](workflows/youtube-video-metadata-and-chapter-extractor.json) | [Watch](https://www.youtube.com/shorts/7aje3REbe24) |
| 88 | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | Zillow | `address`, `price`, `soldPrice`, `beds`, `baths` | [JSON](workflows/zillow-for-sale-rent-and-sold-listing-extractor.json) | [Watch](https://www.youtube.com/shorts/bNjKOMdRlSY) |
| 89 | [Zillow Research County Home Value Trend Scraper](docs/zillow-research-county-home-value-trend-scraper.md) | Zillow | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` | [JSON](workflows/zillow-research-county-home-value-trend-scraper.json) | [Watch](https://www.youtube.com/shorts/ZHpo1ej5zvc) |

## FAQ

### Are these n8n workflows free?
Yes. The workflow files are MIT-licensed. Each one calls a public Apify Actor on your own Apify account, so the only cost is that Actor's usage.

### Do I need an Apify account?
Yes. The **Run Apify Actor** node sends your Apify API token as a Query Auth credential. Apify's free plan includes a monthly usage credit, which is enough for small test runs. No token is stored in the JSON files.

### How much does a run cost?
It depends on the Actor's pricing (per result, per event or per compute unit) and on how many rows you ask for. Each workflow page links its Actor; the Actor's Pricing tab shows the current price. Start with a small limit in **Configure input**.

### Can I export the rows to Google Sheets or CSV?
Yes. Every workflow ends in a disabled **Google Sheets** node set to append rows with automatic column mapping; enable it after adding your Google credential and sheet ID. For CSV, add n8n's **Convert to File** node after **Rows ready**.

### How do I import a workflow into n8n?
Use **Import from URL** with the workflow's import link (`https://scraperfinder.com/n8n/<name>.json`, on each workflow page), or download the file and use **Import from file**. Both are in the workflow editor's **⋯** menu. Then select your Apify credential in **Run Apify Actor**.

### Does it work on n8n Cloud and self-hosted n8n?
Yes. The workflows only use core nodes (Schedule Trigger, Code, HTTP Request, No Operation, Google Sheets), which ship with both.

### How long can a run take?
The **Run Apify Actor** node calls `run-sync-get-dataset-items`, which waits up to 300 seconds for the run and returns the rows. For larger jobs, start the run with `/runs` and read its dataset when it finishes.

### What data do these workflows collect?
Only public pages: no logins, cookies or private accounts. Check the target site's terms and your local law before running at scale.

## How every workflow is built

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

- **Configure input** holds the Actor input as a plain object; the Actor's input schema is listed on each workflow page.
- **Normalize + dedupe** trims strings, drops empty values, adds `_source` and `_scrapedAt`, and removes duplicate rows on a stable ID or URL the Actor returns (never an email or phone: chain locations share those).
- Every starter input is checked against the Actor's input schema when the repo is published, and the first run stays small (at most 50 rows) so it fits n8n's 300-second wait.

## Related

- Every workflow with its import link and setup: https://scraperfinder.com/n8n/
- Agent skills (SKILL.md) for the same Actors: https://scraperfinder.com/skills/
- Short video breakdowns: https://www.youtube.com/@ScraperFinder (each video's workflow: https://scraperfinder.com/videos/)
- Compare the tools for any website (output fields, price per 1,000 results, official API): https://scraperfinder.com
- Step-by-step tutorials (dev.to series "Free n8n scraping workflows"): https://dev.to/scraperfinder/series/46235
- Setup notes: [docs/setup-apify.md](docs/setup-apify.md), [docs/import.md](docs/import.md)

## Contributing

Missing a site? [Request a workflow](https://github.com/bolvein-firex/scraping-n8n-workflows/issues/new/choose). Questions go to [Discussions](https://github.com/bolvein-firex/scraping-n8n-workflows/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Guardrails

Public data only. Do not use these workflows for private, login-protected or paywalled data. Respect robots.txt, site terms and local law.

## License

MIT
