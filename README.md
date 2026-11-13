# Scraping n8n Workflows

A collection of free, runnable n8n workflows that pull public web data from Google Maps, Amazon, Shopify, Zillow, Airbnb, Indeed, TikTok, Reddit and 48 more sources through Apify Actors, then clean, dedupe and send the rows to Google Sheets or the next node.

**72 workflows** · 44 with a YouTube Short · last updated 2026-11-13 · MIT licence

Reviewed by n8n and listed in the official template gallery: [Google Maps Business Lead & Email Finder](https://n8n.io/workflows/22413).

## Quick start

1. Pick a workflow below and copy its raw JSON link, for example `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/google-maps-business-lead-and-email-finder.json`.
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
| Email new Indeed jobs that meet your salary and employer-rating bar with Apify and Google Sheets | Emails only the new Indeed jobs that meet your salary and employer-rating bar, skipping reposts and words you never want. | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | [JSON](use-cases/indeed-global-job-scraper-with-company-salary-reports.json) |
| Detect competitor Shopify sales, launches and price changes with Apify, Google Sheets and Slack | Tells Slack when a competitor's Shopify store starts or ends a sale, launches or drops products, or moves prices. | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | [JSON](use-cases/shopify-store-catalog-and-pricing-extractor.json) |
| Screen new Zillow listings for rental yield and price cuts with Apify, Google Sheets and Gmail | Underwrites new Zillow listings with simple rental math and emails the ones (and the price cuts) that clear your net-yield bar. | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | [JSON](use-cases/zillow-for-sale-rent-and-sold-listing-extractor.json) |

## Find a workflow by job

### Lead generation

| Job | Workflow | Returns |
|---|---|---|
| Apartments.com rental listing scraper | [Apartments.com Rental Listing & Floor Plan Scraper](docs/apartments-com-rental-listing-and-floor-plan-scraper.md) | `name`, `address`, `priceMin`, `priceMax`, `priceCurrency` |
| Crexi commercial property listings scraper | [Crexi Commercial Property Listings & Pricing Extractor](docs/crexi-commercial-property-listings-and-pricing-extractor.md) | `name`, `transaction_type`, `property_type`, `price`, `net_operating_income` |
| Google Maps leads with emails | [Google Maps Business Lead & Email Finder](docs/google-maps-business-lead-and-email-finder.md) | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` |
| Google Maps search beyond 120 results | [Google Maps Grid-Based Market Saturation Scanner](docs/google-maps-grid-based-market-saturation-scanner.md) | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` |
| GulfTalent job listings across 16 middle east markets | [GulfTalent Job Listings Across 16 Middle East Markets](docs/gulftalent-job-listings-across-16-middle-east-markets.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Lowe's price, stock scraper | [Lowe's Price, Stock & Specification Scraper](docs/lowe-s-price-stock-and-specification-scraper.md) | `title`, `brand`, `price`, `originalPrice`, `rating` |
| New Jersey business entity search | [New Jersey Business Registry Lookup & Name Checker](docs/new-jersey-business-registry-lookup-and-name-checker.md) | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` |
| Threads public post, reply scraper | [Threads Public Post, Reply & Profile Data Extractor](docs/threads-public-post-reply-and-profile-data-extractor.md) | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` |
| Find emails and phone numbers from a list of websites | [Website Contact Page Email & Phone Crawler](docs/website-contact-page-email-and-phone-crawler.md) | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` |

### E-commerce and price tracking

| Job | Workflow | Returns |
|---|---|---|
| AliExpress product search export | [AliExpress Multi-Region Search, Store & Review Scraper](docs/aliexpress-multi-region-search-store-and-review-scraper.md) | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` |
| Amazon brand store page scraper | [Amazon Brand Store Page & Merchandising Crawler](docs/amazon-brand-store-page-and-merchandising-crawler.md) | `brand`, `pageName`, `asin`, `title`, `url` |
| Amazon deals grid | [Amazon Deals Grid Tracker by Category & Discount](docs/amazon-deals-grid-tracker-by-category-and-discount.md) | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` |
| Amazon price tracking | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | `title`, `asin`, `price`, `stars`, `reviewsCount` |
| Facebook Marketplace scraper | [Facebook Marketplace Listing & Price Extractor](docs/facebook-marketplace-listing-and-price-extractor.md) | `title`, `price`, `city`, `state`, `locationText` |
| Goodreads book, author scraper | [Goodreads Book, Author & Listopia List Scraper](docs/goodreads-book-author-and-listopia-list-scraper.md) | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` |
| Google Shopping price comparison | [Google Shopping Price Comparison & Deal Finder](docs/google-shopping-price-comparison-and-deal-finder.md) | `title`, `price`, `merchant`, `rating`, `reviewCount` |
| Pinterest trending topics scraper | [Pinterest Trending Topics & Shopping Category Scraper](docs/pinterest-trending-topics-and-shopping-category-scraper.md) | `term`, `title`, `name`, `region`, `rank` |
| Scrape a Shopify store's products and prices | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | `title`, `price`, `compareAtPrice`, `available`, `vendor` |
| World Market product scraper | [World Market Product Scraper](docs/world-market-product-scraper.md) | `title`, `price`, `originalPrice`, `saleBadge`, `rating` |

### Real estate

| Job | Workflow | Returns |
|---|---|---|
| Walk Score for a list of addresses | [US Walkability, Transit & Bike Score Extractor](docs/us-walkability-transit-and-bike-score-extractor.md) | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` |
| Zillow for-sale, rental and sold listings | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | `address`, `price`, `soldPrice`, `beds`, `baths` |
| Zillow research county home value trend scraper | [Zillow Research County Home Value Trend Scraper](docs/zillow-research-county-home-value-trend-scraper.md) | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` |

### Travel and short-term rentals

| Job | Workflow | Returns |
|---|---|---|
| Airbnb price scraper | [Airbnb Listing Price & Location Finder](docs/airbnb-listing-price-and-location-finder.md) | `name`, `nightlyPrice`, `totalPrice`, `rating`, `reviewCount` |
| Booking.com hotel prices for your dates | [Booking.com Hotel Price & Amenity Search Scraper](docs/booking-com-hotel-price-and-amenity-search-scraper.md) | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` |
| Google Flights fare scraper | [Google Flights Fare & Itinerary Filter Scraper](docs/google-flights-fare-and-itinerary-filter-scraper.md) | `price`, `airline`, `departureAirport`, `departureTime`, `arrivalAirport` |
| Washington Trails Association hike | [Washington Trails Association Hike & Trip Report Finder](docs/washington-trails-association-hike-and-trip-report-finder.md) | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` |

### Jobs and salaries

| Job | Workflow | Returns |
|---|---|---|
| Coursera course scraper | [Coursera Course & Specialization Catalog Scraper](docs/coursera-course-and-specialization-catalog-scraper.md) | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` |
| Fiverr gig scraper | [Fiverr Gig & Seller Sitemap Directory Scraper](docs/fiverr-gig-and-seller-sitemap-directory-scraper.md) | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` |
| Greenhouse ATS job board | [Greenhouse ATS Job Board Lookup by Company](docs/greenhouse-ats-job-board-lookup-by-company.md) | `title`, `companySlug`, `companyName`, `location`, `departments` |
| Himalayas remote job | [Himalayas Remote Job Finder with Salary & Tech Stack](docs/himalayas-remote-job-finder-with-salary-and-tech-stack.md) | `title`, `company`, `salaryMin`, `salaryMax`, `salaryPeriod` |
| Indeed job scraper with salaries | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | `positionName`, `displayTitle`, `company`, `rating`, `salary` |
| Lever job board postings | [Lever Job Board Postings by Company Slug](docs/lever-job-board-postings-by-company-slug.md) | `title`, `companySlug`, `location`, `salaryText`, `createdAt` |
| startup.jobs category scraper | [startup.jobs Category & Keyword Job Scraper](docs/startup-jobs-category-and-keyword-job-scraper.md) | `title`, `company`, `location`, `salary`, `postedAt` |
| We Work Remotely job listings scraper | [We Work Remotely Job Listings & Salary Extractor](docs/we-work-remotely-job-listings-and-salary-extractor.md) | `title`, `company`, `category`, `salary`, `postedAt` |
| Workday careers site job listings scraper | [Workday Careers Site Job Listings Extractor](docs/workday-careers-site-job-listings-extractor.md) | `title`, `tenant`, `location`, `postedOn` |

### Social media and trends

| Job | Workflow | Returns |
|---|---|---|
| Complete page capture | [Complete Page Capture - Screenshot & PDF](docs/complete-page-capture-screenshot-and-pdf.md) | `startUrl`, `url`, `pageTitle`, `status`, `httpStatus` |
| Dailymotion video discovery | [Dailymotion Video Discovery by Topic & Channel](docs/dailymotion-video-discovery-by-topic-and-channel.md) | `title`, `ownerUsername`, `views`, `likes`, `duration` |
| DeviantArt artwork search, gallery | [DeviantArt Artwork Search, Gallery & Trending Feed](docs/deviantart-artwork-search-gallery-and-trending-feed.md) | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` |
| Google image Search results scraper | [Google Image Search Results & Metadata Scraper](docs/google-image-search-results-and-metadata-scraper.md) | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |
| Google News keyword scraper | [Google News Keyword & Full-Text Article Scraper](docs/google-news-keyword-and-full-text-article-scraper.md) | `title`, `source`, `domain`, `publishedAt`, `url` |
| Export Google Trends data | [Google Trends Interest & Related Query Scraper](docs/google-trends-interest-and-related-query-scraper.md) | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` |
| NetEase Cloud Music song, chart scraper | [NetEase Cloud Music Song, Chart & Playlist Scraper](docs/netease-cloud-music-song-chart-and-playlist-scraper.md) | `name`, `artist`, `album`, `rankPosition`, `playlistName` |
| Pexels stock media scraper | [Pexels Stock Media Scraper](docs/pexels-stock-media-scraper.md) | `title`, `photographerName`, `width`, `height`, `orientation` |
| Reddit posts and comments scraper | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](docs/reddit-multi-mode-scraper-for-posts-comments-and-profiles.md) | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` |
| Snapchat topic spotlight feed scraper | [Snapchat Topic Spotlight Feed & Content Tag Extractor](docs/snapchat-topic-spotlight-feed-and-content-tag-extractor.md) | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` |
| StockTwits ticker sentiment | [StockTwits Ticker Sentiment & Trending Symbol Feed](docs/stocktwits-ticker-sentiment-and-trending-symbol-feed.md) | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` |
| TikTok explore feed trending post scraper | [TikTok Explore Feed Trending Post Scraper](docs/tiktok-explore-feed-trending-post-scraper.md) | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` |
| TikTok trending hashtags | [TikTok Hashtag Momentum & Top Creator Tracker](docs/tiktok-hashtag-momentum-and-top-creator-tracker.md) | `rankIndex`, `hashtagName`, `publishCnt`, `vv` |
| TikTok keyword search scraper | [TikTok Keyword Search & Discovery Scraper](docs/tiktok-keyword-search-and-discovery-scraper.md) | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok post scraper | [TikTok Post & Slideshow Detail Scraper](docs/tiktok-post-and-slideshow-detail-scraper.md) | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok verified mention | [TikTok Verified Mention Tracker](docs/tiktok-verified-mention-tracker.md) | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` |
| Unsplash photo search | [Unsplash Photo Search by Topic, Collection & Creator](docs/unsplash-photo-search-by-topic-collection-and-creator.md) | `title`, `photographerName`, `orientation`, `width`, `likes` |
| X broadcast viewer history scraper | [X Broadcast Viewer History & Replay Link Scraper](docs/x-broadcast-viewer-history-and-replay-link-scraper.md) | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` |
| X post, reply | [X Post, Reply & Profile Lookup by Link or ID](docs/x-post-reply-and-profile-lookup-by-link-or-id.md) | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` |
| YouTube caption scraper | [YouTube Caption & Whisper AI Transcript Extractor](docs/youtube-caption-and-whisper-ai-transcript-extractor.md) | `video_id`, `title`, `channel_name`, `publishedAt`, `transcript_language` |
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
| Steam game reviews scraper | [Steam Game Reviews & Playtime Extractor](docs/steam-game-reviews-and-playtime-extractor.md) | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` |

