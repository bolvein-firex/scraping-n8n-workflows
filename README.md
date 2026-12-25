# Scraping n8n Workflows

A collection of free, runnable n8n workflows that pull public web data from Google Maps, Amazon, Shopify, Zillow, Indeed, TikTok, Reddit, Google Trends and 100 more sources through Apify Actors, then clean, dedupe and send the rows to Google Sheets or the next node.

**141 workflows** · 131 with a YouTube Short · last updated 2026-12-25 · MIT licence

Reviewed by n8n and listed in the official template gallery: [Amazon Multi-Domain Product Price & Detail Scraper](https://n8n.io/workflows/22594).

## Quick start

1. Pick a workflow below and copy its import link, for example `https://scraperfinder.com/n8n/amazon-multi-domain-product-price-and-detail-scraper.json` (every workflow with its link: https://scraperfinder.com/n8n/).
2. In n8n, open a new workflow, then **⋯ → Import from URL** (or **Import from file** with the downloaded JSON).
3. Create a **Query Auth** credential: name `token`, value your Apify API token ([where to find it](https://console.apify.com/settings/integrations)). Select it in the **Run Apify Actor** node.
4. Edit **Configure input** (city, keyword, URLs, limit) and click **Execute workflow**. The rows appear in **Rows ready**.
5. Optional: enable **Google Sheets (optional)**, pick your sheet, and keep the daily trigger on for a scheduled refresh.

**What the first run costs:** the workflow is free; the Actor bills your Apify account. Running the example as it ships (`maxItems` = 25) costs about $0.42 on Apify's free plan ($0.40 to start a run with 4 GB of memory + $0.00099 per row), plus the run's platform usage. Each Actor's Pricing tab has its current price.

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
| Google Maps search beyond 120 results | [Google Maps Grid-Based Market Saturation Scanner](docs/google-maps-grid-based-market-saturation-scanner.md) | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` |
| New Jersey business entity search | [New Jersey Business Registry Lookup & Name Checker](docs/new-jersey-business-registry-lookup-and-name-checker.md) | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` |
| Find emails and phone numbers from a list of websites | [Website Contact Page Email & Phone Crawler](docs/website-contact-page-email-and-phone-crawler.md) | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` |
| YouTube channel email finder | [YouTube Channel Contact Email Finder](docs/youtube-channel-contact-email-finder.md) | `handle`, `name`, `url`, `primaryEmail`, `emails` |

### E-commerce and price tracking

| Job | Workflow | Returns |
|---|---|---|
| AliExpress product search export | [AliExpress Multi-Region Search, Store & Review Scraper](docs/aliexpress-multi-region-search-store-and-review-scraper.md) | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` |
| Amazon books, audible, AbeBooks | [Amazon Books, Audible, AbeBooks & More Book Price Data](docs/amazon-books-intelligence-authors-series-and-kindle-deals.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| Amazon brand store page scraper | [Amazon Brand Store Page & Merchandising Crawler](docs/amazon-brand-store-page-and-merchandising-crawler.md) | `brand`, `pageName`, `asin`, `title`, `url` |
| Amazon deals grid | [Amazon Deals Grid Tracker by Category & Discount](docs/amazon-deals-grid-tracker-by-category-and-discount.md) | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` |
| Amazon price tracking | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | `title`, `asin`, `price`, `stars`, `reviewsCount` |
| Amazon wishlist scraper | [Amazon Wishlist & Registry Scraper](docs/amazon-wishlist-and-registry-scraper.md) | `title`, `accessClassification`, `asin`, `price`, `rating` |
| Bol.com & coolblue product price and stock scraper | [Bol.com & Coolblue Product Price and Stock Extractor](docs/bol-com-product-search-price-and-stock-extractor.md) | `source`, `title`, `price`, `listPrice`, `rating` |
| Facebook Marketplace scraper | [Facebook Marketplace Listing & Price Extractor](docs/facebook-marketplace-listing-and-price-extractor.md) | `title`, `price`, `city`, `state`, `locationText` |
| Fiverr gig scraper | [Fiverr Gig & Seller Sitemap Directory Scraper](docs/fiverr-gig-and-seller-sitemap-directory-scraper.md) | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` |
| Google Shopping price comparison | [Google Shopping & Multi-Source Price Comparison Scraper](docs/google-shopping-price-comparison-and-deal-finder.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| IKEA Multi-Country product catalog scraper | [IKEA Multi-Country Product Catalog Extractor](docs/ikea-multi-country-product-catalog-extractor.md) | `name`, `typeName`, `price`, `rating`, `ratingCount` |
| Lowe's, menards, toolstation | [Lowe's, Menards, Toolstation & OBI Home Improvement Prices](docs/lowe-s-price-stock-and-specification-scraper.md) | `source`, `title`, `price`, `originalPrice`, `rating` |
| Pinterest search demand | [Pinterest Search Demand & Keyword Insights](docs/pinterest-trending-topics-and-shopping-category-scraper.md) | `term`, `title`, `name`, `region`, `rank` |
| Shein homepage scraper | [Shein Homepage & Home Feed Scraper](docs/shein-homepage-featured-products-scraper.md) | `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` |
| Scrape a Shopify store's products and prices | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | `title`, `price`, `compareAtPrice`, `available`, `vendor` |
| Walmart, ross | [Walmart, Ross & Grocery Outlet Store Locator and Sellers](docs/walmart-store-finder-and-marketplace-seller-scraper.md) | `source`, `name`, `storeName`, `city`, `phone` |
| World Market product scraper | [World Market Product Scraper](docs/world-market-product-scraper.md) | `title`, `price`, `originalPrice`, `saleBadge`, `rating` |
| Yahoo auctions japan live scraper | [Yahoo Auctions Japan Live & Sold Auction Scraper](docs/yahoo-auctions-japan-keyword-and-category-price-scraper.md) | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` |

### Real estate

| Job | Workflow | Returns |
|---|---|---|
| Apartments.com, ApartmentFinder, zumper | [Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals](docs/apartments-com-rental-listing-and-floor-plan-scraper.md) | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` |
| Crexi commercial real estate, office | [Crexi Commercial Real Estate, Office & Coworking Listings](docs/crexi-commercial-property-listings-and-pricing-extractor.md) | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` |
| Property MENA listings | [Property Finder MENA Listings & Brokerage Contacts](docs/property-finder-mena-listings-and-agent-contact-extractor.md) | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` |
| Walk Score for a list of addresses | [US Walkability, Transit & Bike Score Extractor](docs/us-walkability-transit-and-bike-score-extractor.md) | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` |
| VivaReal brazil real estate listings | [VivaReal Brazil Real Estate Listings by City & Price](docs/vivareal-colombia-real-estate-listings-by-city-and-price.md) | `title`, `price`, `condoFee`, `area`, `totalArea` |
| Zillow county home value trends — ZHVI 6 | [Zillow County Home Value Trends — ZHVI 6 & 12-Month Change](docs/zillow-research-county-home-value-trend-scraper.md) | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` |
| Zillow distressed property | [Zillow Distressed Property Finder by City or ZIP](docs/zillow-distressed-property-finder-by-city-or-zip.md) | `url`, `address`, `city`, `state`, `price` |
| Zillow for-sale, rental and sold listings | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | `address`, `price`, `soldPrice`, `beds`, `baths` |
| Zillow upcoming open house | [Zillow Upcoming Open House Finder by City or ZIP](docs/zillow-upcoming-open-house-finder-by-city-or-zip.md) | `startDateTime`, `endDateTime`, `address`, `city`, `price` |

### Travel and short-term rentals

| Job | Workflow | Returns |
|---|---|---|
| Booking.com hotel prices for your dates | [Booking.com Hotel Search & Details Scraper](docs/booking-com-hotel-price-and-amenity-search-scraper.md) | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` |

### Jobs and salaries

| Job | Workflow | Returns |
|---|---|---|
| Indeed job scraper with salaries | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | `positionName`, `displayTitle`, `company`, `rating`, `salary` |

### Social media and trends

| Job | Workflow | Returns |
|---|---|---|
| DeviantArt artwork search, gallery | [DeviantArt Artwork Search, Gallery & Trending Feed](docs/deviantart-artwork-search-gallery-and-trending-feed.md) | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` |
| Export Google Trends data | [Google Trends Interest & Related Query Scraper](docs/google-trends-interest-and-related-query-scraper.md) | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` |
| Instagram posts and Reels data | [Instagram Posts & Reels Data Scraper](docs/instagram-posts-and-reels-data-scraper.md) | `status`, `post_url`, `username`, `like_count`, `comment_count` |
| Instagram profile scraper | [Instagram Profile Scraper - Bio & Posts](docs/instagram-profile-scraper-bio-and-posts.md) | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` |
| Instagram transcript scraper | [Instagram Transcript Scraper - Reels & Video](docs/instagram-transcript-scraper-reels-and-video.md) | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` |
| NetEase Cloud Music scraper | [NetEase Cloud Music Scraper: Songs, Charts & Comments](docs/netease-cloud-music-song-chart-and-playlist-scraper.md) | `name`, `artist`, `album`, `rankPosition`, `playlistName` |
| Pexels stock media scraper | [Pexels Stock Media Scraper](docs/pexels-stock-media-scraper.md) | `title`, `photographerName`, `width`, `height`, `orientation` |
| Reddit posts and comments scraper | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](docs/reddit-multi-mode-scraper-for-posts-comments-and-profiles.md) | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` |
| Snapchat discover publisher show scraper | [Snapchat Discover Publisher Show Extractor](docs/snapchat-discover-publisher-show-extractor.md) | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` |
| Snapchat topic spotlight feed scraper | [Snapchat Topic Spotlight Feed & Content Tag Extractor](docs/snapchat-topic-spotlight-feed-and-content-tag-extractor.md) | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` |
| StockTwits & xueqiu stock sentiment and trending tickers | [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](docs/stocktwits-ticker-sentiment-and-trending-symbol-feed.md) | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` |
| Threads public post, reply scraper | [Threads Public Post, Reply & Profile Data Extractor](docs/threads-public-post-reply-and-profile-data-extractor.md) | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` |
| TikTok DSA ads transparency library scraper | [TikTok DSA Ads Transparency Library Scraper](docs/tiktok-dsa-ads-transparency-library-scraper.md) | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` |
| TikTok explore feed trending post scraper | [TikTok Explore Feed Trending Post Scraper](docs/tiktok-explore-feed-trending-post-scraper.md) | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` |
| TikTok trending hashtags | [TikTok Hashtag Momentum & Top Creator Tracker](docs/tiktok-hashtag-momentum-and-top-creator-tracker.md) | `rankIndex`, `hashtagName`, `publishCnt`, `vv` |
| TikTok keyword discovery — videos, photos, hashtags | [TikTok Keyword Discovery — Videos, Photos, Hashtags & Creators](docs/tiktok-keyword-search-and-discovery-scraper.md) | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok post scraper | [TikTok Post & Slideshow Detail Scraper](docs/tiktok-post-and-slideshow-detail-scraper.md) | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok verified mention | [TikTok Verified Mention Tracker](docs/tiktok-verified-mention-tracker.md) | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` |
| Twitch live stream, channel scraper | [Twitch Live Stream, Channel & VOD Metadata Extractor](docs/twitch-live-stream-channel-and-vod-metadata-extractor.md) | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` |
| Username search | [Username Search & Cross-Platform Identity Resolution](docs/username-search-and-cross-platform-identity-resolution.md) | `username`, `foundCount`, `verifiedCount`, `checkedCount` |
| Video discovery | [Video Discovery: Dailymotion, TED, Vimeo, YouTube & More](docs/dailymotion-video-discovery-by-topic-and-channel.md) | `source`, `title`, `ownerUsername`, `views`, `likes` |
| X broadcast viewer history scraper | [X Broadcast Viewer History & Replay Link Scraper](docs/x-broadcast-viewer-history-and-replay-link-scraper.md) | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` |
| X post, reply | [X Post, Reply & Engaged Audience Lookup by Link or ID](docs/x-post-reply-and-profile-lookup-by-link-or-id.md) | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` |
| YouTube caption scraper | [YouTube Caption & Whisper AI Transcript Extractor](docs/youtube-caption-and-whisper-ai-transcript-extractor.md) | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |
| YouTube channel video catalog scraper | [YouTube Channel Video Catalog & Profile Scraper](docs/youtube-channel-video-catalog-and-profile-scraper.md) | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` |
| YouTube community posts, polls scraper | [YouTube Community Posts, Polls & Comments Scraper](docs/youtube-community-tab-post-and-poll-scraper.md) | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` |
| YouTube search results scraper | [YouTube Search Results & Entity Type Scraper](docs/youtube-search-results-and-entity-type-scraper.md) | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` |
| YouTube trending feed scraper | [YouTube Trending Feed Extractor by Category & Market](docs/youtube-trending-feed-extractor-by-category-and-market.md) | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` |
| YouTube video comment scraper | [YouTube Video Comment & Reply Thread Scraper](docs/youtube-video-comment-and-reply-thread-scraper.md) | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` |
| YouTube video metadata scraper | [YouTube Video Metadata & Chapter Extractor](docs/youtube-video-metadata-and-chapter-extractor.md) | `url`, `title`, `viewCount`, `likeCount`, `commentCount` |

### Reviews

| Job | Workflow | Returns |
|---|---|---|
| Amazon review scraper | [Amazon Customer Review & Rating Summary Scraper](docs/amazon-customer-review-and-rating-summary-scraper.md) | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |
| Amazon reviews across marketplaces | [Amazon Review Aggregates & Extended History Scraper](docs/amazon-review-aggregates-and-extended-history-scraper.md) | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |
| Google workspace marketplace app review scraper | [Google Workspace Marketplace App Review Extractor](docs/google-workspace-marketplace-app-review-extractor-by-app-id.md) | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` |
| IMDb search, charts, reviews scraper | [IMDb Search, Charts, Reviews & Episodes Scraper](docs/imdb-top-charts-and-advanced-title-search.md) | `title`, `year`, `rating`, `ratingCount`, `authorRating` |
| RateMDs, healthgrades | [RateMDs, Healthgrades & Therapist Directory Review Finder](docs/ratemds-patient-review-and-practice-finder.md) | `source`, `name`, `providerName`, `rating`, `reviewCount` |
| Steam game reviews scraper | [Steam Game Reviews & Playtime Extractor](docs/steam-game-reviews-and-playtime-extractor.md) | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` |
| Yelp business profiles scraper | [Yelp Business Profiles & Review History Extractor](docs/yelp-business-search-and-review-scraper.md) | `name`, `rating`, `reviewCount`, `price`, `phone` |
| Zlaté stránky slovak business | [Zlaté stránky Slovak Business & Review Finder](docs/zlate-stranky-slovak-business-and-review-finder.md) | `name`, `categories`, `phone`, `rating`, `reviewCount` |

### Other public data

| Job | Workflow | Returns |
|---|---|---|
| Airline mileage chart redemption rate scraper | [Airline Mileage Chart Redemption Rate Scraper](docs/airline-mileage-chart-redemption-rate-scraper.md) | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` |
| Any news site article scraper | [Any News Site Article Extractor: Slashdot, Dezeen & More](docs/any-news-site-article-extractor.md) | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` |
| Arbeitnow global job board scraper | [Arbeitnow Global Job Board Extractor](docs/arbeitnow-global-job-board-extractor.md) | `title`, `company`, `location`, `remote`, `jobTypes` |
| AutoScout24 car search across 9 european markets | [AutoScout24 Car Search Across 9 European Markets](docs/autoscout24-car-search-across-9-european-markets.md) | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` |
| Bulk email deliverability | [Bulk Email Deliverability & SMTP Verification](docs/bulk-email-deliverability-and-smtp-verification.md) | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` |
| ChatGPT search answer | [ChatGPT Search Answer & Citation Tracker](docs/chatgpt-search-answer-and-citation-tracker.md) | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` |
| Company intent scorer | [Company Intent Scorer: Hiring, Funding & News Signals](docs/company-intent-scorer-hiring-funding-and-news-signals.md) | `companyName`, `domain`, `grade`, `score`, `priorityFlag` |
| Coursera course scraper | [Coursera Course & Specialization Catalog Scraper](docs/coursera-course-and-specialization-catalog-scraper.md) | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` |
| CruiseMapper sailing search | [CruiseMapper Sailing Search by Destination & Date](docs/cruisemapper-sailing-search-by-destination-and-date.md) | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` |
| Crunchbase news scraper | [Crunchbase News & Funding Coverage Scraper](docs/crunchbase-news-and-funding-coverage-scraper.md) | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` |
| Crypto news | [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](docs/decrypt-crypto-news-finder-by-category-and-keyword.md) | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` |
| DexScreener, GeckoTerminal | [DexScreener, GeckoTerminal & Birdeye DEX Token Tracker](docs/dexscreener-token-pair-and-boosted-token-scraper.md) | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` |
| ESPN scores | [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](docs/espn-scores-standings-teams-and-news-by-league.md) | `source`, `mode`, `sport`, `homeScore`, `awayScore` |
| EURES, jobindex | [EURES, Jobindex & Werk.nl European Job Vacancies](docs/eures-cross-border-job-search-and-vacancy-lookup.md) | `source`, `title`, `employerName`, `countries`, `salaryText` |
| Expedia hotel rate | [Expedia Hotel Rate & Guest Rating Finder](docs/expedia-hotel-rate-and-guest-rating-finder.md) | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` |
| Freelancer rates | [Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour](docs/malt-freelancer-skill-and-rate-finder.md) | `source`, `name`, `headline`, `avgRating`, `reviewCount` |
| GitLab careers job listings scraper | [GitLab Careers Job Listings & Company Profile Extractor](docs/gitlab-careers-job-listings-and-company-profile-extractor.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Global B2B supplier | [Global B2B Supplier Finder: Kompass, TradeKey & IQS](docs/global-b2b-supplier-finder-by-product-and-country.md) | `source`, `companyName`, `phone`, `email`, `price` |
| Global hospitality job | [Global Hospitality Job Finder: Hcareers, Poached & More](docs/hcareers-hotel-and-restaurant-job-finder-by-category.md) | `source`, `title`, `employer`, `location`, `category` |
| Goodreads, hardcover | [Goodreads, Hardcover & Open Library Book and Author Data](docs/goodreads-book-author-and-listopia-list-scraper.md) | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` |
| Google Flights fares | [Google Flights Fares with Airline Seat Map & Pitch Data](docs/google-flights-fare-and-itinerary-filter-scraper.md) | `source`, `price`, `airline`, `airlineName`, `pitch` |
| Google fonts library metadata scraper | [Google Fonts Library Metadata Extractor](docs/google-fonts-library-metadata-extractor.md) | `family`, `category`, `isVariable`, `weights`, `subsets` |
| Google image Search results scraper | [Google Image Search Results & Metadata Scraper](docs/google-image-search-results-and-metadata-scraper.md) | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |
| Google Maps geocoder | [Google Maps Geocoder with Postal Code & Census FIPS Lookup](docs/google-maps-address-and-coordinate-geocoding-lookup.md) | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` |
| Google Maps restaurant menu scraper | [Google Maps Restaurant Menu & Price Scraper](docs/google-maps-restaurant-menu-and-popular-dish-extractor.md) | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` |
| Google News keyword scraper | [Google News Keyword & Full-Text Article Scraper](docs/google-news-keyword-and-full-text-article-scraper.md) | `title`, `source`, `domain`, `publishedAt`, `url` |
| Google Scholar paper scraper | [Google Scholar Paper & Citation Search Scraper](docs/google-scholar-paper-and-citation-search-scraper.md) | `title`, `name`, `authors`, `year`, `publication` |
| Google status history | [Google Status History: Search, Cloud & Workspace Incidents](docs/google-status-history-search-cloud-and-workspace-incidents.md) | `source`, `title`, `begin`, `durationText`, `statusImpact` |
| Google translate bulk | [Google Translate Bulk: Text, Dataset & Language Detection](docs/google-translate-bulk-text-dataset-and-language-detection.md) | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` |
| Greenhouse & ATS job board scraper | [Greenhouse & ATS Job Board Scraper: Open Roles by Company](docs/greenhouse-ats-job-board-lookup-by-company.md) | `source`, `title`, `companySlug`, `companyName`, `location` |
| GulfTalent jobs | [GulfTalent Jobs & Salary Benchmarks](docs/gulftalent-job-listings-across-16-middle-east-markets.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Handshake campus jobs scraper | [Handshake Campus Jobs & Employer Showcase Extractor](docs/handshake-campus-jobs-and-employer-showcase-extractor.md) | `title`, `company`, `location`, `salary`, `postedDate` |
| Himalayas, Arc.dev | [Himalayas, Arc.dev & More Remote Tech Jobs with Salaries](docs/himalayas-remote-job-finder-with-salary-and-tech-stack.md) | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` |
| Hiring.cafe job listings scraper | [Hiring.cafe Job Listings & Salary Filter Scraper](docs/hiring-cafe-job-listings-and-salary-filter-scraper.md) | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` |
| ImportYeti US importer | [ImportYeti US Importer & Global Supplier Search](docs/importyeti-us-importer-and-global-supplier-search.md) | `companyName`, `dataset`, `country`, `address`, `totalShipments` |
| Jobicy remote tech scraper | [Jobicy Remote Tech and IT Jobs Scraper](docs/jobicy-remote-tech-and-it-jobs-scraper.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Kiwi.com flight fares scraper | [Kiwi.com Flight Fares & Popular Routes Scraper](docs/kiwi-com-flight-fares-and-popular-routes-scraper.md) | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` |
| Lever job board — global scraper | [Lever Job Board Scraper — Global & EU Boards](docs/lever-job-board-postings-by-company-slug.md) | `title`, `companySlug`, `location`, `salaryText`, `createdAt` |
| MLB stats, statcast scraper | [MLB Stats, Statcast & FanGraphs Leaderboard Scraper](docs/official-mlb-team-schedule-and-stat-line-scraper.md) | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` |
| MLB teams, player search | [MLB Teams, Player Search & Season Schedule Lookup](docs/mlb-teams-player-search-and-season-schedule-lookup.md) | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` |
| Multi-League sports results, rankings | [Multi-League Sports Results, Rankings & Odds Lookup](docs/multi-league-season-results-and-team-lookup.md) | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| NCAA stats | [NCAA Stats & Scores: Leaderboards, Polls & Standings](docs/ncaa-stats-and-scores-leaderboards-polls-and-standings.md) | `value`, `title`, `rank`, `playerName`, `hasBoxscore` |
| OP.GG LoL tier list, riot champions | [OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats](docs/op-gg-league-of-legends-tier-list-and-win-rate-tracker.md) | `source`, `championName`, `tier`, `tierNumber`, `tierRank` |
| Our world in data chart scraper | [Our World in Data Chart & Article Extractor](docs/our-world-in-data-chart-and-article-extractor.md) | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` |
| PriceCharting collector value guide | [PriceCharting Collector Value Guide: Games, Cards & Comics](docs/pricecharting-game-value-guide-loose-cib-and-graded.md) | `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` |
| PSA, NGC, CGC | [PSA, NGC, CGC & PMG Graded Collectible Population Lookup](docs/psa-card-grade-population-lookup.md) | `subject`, `cardNumber`, `variety`, `setName`, `setYear` |
| RemoteOK job board tag | [RemoteOK Job Board Tag & Region Filter Tool](docs/remoteok-job-board-tag-and-region-filter-tool.md) | `company`, `location`, `salaryMin`, `salaryMax`, `tags` |
| Remotive, RemoteOK | [Remotive, RemoteOK & WWR Remote Job Finder](docs/remotive-remote-job-listings-extractor.md) | `title`, `source`, `companyName`, `category`, `salary` |
| Seek.com.au job search | [Seek.com.au Job Search with Salary & Work-Type Filters](docs/seek-com-au-job-search-with-salary-and-work-type-filters.md) | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` |
| SimplyHired job search | [SimplyHired Job Search & Salary Parser](docs/simplyhired-job-search-and-salary-parser.md) | `title`, `company`, `salary`, `salaryMin`, `salaryMax` |
| Skiplagged route fare | [Skiplagged Route Fare & Booking Provider Finder](docs/skiplagged-route-fare-and-booking-provider-finder.md) | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` |
| SofaScore live scores, standings | [SofaScore Live Scores, Standings & Match Data](docs/sofascore-live-scores-standings-and-team-search-data.md) | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| startup.jobs category scraper | [startup.jobs Category & Keyword Job Scraper](docs/startup-jobs-category-and-keyword-job-scraper.md) | `title`, `company`, `location`, `salary`, `postedAt` |
| The conversation academic article | [The Conversation Academic Article Finder](docs/the-conversation-academic-article-finder.md) | `title`, `authors`, `publishedAt`, `section`, `articleUrl` |
| Thumbtack pro vetting scraper | [Thumbtack Pro Vetting & Hire Signal Scraper](docs/thumbtack-pro-vetting-and-hire-signal-scraper.md) | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` |
| Trading economics, FRED | [Trading Economics, FRED & Scrap Metal Price Data](docs/trading-economics-market-indicator-and-calendar-scraper.md) | `source`, `name`, `indicatorName`, `metalName`, `priceValue` |
| Traveloka indonesia lodging | [Traveloka Indonesia Lodging & Xperience Articles](docs/traveloka-indonesia-lodging-and-xperience-articles.md) | `name`, `title`, `starRating`, `userRating`, `numReviews` |
| Trip.com hotel search | [Trip.com Hotel Search & Nightly Price Finder](docs/trip-com-hotel-search-and-nightly-price-finder.md) | `name`, `address`, `starRating`, `rating`, `pricePerNight` |
| TripAdvisor hotel, restaurant | [TripAdvisor Hotel, Restaurant & Attraction Finder](docs/tripadvisor-hotel-restaurant-and-attraction-finder.md) | `name`, `title`, `rating`, `reviewCount`, `ranking` |
| Unsplash photo search | [Unsplash Photo Search by Topic, Collection & Creator](docs/unsplash-photo-search-by-topic-collection-and-creator.md) | `title`, `photographerName`, `orientation`, `width`, `likes` |
| US gas price | [US Gas Price Tracker by State & Metro](docs/us-gas-price-tracker-by-state-and-metro.md) | `scope`, `state`, `metro`, `regular`, `priceDate` |
| USAJOBS federal vacancy | [USAJOBS Federal Vacancy & Pay Grade Finder](docs/usajobs-federal-vacancy-and-pay-grade-finder.md) | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` |
| Vinted, poshmark, depop | [Vinted, Poshmark, Depop & Mercari Resale Listings](docs/vinted-secondhand-listings-closets-and-seller-feedback.md) | `source`, `title`, `price`, `priceAmount`, `priceCurrency` |
| Vrbo destination rental listings scraper | [Vrbo Destination Rental Listings Extractor](docs/vrbo-destination-rental-listings-extractor.md) | see the Actor page |
| Wallapop listings | [Wallapop Listings by Keyword, Item & Seller](docs/wallapop-listings-by-keyword-item-and-seller.md) | `title`, `price`, `condition`, `city`, `views` |
| We Work Remotely job listings scraper | [We Work Remotely Job Listings & Salary Extractor](docs/we-work-remotely-job-listings-and-salary-extractor.md) | `title`, `company`, `category`, `salary`, `postedAt` |
| Website to markdown scraper | [Website Crawler to Markdown with SEO Metadata & Tech Stack](docs/domain-scoped-site-crawler-for-markdown-datasets.md) | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |
| Workday careers site job listings scraper | [Workday Careers Site Job Listings Extractor](docs/workday-careers-site-job-listings-extractor.md) | `title`, `tenant`, `location`, `postedOn` |
| WTA washington trails, hike details | [WTA Washington Trails, Hike Details & Trip Reports](docs/washington-trails-association-hike-and-trip-report-finder.md) | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` |
| Yelp business profile, hours scraper | [Yelp Business Profile, Hours & Menu Extractor](docs/yelp-business-profile-hours-and-menu-extractor.md) | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` |

## All workflows

Output fields are the Actor's own column names, read from its dataset schema at publish time.

| # | Workflow | Platform | Output fields | File | Short |
|---|---|---|---|---|---|
| 1 | [Airline Mileage Chart Redemption Rate Scraper](docs/airline-mileage-chart-redemption-rate-scraper.md) | Airline | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` | [JSON](workflows/airline-mileage-chart-redemption-rate-scraper.json) | [Watch](https://www.youtube.com/shorts/1cUBzvvUkNk) |
| 2 | [AliExpress Multi-Region Search, Store & Review Scraper](docs/aliexpress-multi-region-search-store-and-review-scraper.md) | AliExpress | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` | [JSON](workflows/aliexpress-multi-region-search-store-and-review-scraper.json) | [Watch](https://www.youtube.com/shorts/lY2MQAk6oJA) |
| 3 | [Amazon Books, Audible, AbeBooks & More Book Price Data](docs/amazon-books-intelligence-authors-series-and-kindle-deals.md) | Amazon | `source`, `title`, `price`, `rating`, `reviewCount` | [JSON](workflows/amazon-books-intelligence-authors-series-and-kindle-deals.json) | [Watch](https://www.youtube.com/shorts/C_0mHUTCklU) |
| 4 | [Amazon Brand Store Page & Merchandising Crawler](docs/amazon-brand-store-page-and-merchandising-crawler.md) | Amazon | `brand`, `pageName`, `asin`, `title`, `url` | [JSON](workflows/amazon-brand-store-page-and-merchandising-crawler.json) | [Watch](https://www.youtube.com/shorts/aWrQO_A4nck) |
| 5 | [Amazon Customer Review & Rating Summary Scraper](docs/amazon-customer-review-and-rating-summary-scraper.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [JSON](workflows/amazon-customer-review-and-rating-summary-scraper.json) | [Watch](https://www.youtube.com/shorts/WhVOks5q4MU) |
| 6 | [Amazon Deals Grid Tracker by Category & Discount](docs/amazon-deals-grid-tracker-by-category-and-discount.md) | Amazon | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` | [JSON](workflows/amazon-deals-grid-tracker-by-category-and-discount.json) | [Watch](https://www.youtube.com/shorts/rbaQJ__OtNg) |
| 7 | [Amazon Multi-Domain Product Price & Detail Scraper](docs/amazon-multi-domain-product-price-and-detail-scraper.md) | Amazon | `title`, `asin`, `price`, `stars`, `reviewsCount` | [JSON](workflows/amazon-multi-domain-product-price-and-detail-scraper.json) | [Watch](https://www.youtube.com/shorts/SqsDoB0jyD8) |
| 8 | [Amazon Review Aggregates & Extended History Scraper](docs/amazon-review-aggregates-and-extended-history-scraper.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [JSON](workflows/amazon-review-aggregates-and-extended-history-scraper.json) |  |
| 9 | [Amazon Wishlist & Registry Scraper](docs/amazon-wishlist-and-registry-scraper.md) | Amazon | `title`, `accessClassification`, `asin`, `price`, `rating` | [JSON](workflows/amazon-wishlist-and-registry-scraper.json) | [Watch](https://www.youtube.com/shorts/iUm8vtUsx-4) |
| 10 | [Any News Site Article Extractor: Slashdot, Dezeen & More](docs/any-news-site-article-extractor.md) | Any | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` | [JSON](workflows/any-news-site-article-extractor.json) | [Watch](https://www.youtube.com/shorts/FZq-57jyLMk) |
| 11 | [Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals](docs/apartments-com-rental-listing-and-floor-plan-scraper.md) | Apartments.com | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` | [JSON](workflows/apartments-com-rental-listing-and-floor-plan-scraper.json) | [Watch](https://www.youtube.com/shorts/YvLah5jotOg) |
| 12 | [Arbeitnow Global Job Board Extractor](docs/arbeitnow-global-job-board-extractor.md) | Arbeitnow | `title`, `company`, `location`, `remote`, `jobTypes` | [JSON](workflows/arbeitnow-global-job-board-extractor.json) | [Watch](https://www.youtube.com/shorts/PzTPHQU9U8g) |
| 13 | [AutoScout24 Car Search Across 9 European Markets](docs/autoscout24-car-search-across-9-european-markets.md) | AutoScout24 | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` | [JSON](workflows/autoscout24-car-search-across-9-european-markets.json) | [Watch](https://www.youtube.com/shorts/1r36QCIaT5w) |
| 14 | [Bol.com & Coolblue Product Price and Stock Extractor](docs/bol-com-product-search-price-and-stock-extractor.md) | Bol.com | `source`, `title`, `price`, `listPrice`, `rating` | [JSON](workflows/bol-com-product-search-price-and-stock-extractor.json) | [Watch](https://www.youtube.com/shorts/WJTdGkArWLY) |
| 15 | [Booking.com Hotel Search & Details Scraper](docs/booking-com-hotel-price-and-amenity-search-scraper.md) | Booking.com | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` | [JSON](workflows/booking-com-hotel-price-and-amenity-search-scraper.json) | [Watch](https://www.youtube.com/shorts/jQWhZPI54SI) |
| 16 | [Bulk Email Deliverability & SMTP Verification](docs/bulk-email-deliverability-and-smtp-verification.md) | Bulk | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` | [JSON](workflows/bulk-email-deliverability-and-smtp-verification.json) | [Watch](https://www.youtube.com/shorts/1JEKtYkrUQY) |
| 17 | [ChatGPT Search Answer & Citation Tracker](docs/chatgpt-search-answer-and-citation-tracker.md) | ChatGPT | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` | [JSON](workflows/chatgpt-search-answer-and-citation-tracker.json) | [Watch](https://www.youtube.com/shorts/iaan2PmjlVg) |
| 18 | [Company Intent Scorer: Hiring, Funding & News Signals](docs/company-intent-scorer-hiring-funding-and-news-signals.md) | Company | `companyName`, `domain`, `grade`, `score`, `priorityFlag` | [JSON](workflows/company-intent-scorer-hiring-funding-and-news-signals.json) | [Watch](https://www.youtube.com/shorts/ToA7X4D2VeM) |
| 19 | [Coursera Course & Specialization Catalog Scraper](docs/coursera-course-and-specialization-catalog-scraper.md) | Coursera | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` | [JSON](workflows/coursera-course-and-specialization-catalog-scraper.json) | [Watch](https://www.youtube.com/shorts/cgWw3sAeIOI) |
| 20 | [Crexi Commercial Real Estate, Office & Coworking Listings](docs/crexi-commercial-property-listings-and-pricing-extractor.md) | Crexi | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` | [JSON](workflows/crexi-commercial-property-listings-and-pricing-extractor.json) | [Watch](https://www.youtube.com/shorts/Zjhi7zCDPpU) |
| 21 | [CruiseMapper Sailing Search by Destination & Date](docs/cruisemapper-sailing-search-by-destination-and-date.md) | CruiseMapper | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` | [JSON](workflows/cruisemapper-sailing-search-by-destination-and-date.json) | [Watch](https://www.youtube.com/shorts/0AYPItXppgI) |
| 22 | [Crunchbase News & Funding Coverage Scraper](docs/crunchbase-news-and-funding-coverage-scraper.md) | Crunchbase | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` | [JSON](workflows/crunchbase-news-and-funding-coverage-scraper.json) | [Watch](https://www.youtube.com/shorts/lNlGkZZO5Rs) |
| 23 | [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](docs/decrypt-crypto-news-finder-by-category-and-keyword.md) | Crypto | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` | [JSON](workflows/decrypt-crypto-news-finder-by-category-and-keyword.json) | [Watch](https://www.youtube.com/shorts/9wMkmbVIg3U) |
| 24 | [DeviantArt Artwork Search, Gallery & Trending Feed](docs/deviantart-artwork-search-gallery-and-trending-feed.md) | DeviantArt | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` | [JSON](workflows/deviantart-artwork-search-gallery-and-trending-feed.json) | [Watch](https://www.youtube.com/shorts/PWCUtkVE180) |
| 25 | [DexScreener, GeckoTerminal & Birdeye DEX Token Tracker](docs/dexscreener-token-pair-and-boosted-token-scraper.md) | DexScreener | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` | [JSON](workflows/dexscreener-token-pair-and-boosted-token-scraper.json) | [Watch](https://www.youtube.com/shorts/ZnW67ncXJLQ) |
| 26 | [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](docs/espn-scores-standings-teams-and-news-by-league.md) | ESPN | `source`, `mode`, `sport`, `homeScore`, `awayScore` | [JSON](workflows/espn-scores-standings-teams-and-news-by-league.json) | [Watch](https://www.youtube.com/shorts/3l0-w6FeFis) |
| 27 | [EURES, Jobindex & Werk.nl European Job Vacancies](docs/eures-cross-border-job-search-and-vacancy-lookup.md) | EURES, | `source`, `title`, `employerName`, `countries`, `salaryText` | [JSON](workflows/eures-cross-border-job-search-and-vacancy-lookup.json) | [Watch](https://www.youtube.com/shorts/s-50u5Ehi1A) |
| 28 | [Expedia Hotel Rate & Guest Rating Finder](docs/expedia-hotel-rate-and-guest-rating-finder.md) | Expedia | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` | [JSON](workflows/expedia-hotel-rate-and-guest-rating-finder.json) | [Watch](https://www.youtube.com/shorts/SR9749Rg_YE) |
| 29 | [Facebook Marketplace Listing & Price Extractor](docs/facebook-marketplace-listing-and-price-extractor.md) | Facebook Marketplace | `title`, `price`, `city`, `state`, `locationText` | [JSON](workflows/facebook-marketplace-listing-and-price-extractor.json) |  |
| 30 | [Fiverr Gig & Seller Sitemap Directory Scraper](docs/fiverr-gig-and-seller-sitemap-directory-scraper.md) | Fiverr | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` | [JSON](workflows/fiverr-gig-and-seller-sitemap-directory-scraper.json) | [Watch](https://www.youtube.com/shorts/JsVKl5TOvJE) |
| 31 | [Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour](docs/malt-freelancer-skill-and-rate-finder.md) | Freelancer | `source`, `name`, `headline`, `avgRating`, `reviewCount` | [JSON](workflows/malt-freelancer-skill-and-rate-finder.json) | [Watch](https://www.youtube.com/shorts/jCNSmoFHv4s) |
| 32 | [GitLab Careers Job Listings & Company Profile Extractor](docs/gitlab-careers-job-listings-and-company-profile-extractor.md) | GitLab | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [JSON](workflows/gitlab-careers-job-listings-and-company-profile-extractor.json) | [Watch](https://www.youtube.com/shorts/quwZz-RlL0I) |
| 33 | [Global B2B Supplier Finder: Kompass, TradeKey & IQS](docs/global-b2b-supplier-finder-by-product-and-country.md) | Global | `source`, `companyName`, `phone`, `email`, `price` | [JSON](workflows/global-b2b-supplier-finder-by-product-and-country.json) | [Watch](https://www.youtube.com/shorts/DtERq3LcfPg) |
| 34 | [Global Hospitality Job Finder: Hcareers, Poached & More](docs/hcareers-hotel-and-restaurant-job-finder-by-category.md) | Hcareers | `source`, `title`, `employer`, `location`, `category` | [JSON](workflows/hcareers-hotel-and-restaurant-job-finder-by-category.json) | [Watch](https://www.youtube.com/shorts/EHgzKl4Rzzw) |
| 35 | [Goodreads, Hardcover & Open Library Book and Author Data](docs/goodreads-book-author-and-listopia-list-scraper.md) | Goodreads | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` | [JSON](workflows/goodreads-book-author-and-listopia-list-scraper.json) | [Watch](https://www.youtube.com/shorts/e5x8QW7iaI4) |
| 36 | [Google Flights Fares with Airline Seat Map & Pitch Data](docs/google-flights-fare-and-itinerary-filter-scraper.md) | Google Flights | `source`, `price`, `airline`, `airlineName`, `pitch` | [JSON](workflows/google-flights-fare-and-itinerary-filter-scraper.json) | [Watch](https://www.youtube.com/shorts/ntNLhXTe4VE) |
| 37 | [Google Fonts Library Metadata Extractor](docs/google-fonts-library-metadata-extractor.md) | Google | `family`, `category`, `isVariable`, `weights`, `subsets` | [JSON](workflows/google-fonts-library-metadata-extractor.json) | [Watch](https://www.youtube.com/shorts/tM3zUR3niAc) |
| 38 | [Google Image Search Results & Metadata Scraper](docs/google-image-search-results-and-metadata-scraper.md) | Google Search | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` | [JSON](workflows/google-image-search-results-and-metadata-scraper.json) |  |
| 39 | [Google Maps Geocoder with Postal Code & Census FIPS Lookup](docs/google-maps-address-and-coordinate-geocoding-lookup.md) | Google Maps | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` | [JSON](workflows/google-maps-address-and-coordinate-geocoding-lookup.json) | [Watch](https://www.youtube.com/shorts/-0lOqfJ73XA) |
| 40 | [Google Maps Grid-Based Market Saturation Scanner](docs/google-maps-grid-based-market-saturation-scanner.md) | Google Maps | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` | [JSON](workflows/google-maps-grid-based-market-saturation-scanner.json) | [Watch](https://www.youtube.com/shorts/uom3-Fy_xFk) |
| 41 | [Google Maps Restaurant Menu & Price Scraper](docs/google-maps-restaurant-menu-and-popular-dish-extractor.md) | Google Maps | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` | [JSON](workflows/google-maps-restaurant-menu-and-popular-dish-extractor.json) | [Watch](https://www.youtube.com/shorts/4QaUxl0V_kY) |
| 42 | [Google News Keyword & Full-Text Article Scraper](docs/google-news-keyword-and-full-text-article-scraper.md) | Google News | `title`, `source`, `domain`, `publishedAt`, `url` | [JSON](workflows/google-news-keyword-and-full-text-article-scraper.json) | [Watch](https://www.youtube.com/shorts/Bjy20zqqfI0) |
| 43 | [Google Scholar Paper & Citation Search Scraper](docs/google-scholar-paper-and-citation-search-scraper.md) | Google Scholar | `title`, `name`, `authors`, `year`, `publication` | [JSON](workflows/google-scholar-paper-and-citation-search-scraper.json) | [Watch](https://www.youtube.com/shorts/jtGItT4Ff78) |
| 44 | [Google Shopping & Multi-Source Price Comparison Scraper](docs/google-shopping-price-comparison-and-deal-finder.md) | Google Shopping | `source`, `title`, `price`, `rating`, `reviewCount` | [JSON](workflows/google-shopping-price-comparison-and-deal-finder.json) |  |
| 45 | [Google Status History: Search, Cloud & Workspace Incidents](docs/google-status-history-search-cloud-and-workspace-incidents.md) | Google Search | `source`, `title`, `begin`, `durationText`, `statusImpact` | [JSON](workflows/google-status-history-search-cloud-and-workspace-incidents.json) | [Watch](https://www.youtube.com/shorts/GrX-Qwv53Tk) |
| 46 | [Google Translate Bulk: Text, Dataset & Language Detection](docs/google-translate-bulk-text-dataset-and-language-detection.md) | Google | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` | [JSON](workflows/google-translate-bulk-text-dataset-and-language-detection.json) | [Watch](https://www.youtube.com/shorts/butstUaTw4I) |
| 47 | [Google Trends Interest & Related Query Scraper](docs/google-trends-interest-and-related-query-scraper.md) | Google Trends | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` | [JSON](workflows/google-trends-interest-and-related-query-scraper.json) | [Watch](https://www.youtube.com/shorts/gDZBpA25UB8) |
| 48 | [Google Workspace Marketplace App Review Extractor](docs/google-workspace-marketplace-app-review-extractor-by-app-id.md) | Google | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` | [JSON](workflows/google-workspace-marketplace-app-review-extractor-by-app-id.json) | [Watch](https://www.youtube.com/shorts/HsSSxfYWOAk) |
| 49 | [Greenhouse & ATS Job Board Scraper: Open Roles by Company](docs/greenhouse-ats-job-board-lookup-by-company.md) | Greenhouse | `source`, `title`, `companySlug`, `companyName`, `location` | [JSON](workflows/greenhouse-ats-job-board-lookup-by-company.json) |  |
| 50 | [GulfTalent Jobs & Salary Benchmarks](docs/gulftalent-job-listings-across-16-middle-east-markets.md) | GulfTalent | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [JSON](workflows/gulftalent-job-listings-across-16-middle-east-markets.json) | [Watch](https://www.youtube.com/shorts/QleqU-hmQcI) |
| 51 | [Handshake Campus Jobs & Employer Showcase Extractor](docs/handshake-campus-jobs-and-employer-showcase-extractor.md) | Handshake | `title`, `company`, `location`, `salary`, `postedDate` | [JSON](workflows/handshake-campus-jobs-and-employer-showcase-extractor.json) | [Watch](https://www.youtube.com/shorts/P8pIw6mEL2I) |
| 52 | [Himalayas, Arc.dev & More Remote Tech Jobs with Salaries](docs/himalayas-remote-job-finder-with-salary-and-tech-stack.md) | Himalayas | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` | [JSON](workflows/himalayas-remote-job-finder-with-salary-and-tech-stack.json) | [Watch](https://www.youtube.com/shorts/OwuknGY8obI) |
| 53 | [Hiring.cafe Job Listings & Salary Filter Scraper](docs/hiring-cafe-job-listings-and-salary-filter-scraper.md) | Hiring.cafe | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` | [JSON](workflows/hiring-cafe-job-listings-and-salary-filter-scraper.json) | [Watch](https://www.youtube.com/shorts/XzfG5AZIakk) |
| 54 | [IKEA Multi-Country Product Catalog Extractor](docs/ikea-multi-country-product-catalog-extractor.md) | IKEA | `name`, `typeName`, `price`, `rating`, `ratingCount` | [JSON](workflows/ikea-multi-country-product-catalog-extractor.json) | [Watch](https://www.youtube.com/shorts/xa7JuBJ6dZQ) |
| 55 | [IMDb Search, Charts, Reviews & Episodes Scraper](docs/imdb-top-charts-and-advanced-title-search.md) | IMDb | `title`, `year`, `rating`, `ratingCount`, `authorRating` | [JSON](workflows/imdb-top-charts-and-advanced-title-search.json) | [Watch](https://www.youtube.com/shorts/DyN3DKQzLEk) |
| 56 | [ImportYeti US Importer & Global Supplier Search](docs/importyeti-us-importer-and-global-supplier-search.md) | ImportYeti | `companyName`, `dataset`, `country`, `address`, `totalShipments` | [JSON](workflows/importyeti-us-importer-and-global-supplier-search.json) | [Watch](https://www.youtube.com/shorts/tova28w1KgU) |
| 57 | [Indeed Global Job Scraper with Company Salary Reports](docs/indeed-global-job-scraper-with-company-salary-reports.md) | Indeed | `positionName`, `displayTitle`, `company`, `rating`, `salary` | [JSON](workflows/indeed-global-job-scraper-with-company-salary-reports.json) | [Watch](https://www.youtube.com/shorts/33f3pNEO6Oc) |
| 58 | [Instagram Posts & Reels Data Scraper](docs/instagram-posts-and-reels-data-scraper.md) | Instagram | `status`, `post_url`, `username`, `like_count`, `comment_count` | [JSON](workflows/instagram-posts-and-reels-data-scraper.json) | [Watch](https://www.youtube.com/shorts/-nIeo_RmQdw) |
| 59 | [Instagram Profile Scraper - Bio & Posts](docs/instagram-profile-scraper-bio-and-posts.md) | Instagram | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` | [JSON](workflows/instagram-profile-scraper-bio-and-posts.json) | [Watch](https://www.youtube.com/shorts/nzKBrC6H3rc) |
| 60 | [Instagram Transcript Scraper - Reels & Video](docs/instagram-transcript-scraper-reels-and-video.md) | Instagram | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` | [JSON](workflows/instagram-transcript-scraper-reels-and-video.json) | [Watch](https://www.youtube.com/shorts/sQqDEfzBX8A) |
| 61 | [Jobicy Remote Tech and IT Jobs Scraper](docs/jobicy-remote-tech-and-it-jobs-scraper.md) | Jobicy | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [JSON](workflows/jobicy-remote-tech-and-it-jobs-scraper.json) | [Watch](https://www.youtube.com/shorts/xrWHTI4sdVM) |
| 62 | [Kiwi.com Flight Fares & Popular Routes Scraper](docs/kiwi-com-flight-fares-and-popular-routes-scraper.md) | Kiwi.com | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` | [JSON](workflows/kiwi-com-flight-fares-and-popular-routes-scraper.json) | [Watch](https://www.youtube.com/shorts/cRfYPHknITE) |
| 63 | [Lever Job Board Scraper — Global & EU Boards](docs/lever-job-board-postings-by-company-slug.md) | Lever | `title`, `companySlug`, `location`, `salaryText`, `createdAt` | [JSON](workflows/lever-job-board-postings-by-company-slug.json) | [Watch](https://www.youtube.com/shorts/Fj8lsPbASu0) |
| 64 | [Lowe's, Menards, Toolstation & OBI Home Improvement Prices](docs/lowe-s-price-stock-and-specification-scraper.md) | Lowe's | `source`, `title`, `price`, `originalPrice`, `rating` | [JSON](workflows/lowe-s-price-stock-and-specification-scraper.json) | [Watch](https://www.youtube.com/shorts/9XQOM-dOnq4) |
| 65 | [MLB Stats, Statcast & FanGraphs Leaderboard Scraper](docs/official-mlb-team-schedule-and-stat-line-scraper.md) | MLB | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` | [JSON](workflows/official-mlb-team-schedule-and-stat-line-scraper.json) | [Watch](https://www.youtube.com/shorts/srC1eEWh3HA) |
| 66 | [MLB Teams, Player Search & Season Schedule Lookup](docs/mlb-teams-player-search-and-season-schedule-lookup.md) | MLB | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` | [JSON](workflows/mlb-teams-player-search-and-season-schedule-lookup.json) | [Watch](https://www.youtube.com/shorts/4VOTofCYCmk) |
| 67 | [Multi-League Sports Results, Rankings & Odds Lookup](docs/multi-league-season-results-and-team-lookup.md) | Multi-League | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [JSON](workflows/multi-league-season-results-and-team-lookup.json) | [Watch](https://www.youtube.com/shorts/-_kZpsDWfXw) |
| 68 | [NCAA Stats & Scores: Leaderboards, Polls & Standings](docs/ncaa-stats-and-scores-leaderboards-polls-and-standings.md) | NCAA | `value`, `title`, `rank`, `playerName`, `hasBoxscore` | [JSON](workflows/ncaa-stats-and-scores-leaderboards-polls-and-standings.json) | [Watch](https://www.youtube.com/shorts/vvaGMFD_zL0) |
| 69 | [NetEase Cloud Music Scraper: Songs, Charts & Comments](docs/netease-cloud-music-song-chart-and-playlist-scraper.md) | NetEase Cloud Music | `name`, `artist`, `album`, `rankPosition`, `playlistName` | [JSON](workflows/netease-cloud-music-song-chart-and-playlist-scraper.json) | [Watch](https://www.youtube.com/shorts/k3LbS3Z4Eqc) |
| 70 | [New Jersey Business Registry Lookup & Name Checker](docs/new-jersey-business-registry-lookup-and-name-checker.md) | NJ business registry | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` | [JSON](workflows/new-jersey-business-registry-lookup-and-name-checker.json) | [Watch](https://www.youtube.com/shorts/tGV77V4rMqk) |
| 71 | [OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats](docs/op-gg-league-of-legends-tier-list-and-win-rate-tracker.md) | OP.GG | `source`, `championName`, `tier`, `tierNumber`, `tierRank` | [JSON](workflows/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json) | [Watch](https://www.youtube.com/shorts/8n_zHdGyO-4) |
| 72 | [Our World in Data Chart & Article Extractor](docs/our-world-in-data-chart-and-article-extractor.md) | Our | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` | [JSON](workflows/our-world-in-data-chart-and-article-extractor.json) | [Watch](https://www.youtube.com/shorts/xuD__9J05do) |
| 73 | [Pexels Stock Media Scraper](docs/pexels-stock-media-scraper.md) | Pexels | `title`, `photographerName`, `width`, `height`, `orientation` | [JSON](workflows/pexels-stock-media-scraper.json) | [Watch](https://www.youtube.com/shorts/8eZdJt-fTS0) |
| 74 | [Pinterest Search Demand & Keyword Insights](docs/pinterest-trending-topics-and-shopping-category-scraper.md) | Pinterest | `term`, `title`, `name`, `region`, `rank` | [JSON](workflows/pinterest-trending-topics-and-shopping-category-scraper.json) | [Watch](https://www.youtube.com/shorts/14Wbs-96RPg) |
| 75 | [PriceCharting Collector Value Guide: Games, Cards & Comics](docs/pricecharting-game-value-guide-loose-cib-and-graded.md) | PriceCharting | `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` | [JSON](workflows/pricecharting-game-value-guide-loose-cib-and-graded.json) | [Watch](https://www.youtube.com/shorts/BpVfCFRMgDc) |
| 76 | [Property Finder MENA Listings & Brokerage Contacts](docs/property-finder-mena-listings-and-agent-contact-extractor.md) | Property Finder | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` | [JSON](workflows/property-finder-mena-listings-and-agent-contact-extractor.json) | [Watch](https://www.youtube.com/shorts/ExDie33zpoE) |
| 77 | [PSA, NGC, CGC & PMG Graded Collectible Population Lookup](docs/psa-card-grade-population-lookup.md) | PSA, | `subject`, `cardNumber`, `variety`, `setName`, `setYear` | [JSON](workflows/psa-card-grade-population-lookup.json) | [Watch](https://www.youtube.com/shorts/DGsjqR6TqJM) |
| 78 | [RateMDs, Healthgrades & Therapist Directory Review Finder](docs/ratemds-patient-review-and-practice-finder.md) | RateMDs, | `source`, `name`, `providerName`, `rating`, `reviewCount` | [JSON](workflows/ratemds-patient-review-and-practice-finder.json) | [Watch](https://www.youtube.com/shorts/wLv0kE08pBI) |
| 79 | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](docs/reddit-multi-mode-scraper-for-posts-comments-and-profiles.md) | Reddit | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` | [JSON](workflows/reddit-multi-mode-scraper-for-posts-comments-and-profiles.json) | [Watch](https://www.youtube.com/shorts/3TmxkUNaB0U) |
| 80 | [RemoteOK Job Board Tag & Region Filter Tool](docs/remoteok-job-board-tag-and-region-filter-tool.md) | RemoteOK | `company`, `location`, `salaryMin`, `salaryMax`, `tags` | [JSON](workflows/remoteok-job-board-tag-and-region-filter-tool.json) | [Watch](https://www.youtube.com/shorts/f_fiQonRv2U) |
| 81 | [Remotive, RemoteOK & WWR Remote Job Finder](docs/remotive-remote-job-listings-extractor.md) | Remotive, | `title`, `source`, `companyName`, `category`, `salary` | [JSON](workflows/remotive-remote-job-listings-extractor.json) | [Watch](https://www.youtube.com/shorts/AjZAnkYAjJE) |
| 82 | [Seek.com.au Job Search with Salary & Work-Type Filters](docs/seek-com-au-job-search-with-salary-and-work-type-filters.md) | Seek.com.au | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` | [JSON](workflows/seek-com-au-job-search-with-salary-and-work-type-filters.json) | [Watch](https://www.youtube.com/shorts/RnAktOn7kOE) |
| 83 | [Shein Homepage & Home Feed Scraper](docs/shein-homepage-featured-products-scraper.md) | Shein | `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` | [JSON](workflows/shein-homepage-featured-products-scraper.json) | [Watch](https://www.youtube.com/shorts/v49XzsQ6pEg) |
| 84 | [Shopify Store Catalog & Pricing Extractor](docs/shopify-store-catalog-and-pricing-extractor.md) | Shopify | `title`, `price`, `compareAtPrice`, `available`, `vendor` | [JSON](workflows/shopify-store-catalog-and-pricing-extractor.json) | [Watch](https://www.youtube.com/shorts/398NV7q-K6w) |
| 85 | [SimplyHired Job Search & Salary Parser](docs/simplyhired-job-search-and-salary-parser.md) | SimplyHired | `title`, `company`, `salary`, `salaryMin`, `salaryMax` | [JSON](workflows/simplyhired-job-search-and-salary-parser.json) | [Watch](https://www.youtube.com/shorts/2DgY4KaZdxE) |
| 86 | [Skiplagged Route Fare & Booking Provider Finder](docs/skiplagged-route-fare-and-booking-provider-finder.md) | Skiplagged | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` | [JSON](workflows/skiplagged-route-fare-and-booking-provider-finder.json) | [Watch](https://www.youtube.com/shorts/bDwdFhoy6lQ) |
| 87 | [Snapchat Discover Publisher Show Extractor](docs/snapchat-discover-publisher-show-extractor.md) | Snapchat | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` | [JSON](workflows/snapchat-discover-publisher-show-extractor.json) | [Watch](https://www.youtube.com/shorts/sKAG0of-EC4) |
| 88 | [Snapchat Topic Spotlight Feed & Content Tag Extractor](docs/snapchat-topic-spotlight-feed-and-content-tag-extractor.md) | Snapchat | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` | [JSON](workflows/snapchat-topic-spotlight-feed-and-content-tag-extractor.json) | [Watch](https://www.youtube.com/shorts/8X4vE4jUEWo) |
| 89 | [SofaScore Live Scores, Standings & Match Data](docs/sofascore-live-scores-standings-and-team-search-data.md) | SofaScore | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [JSON](workflows/sofascore-live-scores-standings-and-team-search-data.json) | [Watch](https://www.youtube.com/shorts/qMmkq9VlH8k) |
| 90 | [startup.jobs Category & Keyword Job Scraper](docs/startup-jobs-category-and-keyword-job-scraper.md) | startup.jobs | `title`, `company`, `location`, `salary`, `postedAt` | [JSON](workflows/startup-jobs-category-and-keyword-job-scraper.json) | [Watch](https://www.youtube.com/shorts/SOMB7J9-Iak) |
| 91 | [Steam Game Reviews & Playtime Extractor](docs/steam-game-reviews-and-playtime-extractor.md) | Steam | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` | [JSON](workflows/steam-game-reviews-and-playtime-extractor.json) | [Watch](https://www.youtube.com/shorts/SPN2mTIbS5M) |
| 92 | [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](docs/stocktwits-ticker-sentiment-and-trending-symbol-feed.md) | StockTwits | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` | [JSON](workflows/stocktwits-ticker-sentiment-and-trending-symbol-feed.json) | [Watch](https://www.youtube.com/shorts/Xv7gw9VMcEc) |
| 93 | [The Conversation Academic Article Finder](docs/the-conversation-academic-article-finder.md) | The | `title`, `authors`, `publishedAt`, `section`, `articleUrl` | [JSON](workflows/the-conversation-academic-article-finder.json) | [Watch](https://www.youtube.com/shorts/d_ckrRLxNxQ) |
| 94 | [Threads Public Post, Reply & Profile Data Extractor](docs/threads-public-post-reply-and-profile-data-extractor.md) | Threads | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` | [JSON](workflows/threads-public-post-reply-and-profile-data-extractor.json) | [Watch](https://www.youtube.com/shorts/VrUu5YRxyMo) |
| 95 | [Thumbtack Pro Vetting & Hire Signal Scraper](docs/thumbtack-pro-vetting-and-hire-signal-scraper.md) | Thumbtack | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` | [JSON](workflows/thumbtack-pro-vetting-and-hire-signal-scraper.json) | [Watch](https://www.youtube.com/shorts/zVHuEmGEoNE) |
| 96 | [TikTok DSA Ads Transparency Library Scraper](docs/tiktok-dsa-ads-transparency-library-scraper.md) | TikTok | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` | [JSON](workflows/tiktok-dsa-ads-transparency-library-scraper.json) | [Watch](https://www.youtube.com/shorts/1UPfWnMYNCE) |
| 97 | [TikTok Explore Feed Trending Post Scraper](docs/tiktok-explore-feed-trending-post-scraper.md) | TikTok | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` | [JSON](workflows/tiktok-explore-feed-trending-post-scraper.json) | [Watch](https://www.youtube.com/shorts/EfkUb9StRys) |
| 98 | [TikTok Hashtag Momentum & Top Creator Tracker](docs/tiktok-hashtag-momentum-and-top-creator-tracker.md) | TikTok | `rankIndex`, `hashtagName`, `publishCnt`, `vv` | [JSON](workflows/tiktok-hashtag-momentum-and-top-creator-tracker.json) | [Watch](https://www.youtube.com/shorts/C3buLaYtlGg) |
| 99 | [TikTok Keyword Discovery — Videos, Photos, Hashtags & Creators](docs/tiktok-keyword-search-and-discovery-scraper.md) | TikTok | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` | [JSON](workflows/tiktok-keyword-search-and-discovery-scraper.json) |  |
| 100 | [TikTok Post & Slideshow Detail Scraper](docs/tiktok-post-and-slideshow-detail-scraper.md) | TikTok | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` | [JSON](workflows/tiktok-post-and-slideshow-detail-scraper.json) | [Watch](https://www.youtube.com/shorts/ec-4Qn_JBjI) |
| 101 | [TikTok Verified Mention Tracker](docs/tiktok-verified-mention-tracker.md) | TikTok | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` | [JSON](workflows/tiktok-verified-mention-tracker.json) | [Watch](https://www.youtube.com/shorts/06JYF6pVjgE) |
| 102 | [Trading Economics, FRED & Scrap Metal Price Data](docs/trading-economics-market-indicator-and-calendar-scraper.md) | Trading Economics | `source`, `name`, `indicatorName`, `metalName`, `priceValue` | [JSON](workflows/trading-economics-market-indicator-and-calendar-scraper.json) | [Watch](https://www.youtube.com/shorts/RkCCLYJi_8Y) |
| 103 | [Traveloka Indonesia Lodging & Xperience Articles](docs/traveloka-indonesia-lodging-and-xperience-articles.md) | Traveloka | `name`, `title`, `starRating`, `userRating`, `numReviews` | [JSON](workflows/traveloka-indonesia-lodging-and-xperience-articles.json) | [Watch](https://www.youtube.com/shorts/dIzPWENXIU0) |
| 104 | [Trip.com Hotel Search & Nightly Price Finder](docs/trip-com-hotel-search-and-nightly-price-finder.md) | Trip.com | `name`, `address`, `starRating`, `rating`, `pricePerNight` | [JSON](workflows/trip-com-hotel-search-and-nightly-price-finder.json) | [Watch](https://www.youtube.com/shorts/L7Fxc14pbkU) |
| 105 | [TripAdvisor Hotel, Restaurant & Attraction Finder](docs/tripadvisor-hotel-restaurant-and-attraction-finder.md) | TripAdvisor | `name`, `title`, `rating`, `reviewCount`, `ranking` | [JSON](workflows/tripadvisor-hotel-restaurant-and-attraction-finder.json) | [Watch](https://www.youtube.com/shorts/3i9W8Dz2Sf4) |
| 106 | [Twitch Live Stream, Channel & VOD Metadata Extractor](docs/twitch-live-stream-channel-and-vod-metadata-extractor.md) | Twitch | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` | [JSON](workflows/twitch-live-stream-channel-and-vod-metadata-extractor.json) | [Watch](https://www.youtube.com/shorts/Z310zru69Lk) |
| 107 | [Unsplash Photo Search by Topic, Collection & Creator](docs/unsplash-photo-search-by-topic-collection-and-creator.md) | Unsplash | `title`, `photographerName`, `orientation`, `width`, `likes` | [JSON](workflows/unsplash-photo-search-by-topic-collection-and-creator.json) | [Watch](https://www.youtube.com/shorts/X227KkxNLKE) |
| 108 | [US Gas Price Tracker by State & Metro](docs/us-gas-price-tracker-by-state-and-metro.md) | US | `scope`, `state`, `metro`, `regular`, `priceDate` | [JSON](workflows/us-gas-price-tracker-by-state-and-metro.json) | [Watch](https://www.youtube.com/shorts/vk5zArCYqg0) |
| 109 | [US Walkability, Transit & Bike Score Extractor](docs/us-walkability-transit-and-bike-score-extractor.md) | Walk Score | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` | [JSON](workflows/us-walkability-transit-and-bike-score-extractor.json) | [Watch](https://www.youtube.com/shorts/yCT9c3LRopU) |
| 110 | [USAJOBS Federal Vacancy & Pay Grade Finder](docs/usajobs-federal-vacancy-and-pay-grade-finder.md) | USAJOBS | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` | [JSON](workflows/usajobs-federal-vacancy-and-pay-grade-finder.json) | [Watch](https://www.youtube.com/shorts/Rv496geYbdg) |
| 111 | [Username Search & Cross-Platform Identity Resolution](docs/username-search-and-cross-platform-identity-resolution.md) | Username | `username`, `foundCount`, `verifiedCount`, `checkedCount` | [JSON](workflows/username-search-and-cross-platform-identity-resolution.json) | [Watch](https://www.youtube.com/shorts/5BiPc08D-UE) |
| 112 | [Video Discovery: Dailymotion, TED, Vimeo, YouTube & More](docs/dailymotion-video-discovery-by-topic-and-channel.md) | YouTube | `source`, `title`, `ownerUsername`, `views`, `likes` | [JSON](workflows/dailymotion-video-discovery-by-topic-and-channel.json) |  |
| 113 | [Vinted, Poshmark, Depop & Mercari Resale Listings](docs/vinted-secondhand-listings-closets-and-seller-feedback.md) | Vinted | `source`, `title`, `price`, `priceAmount`, `priceCurrency` | [JSON](workflows/vinted-secondhand-listings-closets-and-seller-feedback.json) | [Watch](https://www.youtube.com/shorts/VCHAQHB6-D8) |
| 114 | [VivaReal Brazil Real Estate Listings by City & Price](docs/vivareal-colombia-real-estate-listings-by-city-and-price.md) | VivaReal | `title`, `price`, `condoFee`, `area`, `totalArea` | [JSON](workflows/vivareal-colombia-real-estate-listings-by-city-and-price.json) | [Watch](https://www.youtube.com/shorts/F1klh4jCh3Q) |
| 115 | [Vrbo Destination Rental Listings Extractor](docs/vrbo-destination-rental-listings-extractor.md) | Vrbo |  | [JSON](workflows/vrbo-destination-rental-listings-extractor.json) | [Watch](https://www.youtube.com/shorts/AI7QWQE1hKU) |
| 116 | [Wallapop Listings by Keyword, Item & Seller](docs/wallapop-listings-by-keyword-item-and-seller.md) | Wallapop | `title`, `price`, `condition`, `city`, `views` | [JSON](workflows/wallapop-listings-by-keyword-item-and-seller.json) | [Watch](https://www.youtube.com/shorts/EJCzy_P_cWk) |
| 117 | [Walmart, Ross & Grocery Outlet Store Locator and Sellers](docs/walmart-store-finder-and-marketplace-seller-scraper.md) | Walmart | `source`, `name`, `storeName`, `city`, `phone` | [JSON](workflows/walmart-store-finder-and-marketplace-seller-scraper.json) | [Watch](https://www.youtube.com/shorts/TDuEw8PwtnA) |
| 118 | [We Work Remotely Job Listings & Salary Extractor](docs/we-work-remotely-job-listings-and-salary-extractor.md) | We Work Remotely | `title`, `company`, `category`, `salary`, `postedAt` | [JSON](workflows/we-work-remotely-job-listings-and-salary-extractor.json) | [Watch](https://www.youtube.com/shorts/aJWSYR7WvXE) |
| 119 | [Website Contact Page Email & Phone Crawler](docs/website-contact-page-email-and-phone-crawler.md) | Any website | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` | [JSON](workflows/website-contact-page-email-and-phone-crawler.json) | [Watch](https://www.youtube.com/shorts/MHdeuiVwMZA) |
| 120 | [Website Crawler to Markdown with SEO Metadata & Tech Stack](docs/domain-scoped-site-crawler-for-markdown-datasets.md) | Website | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` | [JSON](workflows/domain-scoped-site-crawler-for-markdown-datasets.json) |  |
| 121 | [Workday Careers Site Job Listings Extractor](docs/workday-careers-site-job-listings-extractor.md) | Workday | `title`, `tenant`, `location`, `postedOn` | [JSON](workflows/workday-careers-site-job-listings-extractor.json) | [Watch](https://www.youtube.com/shorts/cP29fxKOpvM) |
| 122 | [World Market Product Scraper](docs/world-market-product-scraper.md) | World Market | `title`, `price`, `originalPrice`, `saleBadge`, `rating` | [JSON](workflows/world-market-product-scraper.json) | [Watch](https://www.youtube.com/shorts/Fkk6_86DIpM) |
| 123 | [WTA Washington Trails, Hike Details & Trip Reports](docs/washington-trails-association-hike-and-trip-report-finder.md) | WTA | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` | [JSON](workflows/washington-trails-association-hike-and-trip-report-finder.json) | [Watch](https://www.youtube.com/shorts/0sgh1HcSZeM) |
| 124 | [X Broadcast Viewer History & Replay Link Scraper](docs/x-broadcast-viewer-history-and-replay-link-scraper.md) | X | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` | [JSON](workflows/x-broadcast-viewer-history-and-replay-link-scraper.json) | [Watch](https://www.youtube.com/shorts/qz4_2L_skN8) |
| 125 | [X Post, Reply & Engaged Audience Lookup by Link or ID](docs/x-post-reply-and-profile-lookup-by-link-or-id.md) | X | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` | [JSON](workflows/x-post-reply-and-profile-lookup-by-link-or-id.json) | [Watch](https://www.youtube.com/shorts/KNhmHdh3ySA) |
| 126 | [Yahoo Auctions Japan Live & Sold Auction Scraper](docs/yahoo-auctions-japan-keyword-and-category-price-scraper.md) | Yahoo | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` | [JSON](workflows/yahoo-auctions-japan-keyword-and-category-price-scraper.json) | [Watch](https://www.youtube.com/shorts/FZOnl38BKOc) |
| 127 | [Yelp Business Profile, Hours & Menu Extractor](docs/yelp-business-profile-hours-and-menu-extractor.md) | Yelp | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` | [JSON](workflows/yelp-business-profile-hours-and-menu-extractor.json) | [Watch](https://www.youtube.com/shorts/DgvlRzMA0Bo) |
| 128 | [Yelp Business Profiles & Review History Extractor](docs/yelp-business-search-and-review-scraper.md) | Yelp | `name`, `rating`, `reviewCount`, `price`, `phone` | [JSON](workflows/yelp-business-search-and-review-scraper.json) | [Watch](https://www.youtube.com/shorts/5-c0S5bTA0I) |
| 129 | [YouTube Caption & Whisper AI Transcript Extractor](docs/youtube-caption-and-whisper-ai-transcript-extractor.md) | YouTube | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` | [JSON](workflows/youtube-caption-and-whisper-ai-transcript-extractor.json) |  |
| 130 | [YouTube Channel Contact Email Finder](docs/youtube-channel-contact-email-finder.md) | YouTube | `handle`, `name`, `url`, `primaryEmail`, `emails` | [JSON](workflows/youtube-channel-contact-email-finder.json) | [Watch](https://www.youtube.com/shorts/3zo7idHTMJA) |
| 131 | [YouTube Channel Video Catalog & Profile Scraper](docs/youtube-channel-video-catalog-and-profile-scraper.md) | YouTube | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` | [JSON](workflows/youtube-channel-video-catalog-and-profile-scraper.json) | [Watch](https://www.youtube.com/shorts/xDHs0bY3IkI) |
| 132 | [YouTube Community Posts, Polls & Comments Scraper](docs/youtube-community-tab-post-and-poll-scraper.md) | YouTube | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` | [JSON](workflows/youtube-community-tab-post-and-poll-scraper.json) | [Watch](https://www.youtube.com/shorts/1C7fkD7-Irg) |
| 133 | [YouTube Search Results & Entity Type Scraper](docs/youtube-search-results-and-entity-type-scraper.md) | YouTube | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` | [JSON](workflows/youtube-search-results-and-entity-type-scraper.json) | [Watch](https://www.youtube.com/shorts/cENEfxTSy1Y) |
| 134 | [YouTube Trending Feed Extractor by Category & Market](docs/youtube-trending-feed-extractor-by-category-and-market.md) | YouTube | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` | [JSON](workflows/youtube-trending-feed-extractor-by-category-and-market.json) | [Watch](https://www.youtube.com/shorts/IntXPE8numc) |
| 135 | [YouTube Video Comment & Reply Thread Scraper](docs/youtube-video-comment-and-reply-thread-scraper.md) | YouTube | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` | [JSON](workflows/youtube-video-comment-and-reply-thread-scraper.json) |  |
| 136 | [YouTube Video Metadata & Chapter Extractor](docs/youtube-video-metadata-and-chapter-extractor.md) | YouTube | `url`, `title`, `viewCount`, `likeCount`, `commentCount` | [JSON](workflows/youtube-video-metadata-and-chapter-extractor.json) | [Watch](https://www.youtube.com/shorts/7aje3REbe24) |
| 137 | [Zillow County Home Value Trends — ZHVI 6 & 12-Month Change](docs/zillow-research-county-home-value-trend-scraper.md) | Zillow | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` | [JSON](workflows/zillow-research-county-home-value-trend-scraper.json) | [Watch](https://www.youtube.com/shorts/ZHpo1ej5zvc) |
| 138 | [Zillow Distressed Property Finder by City or ZIP](docs/zillow-distressed-property-finder-by-city-or-zip.md) | Zillow | `url`, `address`, `city`, `state`, `price` | [JSON](workflows/zillow-distressed-property-finder-by-city-or-zip.json) | [Watch](https://www.youtube.com/shorts/4Km7Xc_ex-w) |
| 139 | [Zillow For-Sale, Rent & Sold Listing Extractor](docs/zillow-for-sale-rent-and-sold-listing-extractor.md) | Zillow | `address`, `price`, `soldPrice`, `beds`, `baths` | [JSON](workflows/zillow-for-sale-rent-and-sold-listing-extractor.json) | [Watch](https://www.youtube.com/shorts/bNjKOMdRlSY) |
| 140 | [Zillow Upcoming Open House Finder by City or ZIP](docs/zillow-upcoming-open-house-finder-by-city-or-zip.md) | Zillow | `startDateTime`, `endDateTime`, `address`, `city`, `price` | [JSON](workflows/zillow-upcoming-open-house-finder-by-city-or-zip.json) | [Watch](https://www.youtube.com/shorts/tAyaRqw55ow) |
| 141 | [Zlaté stránky Slovak Business & Review Finder](docs/zlate-stranky-slovak-business-and-review-finder.md) | Zlaté | `name`, `categories`, `phone`, `rating`, `reviewCount` | [JSON](workflows/zlate-stranky-slovak-business-and-review-finder.json) | [Watch](https://www.youtube.com/shorts/o7QvcSSIMWA) |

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
