### Predicting 2010s Country Chart Performance

#### Anna Bello and Isabella McSweeney

#### Overview

For our final project, we decided to create a model that predicts songs' performance on the country charts from 2013-19. Our key predictors were the number of writers and producers, and the presence of common keywords in song titles. Our data came from the "[Country Music Lyrics](https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-08-25)" dataset included in TidyTuesday, and yearly country music charts scraped from [Playback.fm](https://playback.fm/charts/country).

#### Repository Organization

- *Data Analysis*

  - Cleaning and Exploration: Combining TidyTuesday and chart data, creating additional variables, and exploring trends in the data

  - Predictive Models: Building 4 models from the training set, evaluation metrics, and the final model used on testing data

  - *Datasets*

    - Country_Charts: Data imported from Playback.fm

    - country_clean: Adding variables to the TidyTuesday dataset

    - country_final: Combining TidyTuesday and charts data