### Other public data

| Job | Workflow | Returns |
|---|---|---|
| Decrypt crypto news | [Decrypt Crypto News Finder by Category & Keyword](docs/decrypt-crypto-news-finder-by-category-and-keyword.md) | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` |
| Domain-Scoped site scraper | [Domain-Scoped Site Crawler for Markdown Datasets](docs/domain-scoped-site-crawler-for-markdown-datasets.md) | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |
| ESPN scores, standings, teams | [ESPN Scores, Standings, Teams & News by League](docs/espn-scores-standings-teams-and-news-by-league.md) | `mode`, `sport`, `league`, `homeScore`, `awayScore` |
| Google Scholar paper scraper | [Google Scholar Paper & Citation Search Scraper](docs/google-scholar-paper-and-citation-search-scraper.md) | `title`, `name`, `authors`, `year`, `publication` |
| MLB teams, player search | [MLB Teams, Player Search & Season Schedule Lookup](docs/mlb-teams-player-search-and-season-schedule-lookup.md) | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` |
| Multi-League season results | [Multi-League Season Results & Team Lookup](docs/multi-league-season-results-and-team-lookup.md) | `homeTeam`, `awayTeam`, `homeScore`, `awayScore`, `matchDate` |
| OP.GG league of legends tier list | [OP.GG League of Legends Tier List & Win Rate Tracker](docs/op-gg-league-of-legends-tier-list-and-win-rate-tracker.md) | `championName`, `tier`, `tierNumber`, `tierRank`, `rankChange` |
| SofaScore live scores, standings | [SofaScore Live Scores, Standings & Team Search Data](docs/sofascore-live-scores-standings-and-team-search-data.md) | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |

