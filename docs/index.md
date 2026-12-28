# Video Games Sales Data Analysis

<p align ="center">
   <img src = "images/video.jpg" width="1000" 
     height="450">
</p>

Analyzed historical video game sales, platform performance, genre trends, regional preferences, and review data to identify patterns associated with game sales and inform marketing campaign planning for 2017.

## [Detailed Project Link](https://nbviewer.org/github/Emmanuel-Nti/video_games_sales_analysis/blob/master/Video_Games_Sales_Analysis_Nti.ipynb)

#### How I Approached the Project
- Imported the data and relevant Python libraries.
- Cleaned and preprocessed the data, including handling missing values and converting variables to appropriate data types.
- Analyzed historical game releases and platform performance:
  - Number of games released by year.
  - Platform release patterns and observed sales duration.
  - Total and average sales across platforms.
- Selected data from 2010 onwards for the main platform and market analysis, using historical trends to inform a hypothetical 2017 marketing plan.
- Analyzed game performance:
  - Total and average sales by genre.
  - Relationships between professional and user review scores and game sales.
  - Regional platform and genre preferences.
  - Sales patterns across ESRB rating categories.
- Created user profiles for North America, Europe, and Japan.
- Formulated and tested statistical hypotheses comparing average user ratings across platforms and genres.
- Summarized findings and developed recommendations for regional marketing and product planning.

#### Number of Games Released in a Year

The number of game releases increased substantially from the mid-1990s, with more than 100 games released annually from 1994 to 2016. Releases peaked in 2008 and began declining from 2010 onwards.

<p align ="center">
   <img src = "images/lollypop.PNG">
</p>

#### Platform Sales (2010–2016)

PS3 and X360 recorded the highest cumulative sales among the platforms analyzed from 2010 onwards. Platform sales varied across regions, highlighting differences in market preferences.

<p align ="center">
   <img src = "images/platforms.PNG">
</p>

#### General Findings

- Game releases expanded substantially from the mid-1990s, with more than 100 games released annually between 1994 and 2016. The number of releases peaked in 2008 and declined from 2010 onwards.
- The average observed platform sales duration was approximately eight years in the dataset, while Atari 2600 had the longest recorded span at 35 years. These figures reflect observed historical data rather than a fixed platform lifecycle.
- From 2010 onwards, PS3 and X360 recorded the highest cumulative sales overall among the platforms analyzed.
- Regional platform preferences differed: X360 led sales in North America, followed by PS3; PS3 led in Europe, followed by X360; and Nintendo 3DS led in Japan, followed by PS3.
- Average sales per game varied across platforms and remained below approximately $1 million. PS4 had the highest average sales per title at approximately $0.80 million, while GBA had the lowest at approximately $0.05 million.
- Action generated the highest cumulative sales by genre, at approximately $700 million, while Shooter recorded the highest average sales per game. Puzzle was among the lowest-performing genres by sales.
- Regional genre preferences varied: Action and Shooter led sales in Europe and North America, while Role-Playing and Action were the leading genres in Japan.
- For PS3, X360, XOne, and PS4, critic scores showed positive and statistically significant correlations with game sales. User scores showed positive or negligible correlations that were not statistically significant in the reported tests. These relationships indicate association, not causation.
- Average sales varied across ESRB rating categories and regions. Mature-rated games recorded the highest average sales in Europe and North America, while Everyone-rated games recorded the highest average sales in Japan. These descriptive differences do not establish that ratings caused differences in sales.
- The comparison of average user ratings between Xbox One and PC found no statistically significant difference (p = 0.9115). This does not establish that the average ratings were identical.
- The comparison of average user ratings between Action and Sports genres found a statistically significant difference (p = 0.0015).

#### Recommendations

- For the historical 2017 planning context, use regional platform sales patterns to guide marketing allocation: PS3 and X360 in Europe and North America, and Nintendo 3DS and PS3 in Japan.
- Consider regional genre preferences when planning game portfolios and marketing campaigns, distinguishing Action's stronger cumulative sales from Shooter's higher average sales per game.
- Incorporate professional critic scores as one of several indicators when evaluating potential game performance, while recognizing that the observed correlation with sales does not establish a causal relationship.
- Use regional sales differences across ESRB rating categories as a descriptive input for market segmentation, without assuming that ratings directly determine sales performance.
- Monitor platform and genre sales trends when planning marketing investment, and refresh the historical data before applying these findings to periods beyond the original 2017 planning context.

#### Software and Tools

![](https://img.shields.io/badge/Python-Pandas-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Numpy-Seaborn-informational?style=flat&color=2bbc8a)
![](https://img.shields.io/badge/Scipy-Requests-informational?style=flat&color=2bbc8a)
