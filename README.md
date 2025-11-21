# Sentiment-Analysis_1
1. Introduction

For this project, I worked on a real-world dataset of ChatGPT reviews.
The main goal was to understand user sentiment, common issues, and how these sentiments change over time.

The dataset contains four main columns:
Review ID – a unique identifier for each review,
Review – the text feedback from the user,
Ratings – a numeric rating from 0 to 5, and
Review Date – the date when the review was posted.

2. Basic Exploration

First, I imported the data using Pandas and checked for missing values in the Review column.
Then I converted the Review Date column into a proper datetime format so that I can do time-series analysis later.

I also plotted the distribution of ratings. This helped me quickly see how many 1-star, 2-star, 3-star, 4-star and 5-star reviews there are.


3. Sentiment Analysis

Next, I performed a simple sentiment analysis using the ratings.
I defined:

Ratings 4 and 5 as Positive,

Rating 3 as Neutral,

Ratings 0, 1 and 2 as Negative.

I created a new column called Sentiment in the dataframe based on these rules.
Then I counted how many reviews fall into each category and plotted a bar chart of sentiment distribution.


4. Issue Identification from Negative Reviews

After that, I focused only on the negative reviews, because they tell us what users are unhappy about.
I combined all negative review texts into one large string and then split it into individual words.

I removed common stopwords like “the”, “and”, “this” and also words like “chatgpt” and “ai” because they are not useful as issues.
Then I counted the most frequent remaining words.

From these top words, we can infer the main problem areas. For example:

Words like “slow” or “lag” indicate performance issues.

Words like “incorrect”, “wrong”, “answer” point to accuracy / quality issues.

Words like “update”, “version”, “plus”, “free” indicate pricing or version-related frustrations.

This gives us a qualitative understanding of what negative users are complaining about.

5. Time-Series Analysis

Finally, I did a time-series analysis to see how sentiment and ratings evolve over time.
I set the Review Date column as the index and then grouped the data by month.

For each month, I counted how many positive, neutral, and negative reviews there were.
I plotted these counts as a line graph, so we can see if there is any spike in negative reviews or improvements over time.

I also calculated the average rating per month and plotted it.
This shows whether the overall satisfaction is going up, going down, or staying stable over time.



6. Conclusion

To summarize, in this project I:

Loaded and cleaned the ChatGPT review dataset,

Classified reviews into Positive, Neutral, and Negative based on ratings,

Identified key issues by analyzing the text of negative reviews, and

Used time-series analysis to see how user sentiment changes over time.

This type of analysis can help product teams understand user satisfaction, track the impact of new updates, and prioritize which issues they should fix first.
