# ECO346 Assignment 2 — FA24-BED-001 (Section A)

Language: Python (Jupyter). Code: `code/`. Figures: `figures/`.
Countries: Cameroon (focus), Philippines, Iceland, Qatar, Korea Rep., Pakistan.

## Question 1
World ranks of Cameroon (I1 / I2 / I3): 122 / 116 / 121

The change from I1 to I2 had a bigger effect on Cameroon's ranking than adding another indicator in I3. In I1, Cameroon was ranked 122nd, but with the new formula in I2, it moved up to 116th, a change of 6 places. When female labour force participation was added in I3, the ranking only changed to 121st. However, the results were different for other countries. For example, Pakistan moved 12 places and Iceland 10 places after the indicator was changed. This could be because female labour force participation is not closely related to the other indicators, so it adds another side of development that the index was not measuring before. A league table should not be taken as the full picture of a country's development, because the results depend on which indicators and goalposts are chosen, and rankings cannot explain everything about a country.

## Question 2
Least correlated indicator: lfp_female

lfp_female is the least correlated indicator with the others, with an average absolute spearman correlation of around 0.044. this means female labour force participation measures a different aspect of development and does not move closely with the other indicators. including it in an index can therefore add a separate dimension, although it can also change a country's overall score and ranking. qatar stands out because it has high income, life expectancy and internet access, but comparatively lower tertiary education enrolment. i would choose small multiples for figure 2b because they show each country's indicator profile separately and make it easier to compare scores with the world median. however, they make direct comparisons between all countries a little harder because the viewer has to move between separate panels. they also take more effort to notice small differences across indicators.

## Question 3
Base year: 1969
Average annual growth rate, 1950–2022: 1.34

i think panel (b), the log scale, gives a truer picture of cameroon's long-term economic growth because it makes percentage changes easier to compare over time. panel (a), the linear scale, is still useful for seeing the actual changes in gdp per capita, but earlier values look compressed because they were much lower. i chose 1969 as the base year because it gives a reference point within the time period and allows us to see how cameroon's gdp per capita changed before and after that year. its index value is set to 100. from 1950 to 2022, the average annual growth rate was 1.34%. in 2021 and 2022, the five-year centered moving average has no values because it needs two future years to calculate the average, which are not available at the end of the data. the hp trend can still provide estimates up to 2022, although its endpoint estimates can be less reliable because there are no future observations.

## Question 4
Doubling year of Cameroon: 1981
Standard deviation of log GDP per capita across the six countries: 1950 = 1.45, 2022 = 1.37 (population formula)

our six countries show slight convergence because the standard deviation of log gdp per capita fell from 1.45 in 1950 to 1.37 in 2022. however, the world moved in the opposite direction, with its standard deviation rising from 0.93 to 1.27, showing greater income differences across countries. figure 4a shows the overall gdp per capita trajectories over calendar years, while figure 4b gives another view by setting each country's doubling year as year zero. this makes it easier to compare how countries performed before and after their gdp per capita doubled, even though they reached that point in different years. cameroon doubled its 1950 gdp per capita level in 1981. one limitation is that our group contains only six selected countries: cameroon, philippines, iceland, qatar, south korea and pakistan. they have very different starting income levels and economic conditions, and they are not a random or representative sample of the world. therefore, their convergence pattern cannot be used to describe all countries.
