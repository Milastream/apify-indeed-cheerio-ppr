[Apify Indeed Cheerio Ppr](https://apify.com/memo23/apify-indeed-cheerio-ppr?fpr=data)

## Overview

There are two versions of the Indeed Jobs Scraper available:

- **Rentable Version:** [🔥 Fast Indeed Jobs Scraper (Rent)](https://apify.com/memo23/apify-indeed-cheerio)
- **Pay Per Result Version:** [🔥 Fast Indeed Jobs Scraper (Pay Per Result)](https://apify.com/memo23/apify-indeed-cheerio-ppr)

Choose the version that best fits your needs—either rent the actor for unlimited usage during your subscription period, or pay only for the results you receive.

This actor allows you to scrape job listings **and company profiles** from Indeed.com, retrieving important details such as job titles, company information, location data, salary ranges, and comprehensive organizational insights.

## ✨ Key Features

- **Multi-Query Search**: Scrape multiple search URLs simultaneously
- **Detailed Job Data**: Get job titles, companies, locations, salaries, and descriptions
- **Company Intelligence**:

- CEO information with photos
- Company founding year and revenue
- Employee size range and industry classification
- Active job categories and locations
- **New: Company Profile Scraping**:

- Enable deep company insights with `includeCompanyDetails` flag
- Get organizational structure and leadership details
- Access complete job catalogs per company
- **Custom Parameters**:

- Filter for external sources only
- Define max job count
- Toggle company detail scraping
- Use Apify Proxy for secure scraping
- **Location-Specific Search**: Target jobs in specific cities or regions.
- **Comprehensive Metadata**: Extract posting dates, company ratings, review counts, and tracking data.
- **Company Insights**: Get company logos, review links, and related details.
- **Robust Navigation**: Handles pagination and expands results seamlessly.
- **Custom Output**: Choose specific fields for tailored datasets.
- **Storage for Listings**: Configure storage for deduplication and long-term retention of job listings.

## 🚀 How to Use

1. **Prepare Your Search**: Visit [Indeed](https://indeed.com) and search for jobs using desired filters. Copy the search URL.
2. **Access the Scraper**: Open the [Indeed Scraper](https://apify.com/memo23/apify-indeed-cheerio) on Apify and click "Try for Free."
3. **Input Your Query**: Paste your search URL into the input field.
4. **Set Preferences**:

- Enter max jobs to scrape
- **Enable company details scraping** (new option)
- Configure proxy settings (recommended: residential)
- Name your storage for deduplication
5. **Run the Scraper**: Click "Start" and monitor progress in Apify.
6. **Export Data**: Once finished, export data in your preferred format (JSON, CSV, etc.).
7. **Analyze Results**: Use the extracted data for your projects or research.

## 🛠 Configuration Example

Here's an example configuration to scrape jobs:

```
{
    "includeCompanyDetails": true,
    "onlyExternalJobs": false,
    "proxy": {
        "useApifyProxy": true,
        "apifyProxyGroups": [
            "RESIDENTIAL"
        ]
    },
    "startUrls": [
        {
            "url": "https://www.indeed.com/jobs?q=Teacher&l=California"
        }
    ],
    "storageName": "indeed-listings-storage"
}
```

### New Input Field Explanation

- **Include Company Details** (`includeCompanyDetails`):
- `true`: Enables deep scraping of company profiles
- `false`: Standard job scraping only (default)

## 🗂 Storage and Deduplication

This scraper includes an optional feature to configure **storage for deduplication and long-term retention** of job listings. Here's how it works:

- **Deduplication**: Prevent duplicate job listings by checking against stored data.
- **Long-Term Retention**: Retain previously scraped data for future analysis or comparison.
- **Custom Naming**: You can name your storage to manage multiple scraping sessions more effectively.

By naming your storage (e.g., `indeed-listings-storage`), the scraper can identify and remove duplicate job entries while preserving historical data for your project.

## 📋 Output Structure

The scraper's output will typically include:

### Basic Job Information

- **Title:** Religious Studies Teacher
- **Display Title:** Religious Studies Teacher
- **Normalized Title:** Religious Education Teacher
- **Company:** The Roman Catholic Archdiocese of Los Angeles (LA Catholics)
- **Truncated Company:** The Roman Catholic Archdiocese of Los Angeles (LA...
- **Location:** Playa del Rey, CA
- **Job Key:** 7a4e2b50794050e2

### Posting Details

- **Posted:** 2 days ago
- **Publication Date:** 1722229200000 (Unix timestamp)
- **Create Date:** 1722398132000 (Unix timestamp)
- **New Job:** Yes
- **Expired:** No

### Company Information

- **Company Rating:** 3.5
- **Number of Reviews:** 63
- **Company ID Encrypted:** ae6bf5244850a742
- **Company Overview Link:** /cmp/Archdiocese-of-Los-Angeles
- **Company Review Link:** /cmp/Archdiocese-of-Los-Angeles/reviews
- **Company Review Link Campaign ID:** cmplinktst2
- **Logo URL:** [https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/17f216511ca6a7fb5866e8521461ad09](https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/17f216511ca6a7fb5866e8521461ad09)

### Salary Information

- **Estimated Salary Range:** $61,362.99 - $77,699.22 per year
- **Formatted Range:** $61.4K - $77.7K a year
- **Salary Type:** YEARLY

### Job Description

- **Snippet:** "This reimaging is informed by a recently completed strategic plan that calls for a best-in-sector approach to instruction, curriculum, co-curricular programs,…"
- Full HTML description provided in `jobInfoModel.description.html`
- Full text description provided in `jobInfoModel.description.text`

### Application Details

- **Indeed Apply Enabled:** No
- **Third-party Apply URL:** Provided (long URL starting with [http://www.indeed.com//applystart?jk=7a4e2b50794050e2](http://www.indeed.com//applystart?jk=7a4e2b50794050e2)...)

### Job Attributes

- **Remote Location:** No
- **Sponsored:** No
- **Urgently Hiring:** No
- **Job Types:** None specified
- **Dradis Job:** No
- **High Volume Hiring:** No
- **Hiring Event Job:** No
- **Employer Assist Enabled:** No
- **Employer Responsive:** No
- **Is Subsidiary Job:** No
- **Is No Resume Job:** No

### Location Information

- **Job Location City:** Playa del Rey
- **Job Location State:** CA
- **Location Count:** 1
- **Formatted Location:** Playa del Rey, CA

### Search and Tracking Information

- **Search UID:** 1i4a1u962khom84h
- **Feed ID:** 107154
- **Source ID:** 1517693
- **Blob Key:** SoA967M39KL28JAB1z0FbzkdCdPP
- **Organic Blob:** 4is_6G-PggDksE52o7VmyP1Wnx4RbNIAhGj8ewvbrDPv8YIEVKKdedEsLd7cDDfpfDKTfm6DXnwID7c8tYC7QfKR4Ptqx2QIu6wHwS_SmvuaUAOAJTz7KoNFN4XhuD0F

### User Interaction Data

- **Job Visited:** No
- **Saved:** No
- **Applied or Greater:** No
- **Apply Count:** 0
- **Organic Apply Start Count:** 3

### Technical Details

- **JSI Enabled:** No
- **Smart Fill Enabled:** No
- **SMB D2I Enabled:** No
- **D2I Enabled:** No
- **Gated VJP:** No

### Ranking Scores

- **Bid:** 0
- **eApply:** 0.003170254
- **eQualified:** 0

### Additional Metadata

- **Minimum Count:** 1
- **Show Job Type:** No
- **Show Relative Date:** Yes
- **Show Sponsored Label:** No
- **Taxo Attributes Display Limit:** 1

### Links and URLs

- **View Job Link:** Provided (URL starting with /viewjob?jk=7a4e2b50794050e2...)
- **Click Logging URL:** Provided
- **More Location URL:** Provided

### Taxonomy Attributes

- Labels provided: job-types, shifts, remote, benefits, job-types-cc, schedules (all with empty attributes)

### Job Info Model Details

- **View Job Display:** DESKTOP_STANDALONE
- **Is Desktop Apply Button Sticky:** Yes
- **Is Simplified Header:** No
- **Open Company Links In New Tab:** Yes
- **Hide CMP Header:** No

### Miscellaneous

- **Translated CMI Job Tags:** ["英語"]
- **Mobile Token (mobtk):** 1i4a1u962khom84h
- **Featured Employer:** No
- **Featured Employer Candidate:** No
- **VJ Featured Employer Candidate:** No
- **Override Indeed Apply Text:** Yes

### More Links

- **Company Name:** The Roman Catholic Archdiocese of Los Angeles (LA Catholics)
- **Company Text:** The Roman Catholic Archdiocese of Los Angeles (LA Catholics) jobs in Playa del Rey, CA
- **Location Name:** Playa del Rey
- **Short Location Name:** Playa del Rey, CA
- **QNA URL:** /cmp/Archdiocese-of-Los-Angeles/faq
- **QNA URL Params:** ?from=serp-more&campaignid=serp-more&fromjk=7a4e2b50794050e2&jcid=ae6bf5244850a742
- **Result Number:** 14
- **Salary No Follow Link:** false
- **Salary URL:** /career/salaries/Religious%20Education%20Teacher/Playa%20del%20Rey,%20CA
- **Salary URL Params:** ?campaignid=serp-more&fromjk=7a4e2b50794050e2&from=serp-more
- **Show ACME Link:** true
- **Show ACME QNA Link:** true
- **Show View All Company And Location Links:** true
- **Show View All Company Link:** true
- **Show View All Location Link:** true
- **Show View All Normalized Title Link:** true
- **View All Company Link Text:** The Roman Catholic Archdiocese of Los Angeles (LA Catholics) jobs in Playa del Rey, CA
- **View All Company URL:** /q-the-roman-catholic-archdiocese-of-los-angeles-(la-catholics)-l-playa-del-rey,-ca-jobs.html
- **View All Location URL:** /l-playa-del-rey,-ca-jobs.html
- **View All Normalized Title Link:** /q-religious-education-teacher-l-playa-del-rey,-ca-jobs.html
- **View All Normalized Title Link Text:** Religious Education Teacher jobs in Playa del Rey, CA
- **Visible:** false

### Mouse Down Handler Option

- **Ad ID:** ""
- **ADVN:** ""
- **From:** "vjs"
- **Job Key:** "7a4e2b50794050e2"
- **Link:** [Long URL provided]
- **TK:** "1i4a1u962khom84h"

### Open Interviews Information

- **Open Interviews Interviews On The Spot:** false
- **Open Interviews Job:** false
- **Open Interviews Offers On The Spot:** false
- **Open Interviews Phone Job:** false

### Precise Location Model

- **Obfuscate Location:** false
- **Override JCM Precise Location Model:** true

### Job Info Header Model

- **Company Images Model:**

- **EJI Banner As Background:** false
- **Enhanced Job Description:** false
- **Featured Employer:** false
- **Header Image URL:** null
- **Logo Alt Text:** "The Roman Catholic Archdiocese of Los Angeles (LA Catholics) logo"
- **Logo Image Overlay Lower:** false
- **Show Banner Top:** false
- **Show Enhanced Job Imp:** false
- **Show Icon In Title:** false
- **Company Overview Link:** [URL provided]
- **Company Review Link:** [URL provided]
- **Company Review Model:**

- **Desktop Company Link:** [URL provided]
- **Mobile Company Link:** [URL provided]
- **Navigable Container Model:**

- **Has Border Bottom:** true
- **Has Border Top:** true
- **Is RTL:** false
- **Ratings Model:**

- **Aria Content:** "3.5 out of 5 stars. Link to 63 company reviews (opens in a new tab)"
- **Count:** 63
- **Count Content:** "63 reviews"
- **Description Content:** "Read what people are saying about working here."
- **Rating:** 3.5
- **Show Count:** true
- **Show Description:** true
- **Formatted Location:** "Playa del Rey, CA"
- **Hide Rating:** false
- **Is Desktop Apply Button Sticky:** true
- **Is Mob Cmp Rating Tst Active:** true
- **Is Overflow Tag Active:** false
- **Is Simple Vj Improve Active:** true
- **Job Title:** "Religious Studies Teacher"
- **Subtitle:** "The Roman Catholic Archdiocese of Los Angeles (LA Catholics) - Playa del Rey, CA"

### Job Metadata Header Model

- **Job Type:** ""

### Additional Flags

- **Show Attainability Badge:** false
- **Show Commute Promo:** false
- **Show Early Apply:** false
- **Show Stronger Applied Label:** false
- **Redirect To Third Party Site:** false
- **Result Before Expansion:** false
- **Resume Match:** false

### Salary Snippet

- **Currency:** ""
- **Salary Text Formatted:** false

## Output example:

```
[
    {
        "appliedOrGreater": false,
        "applyCount": 0,
        "blobKey": "SoA967M39KL28JAB1z0FbzkdCdPP",
        "clickLoggingUrl": "/rc/clk?jk=7a4e2b50794050e2&from=jasx&tk=1i4a1u962khom84h&bb=4is_6G-PggDksE52o7VmyP1Wnx4RbNIAhGj8ewvbrDPv8YIEVKKdedEsLd7cDDfpfDKTfm6DXnwID7c8tYC7QfKR4Ptqx2QIu6wHwS_SmvuaUAOAJTz7KoNFN4XhuD0F&xkcb=SoA967M39KL28JAB1z0FbzkdCdPP&vjs=2",
        "company": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics)",
        "companyBrandingAttributes": {
            "logoUrl": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/17f216511ca6a7fb5866e8521461ad09"
        },
        "companyIdEncrypted": "ae6bf5244850a742",
        "companyOverviewLink": "/cmp/Archdiocese-of-Los-Angeles",
        "companyOverviewLinkCampaignId": "",
        "companyRating": 3.5,
        "companyReviewCount": 63,
        "companyReviewLink": "/cmp/Archdiocese-of-Los-Angeles/reviews",
        "companyReviewLinkCampaignId": "cmplinktst2",
        "createDate": 1722398132000,
        "d2iEnabled": false,
        "displayTitle": "Religious Studies Teacher",
        "dradisJob": false,
        "employerAssistEnabled": false,
        "employerResponsive": false,
        "encryptedFccompanyId": "3bf3d49cb9e16781",
        "encryptedResultData": "VwIPTVJ1cTn5AN7Q-tSqGRXGNe2wB2UYx73qSczFnGU",
        "enhancedAttributesModel": {},
        "enticers": [],
        "estimatedSalary": {
            "formattedRange": "$61.4K - $77.7K a year",
            "max": 77699.22,
            "min": 61362.99,
            "type": "YEARLY"
        },
        "expired": false,
        "extractTrackingUrls": "",
        "fccompanyId": -1,
        "featuredCompanyAttributes": {},
        "featuredEmployer": false,
        "featuredEmployerCandidate": false,
        "feedId": 107154,
        "formattedLocation": "Playa del Rey, CA",
        "formattedRelativeTime": "2 days ago",
        "gatedVjp": false,
        "hideMetaData": false,
        "highQualityMarketplace": {
            "match": false
        },
        "highVolumeHiringModel": {
            "highVolumeHiring": false
        },
        "hiringEventJob": false,
        "homepageJobFeedSectionId": "0",
        "indeedApplyEnabled": false,
        "indeedApplyable": false,
        "isJobVisited": false,
        "isMobileThirdPartyApplyable": false,
        "isNoResumeJob": false,
        "isSubsidiaryJob": false,
        "jobCardRequirementsModel": {
            "additionalRequirementsCount": 0,
            "jobOnlyRequirements": [],
            "jobTagRequirements": [],
            "requirementsHeaderShown": false,
            "screenerQuestionRequirements": []
        },
        "jobLocationCity": "Playa del Rey",
        "jobLocationState": "CA",
        "jobTypes": [],
        "jobkey": "7a4e2b50794050e2",
        "jsiEnabled": false,
        "link": "/rc/clk?jk=7a4e2b50794050e2&bb=4is_6G-PggDksE52o7VmyP1Wnx4RbNIAhGj8ewvbrDPv8YIEVKKdedEsLd7cDDfpfDKTfm6DXnwID7c8tYC7QfKR4Ptqx2QIu6wHwS_SmvuaUAOAJTz7KoNFN4XhuD0F&xkcb=SoA967M39KL28JAB1z0FbzkdCdPP&fccid=976cca2153fdbac7&vjs=3",
        "locationCount": 1,
        "minimumCount": 1,
        "mobtk": "1i4a1u962khom84h",
        "moreLinks": {
            "companyName": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics)",
            "companyText": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics) jobs in Playa del Rey, CA",
            "locationName": "Playa del Rey",
            "qnaUrl": "/cmp/Archdiocese-of-Los-Angeles/faq",
            "qnaUrlParams": "?from=serp-more&campaignid=serp-more&fromjk=7a4e2b50794050e2&jcid=ae6bf5244850a742",
            "resultNumber": 14,
            "salaryNoFollowLink": false,
            "salaryUrl": "/career/salaries/Religious%20Education%20Teacher/Playa%20del%20Rey,%20CA",
            "salaryUrlParams": "?campaignid=serp-more&fromjk=7a4e2b50794050e2&from=serp-more",
            "shortLocationName": "Playa del Rey, CA",
            "showAcmeLink": true,
            "showAcmeQnaLink": true,
            "showViewAllCompanyAndLocationLinks": true,
            "showViewAllCompanyLink": true,
            "showViewAllLocationLink": true,
            "showViewAllNormalizedTitleLink": true,
            "viewAllCompanyLinkText": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics) jobs in Playa del Rey, CA",
            "viewAllCompanyUrl": "/q-the-roman-catholic-archdiocese-of-los-angeles-(la-catholics)-l-playa-del-rey,-ca-jobs.html",
            "viewAllLocationUrl": "/l-playa-del-rey,-ca-jobs.html",
            "viewAllNormalizedTitleLink": "/q-religious-education-teacher-l-playa-del-rey,-ca-jobs.html",
            "viewAllNormalizedTitleLinkText": "Religious Education Teacher jobs in Playa del Rey, CA",
            "visible": false
        },
        "moreLocUrl": "/jobs?q=Teacher&l=California&jtid=15240f5b3443c7c6&jcid=ae6bf5244850a742&grp=tcl",
        "mouseDownHandlerOption": {
            "adId": "",
            "advn": "",
            "extractTrackingUrls": [],
            "from": "vjs",
            "jobKey": "7a4e2b50794050e2",
            "link": "/rc/clk?jk=7a4e2b50794050e2&bb=4is_6G-PggDksE52o7VmyP1Wnx4RbNIAhGj8ewvbrDPv8YIEVKKdedEsLd7cDDfpfDKTfm6DXnwID7c8tYC7QfKR4Ptqx2QIu6wHwS_SmvuaUAOAJTz7KoNFN4XhuD0F&xkcb=SoA967M39KL28JAB1z0FbzkdCdPP&fccid=976cca2153fdbac7&vjs=3",
            "tk": "1i4a1u962khom84h"
        },
        "newJob": true,
        "normTitle": "Religious Education Teacher",
        "openInterviewsInterviewsOnTheSpot": false,
        "openInterviewsJob": false,
        "openInterviewsOffersOnTheSpot": false,
        "openInterviewsPhoneJob": false,
        "organicApplyStartCount": 3,
        "organicBlob": "4is_6G-PggDksE52o7VmyP1Wnx4RbNIAhGj8ewvbrDPv8YIEVKKdedEsLd7cDDfpfDKTfm6DXnwID7c8tYC7QfKR4Ptqx2QIu6wHwS_SmvuaUAOAJTz7KoNFN4XhuD0F",
        "overrideIndeedApplyText": true,
        "preciseLocationModel": {
            "obfuscateLocation": false,
            "overrideJCMPreciseLocationModel": true
        },
        "pubDate": 1722229200000,
        "rankingScoresModel": {
            "bid": 0,
            "eApply": 0.003170254,
            "eQualified": 0
        },
        "recommendationReasonModel": {
            "reason": null
        },
        "redirectToThirdPartySite": false,
        "remoteLocation": false,
        "resultBeforeExpansion": false,
        "resumeMatch": false,
        "salarySnippet": {
            "currency": "",
            "salaryTextFormatted": false
        },
        "saved": false,
        "savedApplication": false,
        "screenerQuestionsURL": "",
        "searchUID": "1i4a1u962khom84h",
        "showAttainabilityBadge": false,
        "showCommutePromo": false,
        "showEarlyApply": false,
        "showJobType": false,
        "showRelativeDate": true,
        "showSponsoredLabel": false,
        "showStrongerAppliedLabel": false,
        "smartFillEnabled": false,
        "smbD2iEnabled": false,
        "snippet": "<ul style=\"list-style-type:circle;margin-top: 0px;margin-bottom: 0px;padding-left:20px;\"> \n <li>This reimaging is informed by a recently completed strategic plan that calls for a best-in-sector approach to instruction, curriculum, co-curricular programs,…</li>\n</ul>",
        "sourceId": 1517693,
        "sponsored": false,
        "taxoAttributes": [],
        "taxoAttributesDisplayLimit": 1,
        "taxoLogAttributes": [],
        "taxonomyAttributes": [
            {
                "attributes": [],
                "label": "job-types"
            },
            {
                "attributes": [],
                "label": "shifts"
            },
            {
                "attributes": [],
                "label": "remote"
            },
            {
                "attributes": [],
                "label": "benefits"
            },
            {
                "attributes": [],
                "label": "job-types-cc"
            },
            {
                "attributes": [],
                "label": "schedules"
            }
        ],
        "thirdPartyApplyUrl": "http://www.indeed.com//applystart?jk=7a4e2b50794050e2&from=jobsearch&mvj=0&jobsearchTk=1i4a1u962khom84h&spon=0&adid=0&xkcb=SoA967M39KL28JAB1z0FbzkdCdPP&sjdu=6kJjt6E9PA5tgA2mL37tIRgcetW4LQr3BpW4ff_GGP5s9znvLD36vfSYgGYsL59ytJfqSTN6FwiPuZYjG9C0EnzyI0XpCU--RVuH8H_34iLOvirYO7zQMo6HBEF7k9Zi4ogERsZnUtUPzxdT0AxmLK4fOTWcE1SRxr9kDqZF7chlCXoCfsHLqxJmFDicDNkTS4clDhQTDd-3jLZT8mkQjGKwLgLFfIKrDuCGzgzkENaOZSnVrKfKlLg2ik4ri8MhSHBavdee57d2c18886ZmhhJU07SBYGGS5LBIH6pwrzw&vjfrom=vjs&astse=0b7e99127dbd82d5&assa=1326",
        "tier": {
            "matchedPreferences": {
                "longMatchedPreferences": [],
                "stringMatchedPreferences": []
            },
            "type": "DEFAULT"
        },
        "title": "Religious Studies Teacher",
        "translatedAttributes": [],
        "translatedCmiJobTags": [
            "英語"
        ],
        "truncatedCompany": "The Roman Catholic Archdiocese of Los Angeles (LA...",
        "urgentlyHiring": false,
        "viewJobLink": "/viewjob?jk=7a4e2b50794050e2&from=vjs&tk=1i4a1u962khom84h&viewtype=embedded&xkcb=SoA967M39KL28JAB1z0FbzkdCdPP&continueUrl=%2Fjobs%3Fq%3DTeacher%26l%3DCalifornia",
        "vjFeaturedEmployerCandidate": false,
        "jobInfoModel": {
            "appliedStateBannerModel": null,
            "commuteInfoModel": null,
            "expiredJobMetadataModel": null,
            "hideCmpHeader": false,
            "isSmbD2iEnabled": false,
            "jobDebugInfoModel": null,
            "jobDescriptionSectionModel": null,
            "jobInfoHeaderModel": {
                "companyImagesModel": {
                    "ejiBannerAsBackground": false,
                    "enhancedJobDescription": false,
                    "featuredEmployer": false,
                    "headerImageUrl": null,
                    "logoAltText": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics) logo",
                    "logoImageOverlayLower": false,
                    "logoUrl": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/17f216511ca6a7fb5866e8521461ad09",
                    "showBannerTop": false,
                    "showEnhancedJobImp": false,
                    "showIconInTitle": false
                },
                "companyName": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics)",
                "companyOverviewLink": "https://www.indeed.com/cmp/Archdiocese-of-Los-Angeles?campaignid=mobvjcmp&from=mobviewjob&tk=1i4a1uefdia35800&fromjk=7a4e2b50794050e2",
                "companyReviewLink": "https://www.indeed.com/cmp/Archdiocese-of-Los-Angeles/reviews?campaignid=mobvjcmp&cmpratingc=mobviewjob&from=mobviewjob&tk=1i4a1uefdia35800&fromjk=7a4e2b50794050e2&jt=Religious+Studies+Teacher",
                "companyReviewModel": {
                    "companyName": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics)",
                    "desktopCompanyLink": "https://www.indeed.com/cmp/Archdiocese-of-Los-Angeles/reviews?campaignid=viewjob&cmpratingc=mobviewjob&from=viewjob&tk=1i4a1uefdia35800&fromjk=7a4e2b50794050e2&jt=Religious+Studies+Teacher",
                    "mobileCompanyLink": "https://www.indeed.com/cmp/Archdiocese-of-Los-Angeles/reviews?campaignid=mobvjcmp&cmpratingc=mobviewjob&from=mobviewjob&tk=1i4a1uefdia35800&fromjk=7a4e2b50794050e2&jt=Religious+Studies+Teacher",
                    "navigableContainerModel": {
                        "contentHtml": null,
                        "hasBorderBottom": true,
                        "hasBorderTop": true,
                        "href": null,
                        "isRTL": false
                    },
                    "ratingsModel": {
                        "ariaContent": "3.5 out of 5 stars. Link to 63 company reviews (opens in a new tab)",
                        "count": 63,
                        "countContent": "63 reviews",
                        "descriptionContent": "Read what people are saying about working here.",
                        "rating": 3.5,
                        "showCount": true,
                        "showDescription": true,
                        "size": null
                    }
                },
                "employerActivity": null,
                "employerResponsiveCardModel": null,
                "encryptedFccCompanyId": null,
                "formattedLocation": "Playa del Rey, CA",
                "hideRating": false,
                "isDesktopApplyButtonSticky": true,
                "isMobCmpRatingTstActive": true,
                "isOverflowTagActive": false,
                "isSimpleVjImproveActive": true,
                "isSimplifiedHeader": false,
                "jobNormTitle": null,
                "jobTitle": "Religious Studies Teacher",
                "jobTypes": null,
                "location": null,
                "openCompanyLinksInNewTab": true,
                "parentCompanyName": null,
                "preciseLocationModel": null,
                "ratingsModel": null,
                "recentSearch": null,
                "remoteLocation": false,
                "remoteWorkModel": null,
                "salaryCurrency": null,
                "salaryMax": null,
                "salaryMin": null,
                "salaryType": null,
                "subtitle": "The Roman Catholic Archdiocese of Los Angeles (LA Catholics) - Playa del Rey, CA",
                "tagModels": null,
                "taxonomyAttributes": null,
                "viewJobDisplay": "DESKTOP_STANDALONE"
            },
            "jobMetadataHeaderModel": {
                "jobType": ""
            },
            "jobTagModel": null,
            "resumeEvaluationResult": null,
            "sanitizedJobDescription": "<div>\n <p>St. Bernard High School is now accepting applications for the Campus Minister Religious Studies Teacher position for the 2024-2025 school year. The successful candidate has a passion for educational ministry, a commitment to culturally responsive pedagogy and curricula, and a zeal for working with diverse teenagers.</p> \n <p> The Exciting Next Chapter for St. Bernard High School</p> \n <p> Over the next several years, St. Bernard High School is embarking on an audacious and exciting re-imagining of what it means to be an effective high school, given the dynamic higher education and economic factors that young people face today.<br> This reimaging is informed by a recently completed strategic plan that calls for a best-in-sector approach to instruction, curriculum, co-curricular programs, and a rich, robust student life that promises to position St. Bernard High School as one of the pre-eminent schools of choice in the Los Angeles area over the next few years.<br> To learn more about SBHS, please visit our website at www.stbernardhs.org.</p> \n <p> JOB DUTIES</p> \n <ul> \n  <li>Implements the USCCB Curricular Framework curriculum as indicated for each course</li> \n  <li>Promotes a classroom environment that is conducive to individualized and/or small-group instruction and student learning</li> \n  <li>Develops lesson plans and instructional materials for Religious Studies and translates lesson plans into learning experiences to develop pertinent sequential assignments, challenge students, and best utilize the available time for instruction</li> \n  <li>Designs learning activities to demonstrate the relevance of the Faith to everyday life, with a particular focus on developing habits of mind that are transferrable beyond Religious Studies class</li> \n  <li>Conducts ongoing standards-aligned formative assessments of student learning and progress, and modifies instructional methods to fit individual student’s needs, and conducts individual and small group instruction as needed</li> \n  <li>Uses Assessment of Religious Knowledge (ARK) and/or other normed data on student learning to shift practice, if needed, to better serve the learning needs of our student</li> \n  <li>Continues to acquire professional knowledge and learn of current developments in the educational field by attending seminars, workshops, or professional meetings or by conducting research</li> \n  <li>Encourages parental involvement in students’ education and ensures effective communication with students and parents</li> \n  <li>Coordinates with other professional staff members, especially within grade level, and participates in faculty meetings and committees</li> \n  <li>Function as a role model by motivating students to maximize their potential while maintaining approachability.</li> \n  <li>Attend school events to understand better student interests and personalities outside of the regular classroom, build strong mentoring relationships with students</li> \n  <li>Participates in all school retreats</li> \n  <li>Perform other duties and tasks as assigned</li> \n </ul>\n <h2 class=\"jobSectionHeader\"><b>Requirements</b></h2> \n <p>REQUIREMENTS</p> \n <ul> \n  <li>Bachelor’s Degree required</li> \n  <li>Practicing Catholic with an active sacramental and faith life and in good standing with the Church</li> \n  <li>Ability to effectively communicate in oral and written form.</li> \n  <li>Must demonstrate sensitivity towards students from diverse cultural and socio-economic backgrounds.</li> \n  <li>Ability to communicate effectively and appropriately with teenagers and their parents.</li> \n  <li>Has – or is working toward (or willing to begin) religious certification \n   <ul>\n    <li>Religion Certification is renewed every five years</li> \n   </ul> </li>\n </ul>\n <p>Application Process</p> \n <p> Qualified applicants are encouraged to email to SBHS Principal Austin Jackson (ajackson@stbernardhs.org) the following:</p> \n <p> Subject: “Campus Minister Open Position”</p> \n <ul> \n  <li>Cover letter discussing how qualifications and experience translate to potential success at SBHS (please include previous English courses taught).</li> \n  <li>Resume/CV including three professional references</li> \n </ul> \n <p>Wage Range<br> <i>The rate of pay offered to the selected candidate is based on internal pay policy and budget. New hires are commonly paid at the minimum of the wage range or within the lower part of the range. We consider a number of factors when making compensation decisions including, but not limited to, skill sets, experience, training and other department needs.</i></p>\n</div>",
            "screenerRequirementsModel": null,
            "showExpiredHeader": false,
            "tagModels": null,
            "viewJobDisplay": "DESKTOP_STANDALONE",
            "description": {
                "__typename": "JobDescription",
                "html": "<div><p>St. Bernard High School is now accepting applications for the Campus Minister Religious Studies Teacher position for the 2024-2025 school year. The successful candidate has a passion for educational ministry, a commitment to culturally responsive pedagogy and curricula, and a zeal for working with diverse teenagers.</p>\n<p>\nThe Exciting Next Chapter for St. Bernard High School</p>\n<p>\nOver the next several years, St. Bernard High School is embarking on an audacious and exciting re-imagining of what it means to be an effective high school, given the dynamic higher education and economic factors that young people face today.<br>\nThis reimaging is informed by a recently completed strategic plan that calls for a best-in-sector approach to instruction, curriculum, co-curricular programs, and a rich, robust student life that promises to position St. Bernard High School as one of the pre-eminent schools of choice in the Los Angeles area over the next few years.<br>\nTo learn more about SBHS, please visit our website at www.stbernardhs.org.</p>\n<p>\nJOB DUTIES</p>\n<ul>\n<li>Implements the USCCB Curricular Framework curriculum as indicated for each course</li>\n<li>Promotes a classroom environment that is conducive to individualized and/or small-group instruction and student learning</li>\n<li>Develops lesson plans and instructional materials for Religious Studies and translates lesson plans into learning experiences to develop pertinent sequential assignments, challenge students, and best utilize the available time for instruction</li>\n<li>Designs learning activities to demonstrate the relevance of the Faith to everyday life, with a particular focus on developing habits of mind that are transferrable beyond Religious Studies class</li>\n<li>Conducts ongoing standards-aligned formative assessments of student learning and progress, and modifies instructional methods to fit individual student&rsquo;s needs, and conducts individual and small group instruction as needed</li>\n<li>Uses Assessment of Religious Knowledge (ARK) and/or other normed data on student learning to shift practice, if needed, to better serve the learning needs of our student</li>\n<li>Continues to acquire professional knowledge and learn of current developments in the educational field by attending seminars, workshops, or professional meetings or by conducting research</li>\n<li>Encourages parental involvement in students&rsquo; education and ensures effective communication with students and parents</li>\n<li>Coordinates with other professional staff members, especially within grade level, and participates in faculty meetings and committees</li>\n<li>Function as a role model by motivating students to maximize their potential while maintaining approachability.</li>\n<li>Attend school events to understand better student interests and personalities outside of the regular classroom, build strong mentoring relationships with students</li>\n<li>Participates in all school retreats</li>\n<li>Perform other duties and tasks as assigned</li>\n</ul><h2 class=\"jobSectionHeader\"><b>Requirements</b></h2>\n<p>REQUIREMENTS</p>\n<ul>\n<li>Bachelor&rsquo;s Degree required</li>\n<li>Practicing Catholic with an active sacramental and faith life and in good standing with the Church</li>\n<li>Ability to effectively communicate in oral and written form.</li>\n<li>Must demonstrate sensitivity towards students from diverse cultural and socio-economic backgrounds.</li>\n<li>Ability to communicate effectively and appropriately with teenagers and their parents.</li>\n<li>Has &ndash; or is working toward (or willing to begin) religious certification\n<ul><li>Religion Certification is renewed every five years</li>\n</ul>\n</li></ul><p>Application Process</p>\n<p>\nQualified applicants are encouraged to email to SBHS Principal Austin Jackson (ajackson@stbernardhs.org) the following:</p>\n<p>\nSubject: &ldquo;Campus Minister Open Position&rdquo;</p>\n<ul>\n<li>Cover letter discussing how qualifications and experience translate to potential success at SBHS (please include previous English courses taught).</li>\n<li>Resume/CV including three professional references</li>\n</ul>\n<p>Wage Range<br>\n<i>The rate of pay offered to the selected candidate is based on internal pay policy and budget. New hires are commonly paid at the minimum of the wage range or within the lower part of the range. We consider a number of factors when making compensation decisions including, but not limited to, skill sets, experience, training and other department needs.</i></p></div>",
                "text": "St. Bernard High School is now accepting applications for the Campus Minister Religious Studies Teacher position for the 2024-2025 school year. The successful candidate has a passion for educational ministry, a commitment to culturally responsive pedagogy and curricula, and a zeal for working with diverse teenagers.\n\nThe Exciting Next Chapter for St. Bernard High School\n\nOver the next several years, St. Bernard High School is embarking on an audacious and exciting re-imagining of what it means to be an effective high school, given the dynamic higher education and economic factors that young people face today.\nThis reimaging is informed by a recently completed strategic plan that calls for a best-in-sector approach to instruction, curriculum, co-curricular programs, and a rich, robust student life that promises to position St. Bernard High School as one of the pre-eminent schools of choice in the Los Angeles area over the next few years.\nTo learn more about SBHS, please visit our website at www.stbernardhs.org.\n\nJOB DUTIES\n\nImplements the USCCB Curricular Framework curriculum as indicated for each course\nPromotes a classroom environment that is conducive to individualized and/or small-group instruction and student learning\nDevelops lesson plans and instructional materials for Religious Studies and translates lesson plans into learning experiences to develop pertinent sequential assignments, challenge students, and best utilize the available time for instruction\nDesigns learning activities to demonstrate the relevance of the Faith to everyday life, with a particular focus on developing habits of mind that are transferrable beyond Religious Studies class\nConducts ongoing standards-aligned formative assessments of student learning and progress, and modifies instructional methods to fit individual student’s needs, and conducts individual and small group instruction as needed\nUses Assessment of Religious Knowledge (ARK) and/or other normed data on student learning to shift practice, if needed, to better serve the learning needs of our student\nContinues to acquire professional knowledge and learn of current developments in the educational field by attending seminars, workshops, or professional meetings or by conducting research\nEncourages parental involvement in students’ education and ensures effective communication with students and parents\nCoordinates with other professional staff members, especially within grade level, and participates in faculty meetings and committees\nFunction as a role model by motivating students to maximize their potential while maintaining approachability.\nAttend school events to understand better student interests and personalities outside of the regular classroom, build strong mentoring relationships with students\nParticipates in all school retreats\nPerform other duties and tasks as assigned\nRequirements\n\nREQUIREMENTS\n\nBachelor’s Degree required\nPracticing Catholic with an active sacramental and faith life and in good standing with the Church\nAbility to effectively communicate in oral and written form.\nMust demonstrate sensitivity towards students from diverse cultural and socio-economic backgrounds.\nAbility to communicate effectively and appropriately with teenagers and their parents.\nHas – or is working toward (or willing to begin) religious certification\nReligion Certification is renewed every five years\n\nApplication Process\n\nQualified applicants are encouraged to email to SBHS Principal Austin Jackson (ajackson@stbernardhs.org) the following:\n\nSubject: “Campus Minister Open Position”\n\nCover letter discussing how qualifications and experience translate to potential success at SBHS (please include previous English courses taught).\nResume/CV including three professional references\n\nWage Range\nThe rate of pay offered to the selected candidate is based on internal pay policy and budget. New hires are commonly paid at the minimum of the wage range or within the lower part of the range. We consider a number of factors when making compensation decisions including, but not limited to, skill sets, experience, training and other department needs.",
                "semanticSegments": []
            }
        }
    }
]
```

## 📋 Enhanced Output Structure

### Company Details Output (New Section)

```
"companyDetails": {
    "aboutSectionViewModel": {
        "aboutCeo": {
            "name": "Sophie Bellon",
            "photoUrls": {
                "48px": "https://...photo48.jpg",
                "96px": "https://...photo96.jpg",
                "512px": "https://...photo512.jpg"
            }
        },
        "aboutCompany": {
            "founded": 1966,
            "revenue": "RRv1_OVER_10B",
            "employeeRange": "ERv1_10000_PLUS",
            "industry": "Catering & Verpflegungsdienstleistungen",
            "description": "Die Sodexo Group...",
            "headquarters": "Issy-les-Moulineaux"
        }
    },
    "jobsSectionViewModel": {
        "totalJobCount": 65,
        "jobCategories": [
            {
                "displayName": "Reinigungsdienste",
                "jobCount": 47,
                "key": "sanitation"
            }
        ],
        "activeListings": [
            {
                "title": "Reinigungskraft",
                "location": "Wien, W",
                "jobTypes": ["Teilzeit"],
                "postDate": "vor 30+ Tagen"
            }
        ]
    }
}
```

### New Output Fields Explanation

- **CEO Details**:

- Name and multiple resolution photos
- Executive leadership insights
- **Company Metadata**:

- Founding year and revenue bracket
- Employee count range and industry classification
- Physical headquarters location
- **Organizational Insights**:

- Job distribution by category
- Geographic presence analysis
- Active job postings catalog

## Benefits (Enhanced)

- **Competitive Analysis**: Compare company hiring patterns and organizational structures
- **Talent Acquisition**: Identify companies with high hiring activity in specific sectors
- **Market Research**: Analyze industry distributions and company growth indicators
- **Leadership Networking**: Access CEO and executive team information

## Support

- Me: [https://muhamed-didovic.github.io/](https://muhamed-didovic.github.io/)
- [Report an issue](https://console.apify.com/actors/BHmW0fR31G1EdI2B2#/issues)
- [Share your experience](https://console.apify.com/actors/BHmW0fR31G1EdI2B2#/issues)
- Request customization: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.co)
- If you need more results from Google Search (can only get ~400 results per search) email me: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)
- If you need anything else scraped, or this actor customized email me: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)
- If you'd like an API of this service (no apify fee, just usage fee for the API), contact me: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)