## All workflows

Output fields are the Actor's own column names, read from its dataset schema at publish time.

| # | Workflow | Platform | Output fields | File | Short |
|---|---|---|---|---|---|
| 1 | [Airbnb Listing Price & Location Finder](docs/airbnb-listing-price-and-location-finder.md) | Airbnb | `name`, `nightlyPrice`, `totalPrice`, `rating`, `reviewCount` | [JSON](workflows/airbnb-listing-price-and-location-finder.json) | [Watch](https://www.youtube.com/shorts/aVEDRMB3vsU) |
| 2 | [AliExpress Multi-Region Search, Store & Review Scraper](docs/aliexpress-multi-region-search-store-and-review-scraper.md) | AliExpress | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` | [JSON](workflows/aliexpress-multi-region-search-store-and-review-scraper.json) | [Watch](https://www.youtube.com/shorts/lY2MQAk6oJA) |
| 3 | [Amazon Brand Store Page & Merchandising Crawler](docs/amazon-brand-store-page-and-merchandising-crawler.md) | Amazon | `brand`, `pageName`, `asin`, `title`, `url` | [JSON](workflows/amazon-brand-store-page-and-merchandising-crawler.json) |  |
| 4 | [Amazon Customer Review & Rating Summary Scraper](docs/amazon-customer-review-and-rating-summary-scraper.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [JSON](workflows/amazon-customer-review-and-rating-summary-scraper.json) | [Watch](https://www.youtube.com/shorts/WhVOks5q4MU) |
| 5 | [Amazon Deals Grid Tracker by Category & Discount](docs/amazon-deals-grid-tracker-by-category-and-discount.md) | Amazon | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` | [JSON](workflows/amazon-deals-grid-tracker-by-category-and-discount.json) | [Watch](https://www.youtube.com/shorts/rbaQJ__OtNg) |
| 6 | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | Amazon | `title`, `asin`, `price`, `stars`, `reviewsCount` | [JSON](workflows/amazon-multi-domain-product-price-and-detail-scraper.json) | [Watch](https://www.youtube.com/shorts/SqsDoB0jyD8) |
| 7 | [Amazon Review Aggregates & Extended History Scraper](docs/amazon-review-aggregates-and-extended-history-scraper.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [JSON](workflows/amazon-review-aggregates-and-extended-history-scraper.json) |  |
| 8 | [Apartments.com Rental Listing & Floor Plan Scraper](docs/apartments-com-rental-listing-and-floor-plan-scraper.md) | Apartments.com | `name`, `address`, `priceMin`, `priceMax`, `priceCurrency` | [JSON](workflows/apartments-com-rental-listing-and-floor-plan-scraper.json) | [Watch](https://www.youtube.com/shorts/YvLah5jotOg) |
| 9 | [Booking.com Hotel Price & Amenity Search Scraper](docs/booking-com-hotel-price-and-amenity-search-scraper.md) | Booking.com | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` | [JSON](workflows/booking-com-hotel-price-and-amenity-search-scraper.json) | [Watch](https://www.youtube.com/shorts/jQWhZPI54SI) |
| 10 | [Complete Page Capture - Screenshot & PDF](docs/complete-page-capture-screenshot-and-pdf.md) | Complete | `startUrl`, `url`, `pageTitle`, `status`, `httpStatus` | [JSON](workflows/complete-page-capture-screenshot-and-pdf.json) |  |
| 11 | [Coursera Course & Specialization Catalog Scraper](docs/coursera-course-and-specialization-catalog-scraper.md) | Coursera | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` | [JSON](workflows/coursera-course-and-specialization-catalog-scraper.json) |  |
| 12 | [Crexi Commercial Property Listings & Pricing Extractor](docs/crexi-commercial-property-listings-and-pricing-extractor.md) | Crexi | `name`, `transaction_type`, `property_type`, `price`, `net_operating_income` | [JSON](workflows/crexi-commercial-property-listings-and-pricing-extractor.json) | [Watch](https://www.youtube.com/shorts/Zjhi7zCDPpU) |
| 13 | [Dailymotion Video Discovery by Topic & Channel](docs/dailymotion-video-discovery-by-topic-and-channel.md) | Dailymotion | `title`, `ownerUsername`, `views`, `likes`, `duration` | [JSON](workflows/dailymotion-video-discovery-by-topic-and-channel.json) |  |
| 14 | [Decrypt Crypto News Finder by Category & Keyword](docs/decrypt-crypto-news-finder-by-category-and-keyword.md) | Decrypt | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` | [JSON](workflows/decrypt-crypto-news-finder-by-category-and-keyword.json) | [Watch](https://www.youtube.com/shorts/9wMkmbVIg3U) |
| 15 | [DeviantArt Artwork Search, Gallery & Trending Feed](docs/deviantart-artwork-search-gallery-and-trending-feed.md) | DeviantArt | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` | [JSON](workflows/deviantart-artwork-search-gallery-and-trending-feed.json) |  |
| 16 | [Domain-Scoped Site Crawler for Markdown Datasets](docs/domain-scoped-site-crawler-for-markdown-datasets.md) | Domain-Scoped | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` | [JSON](workflows/domain-scoped-site-crawler-for-markdown-datasets.json) |  |
| 17 | [ESPN Scores, Standings, Teams & News by League](docs/espn-scores-standings-teams-and-news-by-league.md) | ESPN | `mode`, `sport`, `league`, `homeScore`, `awayScore` | [JSON](workflows/espn-scores-standings-teams-and-news-by-league.json) | [Watch](https://www.youtube.com/shorts/3l0-w6FeFis) |
| 18 | [Facebook Marketplace Listing & Price Extractor](docs/facebook-marketplace-listing-and-price-extractor.md) | Facebook Marketplace | `title`, `price`, `city`, `state`, `locationText` | [JSON](workflows/facebook-marketplace-listing-and-price-extractor.json) |  |
| 19 | [Fiverr Gig & Seller Sitemap Directory Scraper](docs/fiverr-gig-and-seller-sitemap-directory-scraper.md) | Fiverr | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` | [JSON](workflows/fiverr-gig-and-seller-sitemap-directory-scraper.json) | [Watch](https://www.youtube.com/shorts/JsVKl5TOvJE) |
| 20 | [Goodreads Book, Author & Listopia List Scraper](docs/goodreads-book-author-and-listopia-list-scraper.md) | Goodreads | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` | [JSON](workflows/goodreads-book-author-and-listopia-list-scraper.json) | [Watch](https://www.youtube.com/shorts/e5x8QW7iaI4) |
| 21 | [Google Flights Fare & Itinerary Filter Scraper](docs/google-flights-fare-and-itinerary-filter-scraper.md) | Google Flights | `price`, `airline`, `departureAirport`, `departureTime`, `arrivalAirport` | [JSON](workflows/google-flights-fare-and-itinerary-filter-scraper.json) | [Watch](https://www.youtube.com/shorts/ntNLhXTe4VE) |
| 22 | [Google Image Search Results & Metadata Scraper](docs/google-image-search-results-and-metadata-scraper.md) | Google Search | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` | [JSON](workflows/google-image-search-results-and-metadata-scraper.json) |  |
| 23 | [Google Maps Business Lead & Email Finder](docs/google-maps-business-lead-and-email-finder.md) | Google Maps | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` | [JSON](workflows/google-maps-business-lead-and-email-finder.json) | [Watch](https://www.youtube.com/shorts/ofD2844kDPQ) |
| 24 | [Google Maps Grid-Based Market Saturation Scanner](docs/google-maps-grid-based-market-saturation-scanner.md) | Google Maps | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` | [JSON](workflows/google-maps-grid-based-market-saturation-scanner.json) | [Watch](https://www.youtube.com/shorts/uom3-Fy_xFk) |
| 25 | [Google News Keyword & Full-Text Article Scraper](docs/google-news-keyword-and-full-text-article-scraper.md) | Google News | `title`, `source`, `domain`, `publishedAt`, `url` | [JSON](workflows/google-news-keyword-and-full-text-article-scraper.json) | [Watch](https://www.youtube.com/shorts/Bjy20zqqfI0) |
| 26 | [Google Scholar Paper & Citation Search Scraper](docs/google-scholar-paper-and-citation-search-scraper.md) | Google Scholar | `title`, `name`, `authors`, `year`, `publication` | [JSON](workflows/google-scholar-paper-and-citation-search-scraper.json) | [Watch](https://www.youtube.com/shorts/jtGItT4Ff78) |
| 27 | [Google Shopping Price Comparison & Deal Finder](docs/google-shopping-price-comparison-and-deal-finder.md) | Google Shopping | `title`, `price`, `merchant`, `rating`, `reviewCount` | [JSON](workflows/google-shopping-price-comparison-and-deal-finder.json) |  |
| 28 | [Google Trends Interest & Related Query Scraper](docs/google-trends-interest-and-related-query-scraper.md) | Google Trends | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` | [JSON](workflows/google-trends-interest-and-related-query-scraper.json) | [Watch](https://www.youtube.com/shorts/gDZBpA25UB8) |
| 29 | [Greenhouse ATS Job Board Lookup by Company](docs/greenhouse-ats-job-board-lookup-by-company.md) | Greenhouse | `title`, `companySlug`, `companyName`, `location`, `departments` | [JSON](workflows/greenhouse-ats-job-board-lookup-by-company.json) |  |
| 30 | [GulfTalent Job Listings Across 16 Middle East Markets](docs/gulftalent-job-listings-across-16-middle-east-markets.md) | GulfTalent | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [JSON](workflows/gulftalent-job-listings-across-16-middle-east-markets.json) |  |
| 31 | [Himalayas Remote Job Finder with Salary & Tech Stack](docs/himalayas-remote-job-finder-with-salary-and-tech-stack.md) | Himalayas | `title`, `company`, `salaryMin`, `salaryMax`, `salaryPeriod` | [JSON](workflows/himalayas-remote-job-finder-with-salary-and-tech-stack.json) | [Watch](https://www.youtube.com/shorts/OwuknGY8obI) |
| 32 | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | Indeed | `positionName`, `displayTitle`, `company`, `rating`, `salary` | [JSON](workflows/indeed-global-job-scraper-with-company-salary-reports.json) | [Watch](https://www.youtube.com/shorts/33f3pNEO6Oc) |
| 33 | [Lever Job Board Postings by Company Slug](docs/lever-job-board-postings-by-company-slug.md) | Lever | `title`, `companySlug`, `location`, `salaryText`, `createdAt` | [JSON](workflows/lever-job-board-postings-by-company-slug.json) | [Watch](https://www.youtube.com/shorts/Fj8lsPbASu0) |
| 34 | [Lowe's Price, Stock & Specification Scraper](docs/lowe-s-price-stock-and-specification-scraper.md) | Lowe's | `title`, `brand`, `price`, `originalPrice`, `rating` | [JSON](workflows/lowe-s-price-stock-and-specification-scraper.json) |  |
| 35 | [MLB Teams, Player Search & Season Schedule Lookup](docs/mlb-teams-player-search-and-season-schedule-lookup.md) | MLB | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` | [JSON](workflows/mlb-teams-player-search-and-season-schedule-lookup.json) | [Watch](https://www.youtube.com/shorts/4VOTofCYCmk) |
| 36 | [Multi-League Season Results & Team Lookup](docs/multi-league-season-results-and-team-lookup.md) | Multi-League | `homeTeam`, `awayTeam`, `homeScore`, `awayScore`, `matchDate` | [JSON](workflows/multi-league-season-results-and-team-lookup.json) | [Watch](https://www.youtube.com/shorts/-_kZpsDWfXw) |
| 37 | [NetEase Cloud Music Song, Chart & Playlist Scraper](docs/netease-cloud-music-song-chart-and-playlist-scraper.md) | NetEase Cloud Music | `name`, `artist`, `album`, `rankPosition`, `playlistName` | [JSON](workflows/netease-cloud-music-song-chart-and-playlist-scraper.json) | [Watch](https://www.youtube.com/shorts/k3LbS3Z4Eqc) |
| 38 | [New Jersey Business Registry Lookup & Name Checker](docs/new-jersey-business-registry-lookup-and-name-checker.md) | NJ business registry | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` | [JSON](workflows/new-jersey-business-registry-lookup-and-name-checker.json) | [Watch](https://www.youtube.com/shorts/tGV77V4rMqk) |
| 39 | [OP.GG League of Legends Tier List & Win Rate Tracker](docs/op-gg-league-of-legends-tier-list-and-win-rate-tracker.md) | OP.GG | `championName`, `tier`, `tierNumber`, `tierRank`, `rankChange` | [JSON](workflows/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json) |  |
| 40 | [Pexels Stock Media Scraper](docs/pexels-stock-media-scraper.md) | Pexels | `title`, `photographerName`, `width`, `height`, `orientation` | [JSON](workflows/pexels-stock-media-scraper.json) | [Watch](https://www.youtube.com/shorts/8eZdJt-fTS0) |
| 41 | [Pinterest Trending Topics & Shopping Category Scraper](docs/pinterest-trending-topics-and-shopping-category-scraper.md) | Pinterest | `term`, `title`, `name`, `region`, `rank` | [JSON](workflows/pinterest-trending-topics-and-shopping-category-scraper.json) | [Watch](https://www.youtube.com/shorts/14Wbs-96RPg) |
| 42 | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](docs/reddit-multi-mode-scraper-for-posts-comments-and-profiles.md) | Reddit | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` | [JSON](workflows/reddit-multi-mode-scraper-for-posts-comments-and-profiles.json) | [Watch](https://www.youtube.com/shorts/3TmxkUNaB0U) |
| 43 | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | Shopify | `title`, `price`, `compareAtPrice`, `available`, `vendor` | [JSON](workflows/shopify-store-catalog-and-pricing-extractor.json) | [Watch](https://www.youtube.com/shorts/398NV7q-K6w) |
| 44 | [Snapchat Topic Spotlight Feed & Content Tag Extractor](docs/snapchat-topic-spotlight-feed-and-content-tag-extractor.md) | Snapchat | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` | [JSON](workflows/snapchat-topic-spotlight-feed-and-content-tag-extractor.json) |  |
| 45 | [SofaScore Live Scores, Standings & Team Search Data](docs/sofascore-live-scores-standings-and-team-search-data.md) | SofaScore | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [JSON](workflows/sofascore-live-scores-standings-and-team-search-data.json) | [Watch](https://www.youtube.com/shorts/qMmkq9VlH8k) |
| 46 | [startup.jobs Category & Keyword Job Scraper](docs/startup-jobs-category-and-keyword-job-scraper.md) | startup.jobs | `title`, `company`, `location`, `salary`, `postedAt` | [JSON](workflows/startup-jobs-category-and-keyword-job-scraper.json) | [Watch](https://www.youtube.com/shorts/SOMB7J9-Iak) |
| 47 | [Steam Game Reviews & Playtime Extractor](docs/steam-game-reviews-and-playtime-extractor.md) | Steam | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` | [JSON](workflows/steam-game-reviews-and-playtime-extractor.json) | [Watch](https://www.youtube.com/shorts/SPN2mTIbS5M) |
| 48 | [StockTwits Ticker Sentiment & Trending Symbol Feed](docs/stocktwits-ticker-sentiment-and-trending-symbol-feed.md) | StockTwits | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` | [JSON](workflows/stocktwits-ticker-sentiment-and-trending-symbol-feed.json) |  |
| 49 | [Threads Public Post, Reply & Profile Data Extractor](docs/threads-public-post-reply-and-profile-data-extractor.md) | Threads | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` | [JSON](workflows/threads-public-post-reply-and-profile-data-extractor.json) | [Watch](https://www.youtube.com/shorts/VrUu5YRxyMo) |
| 50 | [TikTok Explore Feed Trending Post Scraper](docs/tiktok-explore-feed-trending-post-scraper.md) | TikTok | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` | [JSON](workflows/tiktok-explore-feed-trending-post-scraper.json) |  |
| 51 | [TikTok Hashtag Momentum & Top Creator Tracker](docs/tiktok-hashtag-momentum-and-top-creator-tracker.md) | TikTok | `rankIndex`, `hashtagName`, `publishCnt`, `vv` | [JSON](workflows/tiktok-hashtag-momentum-and-top-creator-tracker.json) | [Watch](https://www.youtube.com/shorts/C3buLaYtlGg) |
| 52 | [TikTok Keyword Search & Discovery Scraper](docs/tiktok-keyword-search-and-discovery-scraper.md) | TikTok | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` | [JSON](workflows/tiktok-keyword-search-and-discovery-scraper.json) |  |
| 53 | [TikTok Post & Slideshow Detail Scraper](docs/tiktok-post-and-slideshow-detail-scraper.md) | TikTok | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` | [JSON](workflows/tiktok-post-and-slideshow-detail-scraper.json) | [Watch](https://www.youtube.com/shorts/ec-4Qn_JBjI) |
| 54 | [TikTok Verified Mention Tracker](docs/tiktok-verified-mention-tracker.md) | TikTok | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` | [JSON](workflows/tiktok-verified-mention-tracker.json) | [Watch](https://www.youtube.com/shorts/06JYF6pVjgE) |
| 55 | [Unsplash Photo Search by Topic, Collection & Creator](docs/unsplash-photo-search-by-topic-collection-and-creator.md) | Unsplash | `title`, `photographerName`, `orientation`, `width`, `likes` | [JSON](workflows/unsplash-photo-search-by-topic-collection-and-creator.json) |  |
| 56 | [US Walkability, Transit & Bike Score Extractor](docs/us-walkability-transit-and-bike-score-extractor.md) | Walk Score | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` | [JSON](workflows/us-walkability-transit-and-bike-score-extractor.json) | [Watch](https://www.youtube.com/shorts/yCT9c3LRopU) |
| 57 | [Washington Trails Association Hike & Trip Report Finder](docs/washington-trails-association-hike-and-trip-report-finder.md) | Washington Trails Association | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` | [JSON](workflows/washington-trails-association-hike-and-trip-report-finder.json) | [Watch](https://www.youtube.com/shorts/0sgh1HcSZeM) |
| 58 | [We Work Remotely Job Listings & Salary Extractor](docs/we-work-remotely-job-listings-and-salary-extractor.md) | We Work Remotely | `title`, `company`, `category`, `salary`, `postedAt` | [JSON](workflows/we-work-remotely-job-listings-and-salary-extractor.json) | [Watch](https://www.youtube.com/shorts/aJWSYR7WvXE) |
| 59 | [Website Contact Page Email & Phone Crawler](docs/website-contact-page-email-and-phone-crawler.md) | Any website | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` | [JSON](workflows/website-contact-page-email-and-phone-crawler.json) | [Watch](https://www.youtube.com/shorts/MHdeuiVwMZA) |
| 60 | [Workday Careers Site Job Listings Extractor](docs/workday-careers-site-job-listings-extractor.md) | Workday | `title`, `tenant`, `location`, `postedOn` | [JSON](workflows/workday-careers-site-job-listings-extractor.json) | [Watch](https://www.youtube.com/shorts/cP29fxKOpvM) |
| 61 | [World Market Product Scraper](docs/world-market-product-scraper.md) | World Market | `title`, `price`, `originalPrice`, `saleBadge`, `rating` | [JSON](workflows/world-market-product-scraper.json) |  |
| 62 | [X Broadcast Viewer History & Replay Link Scraper](docs/x-broadcast-viewer-history-and-replay-link-scraper.md) | X | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` | [JSON](workflows/x-broadcast-viewer-history-and-replay-link-scraper.json) |  |
| 63 | [X Post, Reply & Profile Lookup by Link or ID](docs/x-post-reply-and-profile-lookup-by-link-or-id.md) | Twitter | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` | [JSON](workflows/x-post-reply-and-profile-lookup-by-link-or-id.json) |  |
| 64 | [YouTube Caption & Whisper AI Transcript Extractor](docs/youtube-caption-and-whisper-ai-transcript-extractor.md) | YouTube | `video_id`, `title`, `channel_name`, `publishedAt`, `transcript_language` | [JSON](workflows/youtube-caption-and-whisper-ai-transcript-extractor.json) |  |
| 65 | [YouTube Channel Video Catalog & Profile Scraper](docs/youtube-channel-video-catalog-and-profile-scraper.md) | YouTube | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` | [JSON](workflows/youtube-channel-video-catalog-and-profile-scraper.json) | [Watch](https://www.youtube.com/shorts/xDHs0bY3IkI) |
| 66 | [YouTube Community Tab Post & Poll Scraper](docs/youtube-community-tab-post-and-poll-scraper.md) | YouTube | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` | [JSON](workflows/youtube-community-tab-post-and-poll-scraper.json) |  |
| 67 | [YouTube Search Results & Entity Type Scraper](docs/youtube-search-results-and-entity-type-scraper.md) | YouTube | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` | [JSON](workflows/youtube-search-results-and-entity-type-scraper.json) |  |
| 68 | [YouTube Trending Feed Extractor by Category & Market](docs/youtube-trending-feed-extractor-by-category-and-market.md) | YouTube | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` | [JSON](workflows/youtube-trending-feed-extractor-by-category-and-market.json) |  |
| 69 | [YouTube Video Comment & Reply Thread Scraper](docs/youtube-video-comment-and-reply-thread-scraper.md) | YouTube | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` | [JSON](workflows/youtube-video-comment-and-reply-thread-scraper.json) |  |
| 70 | [YouTube Video Metadata & Chapter Extractor](docs/youtube-video-metadata-and-chapter-extractor.md) | YouTube | `url`, `title`, `viewCount`, `likeCount`, `commentCount` | [JSON](workflows/youtube-video-metadata-and-chapter-extractor.json) |  |
| 71 | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | Zillow | `address`, `price`, `soldPrice`, `beds`, `baths` | [JSON](workflows/zillow-for-sale-rent-and-sold-listing-extractor.json) | [Watch](https://www.youtube.com/shorts/bNjKOMdRlSY) |
| 72 | [Zillow Research County Home Value Trend Scraper](docs/zillow-research-county-home-value-trend-scraper.md) | Zillow | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` | [JSON](workflows/zillow-research-county-home-value-trend-scraper.json) | [Watch](https://www.youtube.com/shorts/ZHpo1ej5zvc) |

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
Use **Import from URL** with the raw GitHub link of the JSON file, or download the file and use **Import from file**. Both are in the workflow editor's **⋯** menu. Then select your Apify credential in **Run Apify Actor**.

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

- Agent skills (SKILL.md) for the same Actors: https://github.com/bolvein-firex/scraping-skills
- Short video breakdowns: https://www.youtube.com/@ScraperFinder
- Compare the tools for any website (output fields, price per 1,000 results, official API): https://scraperfinder.com
- Step-by-step tutorials (dev.to series "Free n8n scraping workflows"): https://dev.to/scraperfinder/series/46235
- Setup notes: [docs/setup-apify.md](docs/setup-apify.md), [docs/import.md](docs/import.md)

## Contributing

Missing a site? [Request a workflow](https://github.com/bolvein-firex/scraping-n8n-workflows/issues/new/choose). Questions go to [Discussions](https://github.com/bolvein-firex/scraping-n8n-workflows/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Guardrails

Public data only. Do not use these workflows for private, login-protected or paywalled data. Respect robots.txt, site terms and local law.

## License

MIT
