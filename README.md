# Video Game Sales & Market Analysis

## Overview

In this project, I analyzed historical video game sales data available through 2016 to identify patterns associated with commercial success and support campaign planning for 2017.

I examined platform life cycles, global sales, genre performance, regional preferences, ESRB ratings, critic and user scores, and statistical differences between selected groups.

## Business Objective

The online game retailer Ice needed to identify patterns that could help distinguish potentially successful games and improve advertising decisions for the following year.

My analysis focused on three main questions:

1. Which platform and genre patterns are most relevant when evaluating commercial potential?
2. How do customer preferences differ across North America, Europe, and Japan?
3. Do selected platform and genre groups show statistically significant differences in user ratings?

## Tools

`Python` `Pandas` `NumPy` `Matplotlib` `SciPy` `Jupyter Notebook` `EDA` `Data Visualization` `Statistical Analysis` `Hypothesis Testing`

## Dataset

I worked with historical video game data through 2016, including game titles, platforms, release years, genres, regional sales, critic scores, user scores, and ESRB age ratings.

Regional sales are expressed in millions of units.

## Analysis Process

I prepared the data by standardizing column names, converting release years and user scores to appropriate numeric types, handling unusable values, and calculating global sales for each game.

I then analyzed:

- game releases over time;
- cumulative sales by platform;
- platform life cycles;
- sales trends from 2012 through 2016;
- sales distributions across major platforms;
- the relationship between reviews and sales;
- sales of the same games across PS3 and Xbox 360;
- genre performance;
- regional platform and genre preferences;
- ESRB rating patterns;
- statistical differences in user ratings.

## Key Findings

### Platform Performance

Across the full historical dataset, **PS2** had the highest cumulative platform sales at **1,233.56 million units**, followed by **Xbox 360 (961.24)**, **PS3 (931.34)**, **Wii (891.18)**, and **Nintendo DS (802.78)**.

However, I found that historical leadership does not necessarily indicate future potential. Several previously successful platforms had no sales in the final three years of the dataset.

The 2012–2016 analysis also showed broad decline among established active platforms. PS3 declined from **107.36 million units in 2012** to **3.60 million in 2016**, while Xbox 360 declined from **99.74** to **1.52 million**. Nintendo 3DS remained comparatively stronger in 2016 at **15.14 million units**.

### Genre Performance

**Action** had the highest cumulative genre sales at **1,716.52 million units**.

Other leading genres included:

- **Sports:** 1,309.67 million
- **Shooter:** 1,041.36 million
- **Role-Playing:** 931.08 million

I also observed substantial variation within every genre, indicating that blockbuster titles can strongly influence total performance.

### Regional Differences

Platform preferences varied significantly across regions:

- **North America:** Xbox 360 led with 595.74 million units.
- **Europe:** PS2 led with 332.63 million units.
- **Japan:** Nintendo DS led with 175.02 million units.

Genre preferences also differed. **Action** led in North America and Europe, while **Role-Playing** was the strongest genre in Japan.

### ESRB Ratings

Games rated **E (Everyone)** generated the highest cumulative sales in North America, Europe, and Japan. T and M ratings were also important, but their relative positions varied by region.

### Reviews and Sales

For PS3 games, I found that critic scores had a somewhat stronger relationship with sales than user scores. However, neither type of review was strong enough to explain commercial performance on its own.

## Hypothesis Testing

### Xbox One vs. PC

I tested whether average user ratings for Xbox One and PC were equal.

The original test produced a p-value below **0.0001**, so I rejected the null hypothesis and found statistically significant evidence that the average user ratings differ.

### Action vs. Sports

I also tested whether average user ratings for Action and Sports games were equal.

The p-value was approximately **0.0737**, which is above the 0.05 significance level. I therefore failed to reject the null hypothesis and did not find sufficient evidence of a difference in average user ratings between the two genres.

## Conclusion:

I found that commercial success in the video game market is influenced by multiple factors rather than a single variable.

Platform life cycles and recent sales trends are especially important because historically dominant platforms can quickly lose relevance. Genre performance and regional preferences also vary substantially, which means advertising decisions should account for the target market rather than relying only on global totals.

Action, Sports, and Shooter were historically strong genres, while Japan showed a distinct preference for Role-Playing games. ESRB ratings helped describe market composition, but review scores alone were not strong predictors of sales.

Overall, I would use recent platform momentum, genre performance, regional preferences, and market life-cycle information together when identifying games with stronger potential for a 2017 advertising campaign.
