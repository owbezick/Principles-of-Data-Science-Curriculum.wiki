# Data Wrangling and Visualization
On this page, there are resources for learning the basics of wrangling data and visualizing it to glean hidden insights. You will be able to go from a messy dataset that cannot be visualized well, to a clean data set that you can visualize in many different ways to illustrate insight in the data.

We are going to use RStudio's chief scientist Hadley Wickham's book [R for Data Science](https://r4ds.had.co.nz/) in this section. This book is phenomenal. It covers how to get your data into R, get it into the most useful structure, transform it, visualizze it and model it. In this book, you will find a practicum of skills for data science. We will be highlighting the ones that we have found the best for streamlining the process, but we encourage you to read further than what we suggest! The book utilizes package in the [Tidyverse](https://www.tidyverse.org/), which is "opinionated collection of R packages designed for data science," and we will be using some of them, too.

## Visualizing Data
Typically, one would start with messy data, clean it, and then visualize it; However, to start, we are going to visualize clean data to get a hold on what can be done, and then get our hands dirty with data.

R has several packages for creating graphs, but on this page, we are going to focus on **ggplot2**. It is included in the TidyVerse and is relatively intuitive and manageable. You provide the data, tell ggplot2 how to map variables to aesthetics, what graphical primitives to use, and it takes care of the details.

[R for Data Science, chapter 3: Data visualization](https://r4ds.had.co.nz/data-visualisation.html) focuses on, you guessed it, data visualization! In this chapter you will answer the question: "Do cars with big engines use more fuel than cars with small engines? You probably already have an answer, but try to make your answer precise. What does the relationship between engine size and fuel efficiency look like? Is it positive? Negative? Linear? Nonlinear?" 

We suggest reading the entirety of this chapter. It's a big one. Also, **code along with Hadley and do the exercises**. Trust us when we say that is the only way this information will stick with you and you will also gain a nice repository of work to look at when you want to graph something on your own.

After reading and completing the exercises, check your answers [here](https://jrnold.github.io/r4ds-exercise-solutions/data-visualisation.html). 

### Going further:
If you want to dive deeper into the world of **ggplot2**, try [this](https://r4ds.had.co.nz/graphics-for-communication.html) exercise to sharpen your skills

If you want to check out some other packages for graphing data, check our resources page!

## Data
Visualization is an important tool to gain insight on the data, because it is unlikely that you get the data in exactly the right form for your analysis. Often you’ll need to create some new variables or summaries, or even rename the variables or reorder the observations in order to make the data trends more clear. This chapter will teach out how to transform data using the **dplyr** package, so you can do everything we just described and more!

Tasks:
* Read [R for Data Science, chapter 5: Data Transformation](https://r4ds.had.co.nz/transform.html)
* After reading and completing the exercises, check your answers [here](https://jrnold.github.io/r4ds-exercise-solutions/transform.html)


Additionally, you’ll learn about data wrangling, which includes importing your data, tidying it up, and transforming it for your analysis.  Data wrangling is very important: without it you can’t work with your own data! While we've already touched on data transformation, in this section you'll have the option to learn more about ways to clean up the data for downstream use, such as answering an analytical question.

Tasks:
* Read [R for Data Science, chapter 10: Tibbles](https://r4ds.had.co.nz/tibbles.html), and check your work from the exercises [here](https://jrnold.github.io/r4ds-exercise-solutions/tibbles.html)
* Read [R for Data Science, chapter 11: Data Import](https://r4ds.had.co.nz/data-import.html), and check your work from the exercises [here](https://jrnold.github.io/r4ds-exercise-solutions/data-import.html)
* Read [R for Data Science, chapter 12: Tidy Data](https://r4ds.had.co.nz/tidy-data.html), and check your work from the exercises [here](https://jrnold.github.io/r4ds-exercise-solutions/tidy-data.html)
* Read [R for Data Science, chapter 16: Dates and Times](https://r4ds.had.co.nz/dates-and-times.html), and check your work from the exercises [here](https://jrnold.github.io/r4ds-exercise-solutions/dates-and-times.html)
* Optional: if you want to dive deeper into techniques to wrangle with data, read chapters [13: Relational Data](https://r4ds.had.co.nz/relational-data.html), [14: Strings](https://r4ds.had.co.nz/strings.html), and [15: Factors](https://r4ds.had.co.nz/factors.html)


## Activities
* [Map Activity](https://github.com/owbezick/Principles-of-Data-Science-Curriculum/blob/master/Activities/Map%20Activity/map_activity.pdf)
* [Graph Network Activity](https://github.com/owbezick/Principles-of-Data-Science-Curriculum/blob/master/Activities/Graph%20Network%20Activity/graph_networks.pdf)