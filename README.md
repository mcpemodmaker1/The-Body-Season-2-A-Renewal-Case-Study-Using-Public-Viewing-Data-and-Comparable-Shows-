# The-Body-Season-2-A-Renewal-Case-Study-Using-Public-Viewing-Data-and-Comparable-Shows-
Public viewing data, comparable-show benchmarks, and audience signals to recommend whether Netflix should renew The Body.

## Question
*The Body* premiered on Netflix on Nov 11, 2026. As of Dec 1, 2026, Netflix has not announced a renewal. Based on public data, comparing it with other shows, and audience feedback does it look like a show worth renewing?

## Recommendation based on dataset analysis:
**Renew, with moderate confidence.**
- 20.3M views in its first 19 days (5.1M, 9.5M, 5.7M by week), and No. 1 on Netflix's English TV chart in its first full week.
- Among the closest comparables (Mystery-tagged, 20M+ views), 4 of the 5 with a clear outcome were renewed.
- About 70% of comparable scripted shows with a clear outcome were renewed.

## Recommendation based on secondary audience reception: 
- The Body Instagram account: 521K followers.
- Across 23 posts on Netflix Instagram about The Body, I recorded, the median was about 137K likes (range 21K–1.9M).
- The 1.9M mark being the trailer post on instagram.
Both lead actresses have gained at least 1M followers on instagram, since the premiere.
The show's X (Twitter) updates account has 31K followers
TikTok (as of Dec 1, 2026): #thebody has 246K posts, some room for error as this # is general and can include other miscellaneous videos.
Cast hashtags are more specific: #anyalise (31.2K), #anyabutler (45.4K), #elisezakaria (6.1K). 
These numbers suggest strong audience interest as a supportive note for the data analysis work. 
  

Main risks: views fell 40% in week 3, and I have no cost or completion data.

## Method
1. Loaded five Netflix "What We Watched" half-year reports (2024 H1 – 2026 H1) and kept Season 1 launches with 1M+ views (417 launches).
2. Matched each show to TMDB for network, genres, seasons and status (410 matched; 305 on Netflix and not documentaries).
3. Labeled outcomes from TMDB: renewed (2+ seasons), canceled, ambiguous (1 season, ended), undecided.
4. Tested whether views separate renewed from canceled shows, then built a set of 88 comparable scripted Drama/Mystery/Crime shows with 6M+ views.

## Key findings
- Views overlap heavily between renewed and canceled shows (median 14.8M vs 14.1M for scripted shows), so views alone don't predict or show trend towards renewal.
- Of the 88 comparables: 31 renewed, 14 canceled, 26 ambiguous, 17 undecided.

## Limitations
- Public data only: no cost, completion, or internal Netflix data.
- Outcome labels come from TMDB and are approximate; some shows are too new to judge.
- Only shows with 1M+ views are included, and the "scripted" filter is my own judgment.
- Social media signals (Instagram, TikTok) were collected by hand and not compared to other shows, so they're context only.
- This shows association, not why Netflix makes its decisions.

## Data
Netflix data: 

-
https://assets.ctfassets.net/4cd45et68cgf/2PoZlfdc46dH2gQvI8eUzI/9db5840720c47acfcf7b89ffe2402860/What_We_Watched_A_Netflix_Engagement_Report_2024Jan-Jun.xlsx
- https://assets.ctfassets.net/4cd45et68cgf/6XSmoEjBjVMPRtYybT9d1E/8c0b0b2645b8712d5597b0bdbe0d64e2/What_We_Watched_A_Netflix_Engagement_Report_2024Jul-Dec.xlsx
- https://assets.ctfassets.net/4cd45et68cgf/mplcXj5ulHDfbCPCr0f0I/5dbb6ec09f03df89706476e380e9b8bd/What_We_Watched_A_Netflix_Engagement_Report_2025Jan-Jun.xlsx
- https://assets.ctfassets.net/4cd45et68cgf/2vdDPGLKA0XX2cjF2APJFn/7f1c367b39ed73a6a588751d3c5d0252/What_We_Watched_A_Netflix_Engagement_Report_2025Jul-Dec__6_.xlsx
- https://assets.ctfassets.net/4cd45et68cgf/40WGcHJa9vRua31kU6Gbz5/43b15c7fbd6924392fc80e885839e39f/Netflix-s_What_We_Watched_Report_2026Jan-Jun__1_.xlsx

TMDB data: 
-
https://github.com/mcpemodmaker1/The-Body-Season-2-A-Renewal-Case-Study-Using-Public-Viewing-Data-and-Comparable-Shows-/blob/main/launches_with_tmdb.csv

## Files
- full analysis: https://github.com/mcpemodmaker1/The-Body-Season-2-A-Renewal-Case-Study-Using-Public-Viewing-Data-and-Comparable-Shows-/blob/main/netflix_renewal_analysis.ipynb
  
- the 88 comparable shows: https://github.com/mcpemodmaker1/The-Body-Season-2-A-Renewal-Case-Study-Using-Public-Viewing-Data-and-Comparable-Shows-/blob/main/comparables.csv

  This product uses the TMDB API but is not endorsed or certified by TMDB
  
  AI assistance was used in this project to narrow down dataset and code for specific relevant data. 
