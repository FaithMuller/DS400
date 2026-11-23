# DS 400 Bayesian Statistics – Final Project Proposal

**Name: Faith Kuuipo Muller**

**Date: Nov 19, 2026**

------------------------------------------------------------------------

Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at flight loads" is too vague, but "I'll model the relationship between ticket price and available seats 2 days before departure" is better.

Download this file and add it to your DS400 Repository, then edit right in the github browser or in R Studio.

------------------------------------------------------------------------

## 1. My research question

What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.

<!-- Write your answer below this line -->

What ocean conditions (water depth, distance to port, sea surface temperature, and dissolved oxygen) help predict where fishing vessels fish in the Marshall Islands' ocean area (EEZ), based on average yearly fishing from 2017 to 2025?

Hypothesis: Warmer spots are more likely to be the hot spots and spots closer to port since tuna gather in warm water and boats save fuel fishing close by.

------------------------------------------------------------------------

## 2. The dataset(s) I will use to approach my research question

List each dataset and where it comes from (agency, website, link). Note the format (ex .csv)

<!-- Write your answer below this line -->

- Fishing efforts: [Global Fishing Watch](https://globalfishingwatch.org), Raster

- Ocean Boundary (EEZ): [Flanders Marine Institute (VLIZ)](https://www.marineregions.org/downloads.php), Shapefile

- Water depth: [General Bathymetric Chart of the Oceans (GEBCO)](https://www.gebco.net), raster

- Distance to port: calculated with the ['oceandatr'](https://emlab-ucsb.github.io/oceandatr/) package, raster

- Water temperature and dissolve oxygen: [Bio-Oracle](https://www.bio-oracle.org), raster

------------------------------------------------------------------------

## 3. The specific bayesian model I will use to answer my research questions

What methods will you actually run? For example, bayesian logistic regression, naive bayes,  etc.

<!-- Write your answer below this line -->

I will use Bayesian logistic regression:

- Outcome: does this ocean spot have fishing? (yes or no)

- Predictors: water depth, distance to port, water temperature, and oxygen

1.  Create the model and choose priors
2.  Check that the model fits the data
3.  Test how well it predicts fishing spots
4.  Make a map showing the chance of fishing in each spot

------------------------------------------------------------------------

## 4. 3-5 peer-reviewed publications or news articles surrounding my research question

Give the link below. Add a sentence or two on why each source is relevant to your project.

1.  <https://www.bayesrulesbook.com>

This is our class textbook and in the logistic regression chapter showsthe method I will be using to predict whether a spot has fishing activity.

2.  <https://emlab-ucsb.github.io/oceandatr/articles/fishing_prediction.html>

This tutorial predicts fishing will help me build my project by using the same data and ocean conditions.

3.  <https://mail.tunaresearch.org/reprints/Science_Kroodsma_et_al_2018.pdf>

This paper explains how Global Fishing Watch tracks fishing vessels with satellite.

4.  <https://repository.library.noaa.gov/view/noaa/71287/noaa_71287_DS1.pdf>

This case study looked at how fishing vessels choose the areas to fish, including distance to port, which will support my hypothesis.

5.  <https://spccfpstore1.blob.core.windows.net/digitallibrary-docs/files/fc/fc9f6f2a8b3dcf08a6ca7bf9a7171aa8.pdf>

This report explains how water temperature affects tuna fishing in the Marshall Islands, another article that supports my hypothesis.

------------------------------------------------------------------------
