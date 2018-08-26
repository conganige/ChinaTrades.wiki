# **Predicting countries’ trade imbalances with China**

Hi there! We want to start off by introducing our members: Rangana Fernando, Zhaorong(Viola) Zhang and Laura Thayn. Laura will be the project coordinator of our team.

We have picked international trade as our area of concentration because international trade has a profound effect on different countries’ economy. We will try to predict countries’ trade balances with China. We hope to summarize characteristics of countries that have a trade surplus or a trade deficit, their trade balance, with China and utilize the results to make predictions about the countries’ future trade balances with China.

## Data

There are many sources of international trade data and country specific factors available. Some useful sources are shown below. We also show the types of data we found at those sites.

* https://wits.worldbank.org - import and export data
* http://fta.mofcom.gov.cn/english/index.shtml - countries with trade agreements with China
* http://unctad.org/en/Pages/statistics.aspx
* http://databank.worldbank.org/data/reports.aspx?source=2&series=NY.GDP.PCAP.CD&country=# GDP, tariff rates, conflict and fragility, foreign direct investments, current account balance
* http://info.worldbank.org/governance/wgi/#home - Worldwide governance indicator, measures for voice and accountability, political stability and absence of violence, government effectiveness, regulatory quality, rule of law, control of corruption
* https://www.wto.org/english/thewto_e/whatis_e/tif_e/org6_e.htm - WTO membership

## Methodology

We will get import and export data from the World Integrated Trade Solution database for the past five to ten-year years and combine it with country specific features from other sources. Some features will be if the country has a trade agreement with China and if the partner country is a member of the WTO. Some

other features are GDP, tariff rates, governance indicators, foreign direct investments, and overall current account balance.

We will build a model in python to characterize countries’ trade balances, either surplus or deficit, with China. We will also try to use these variables or features to predict countries’ future trade balances with China. There are a few possible modeling techniques we will employ. We will perform a cluster analysis to determine characteristics of countries with a surplus or deficit. If a surplus or deficit is a bivariate variable we may use a logistic regression. If we keep balance of trade as a continuous variable, we may use a linear regression. We could also use time series analysis to predict future trade balances based on the trend of prior trade balance values.

## Questions and avenues of exploration

For this project, we need to examine different free trade agreement that countries made with China and document the similarities and discrepancies between different trade documents. Also, we need to evaluate the importance of different countries’ GDPs, tariff rates, conflict and fragility, foreign direct investments, current account balances and take these factors into consideration to classify the characteristics of different trade balances with China. Moreover, we will look into how WTO membership and policies affect trade with China. We will examine if China’s admittance into the WTO in the end of 2001 impacted China’s trade with its trade partners. We will explore if the partner countries’ WTO membership status affects trade with China as well.

***
