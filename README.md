# ECO346 Assignment 2 — FA24-BED-001 (Section A)

Language: Python (Jupyter). Code: `code/`. Figures: `figures/`.
Countries: Cameroon (focus), Philippines, Iceland, Qatar, Korea Rep., Pakistan.

## Question 1
World ranks of Cameroon (I1 / I2 / I3): 122 / 116 / 121
the three indexes give slightly different rankings for cameroon. in I1, cameroon is ranked 122nd, while in I2 it is 116th and in I3 it is 121st out of 137 countries. the main difference is in the way the indicators are combined. I1 uses the arithmetic mean of five indicators, while I2 uses the geometric mean of the same five indicators. I3 also uses the arithmetic mean but includes female labour force participation as an additional indicator. the geometric mean gives more importance to weaker scores, which is why its ranking can be different. one limitation is that these indexes only include selected indicators, so they cannot show every aspect of a country's development.

## Question 2
Least correlated indicator: lfp_female

female labour force participation is the least correlated indicator with the other indicators, with an average absolute spearman correlation of around 0.044. this means its relationship with the other development indicators is quite weak. qatar is one country that stands out from the general pattern because it has very high income, life expectancy and internet access, but its tertiary education enrolment is comparatively lower. for figure 2b, i would choose small multiples because they make it easier to compare the profiles of different countries. each country can be viewed separately while keeping the same indicators and scale. this makes it easier to notice differences between countries and see which indicators are higher or lower than the world median.

## Question 3
Base year: 1969
Average annual growth rate, 1950–2022: 1.34

the linear and log scales show economic growth in different ways. the linear scale shows the actual increase in gdp per capita, while the log scale makes percentage or proportional growth easier to understand. for example, the same percentage increase can look different on a normal linear graph. the base year used for cameroon in panel (c) is 1969, and its index value is set to 100 in that year. the average annual growth rate of gdp per capita from 1950 to 2022 is 1.34%. for 2018 to 2022, both the moving average and hp trend show an increasing pattern. however, the moving average is only available up to 2020, while the hp trend continues until 2022. the hp trend gives a smoother view of the overall movement.

## Question 4
Doubling year of Cameroon: 1981
Standard deviation of log GDP per capita across the six countries: 1950 = 1.45, 2022 = 1.37 (population formula)

the six selected countries show a small amount of convergence since 1950 because their standard deviation decreased from 1.45 in 1950 to 1.37 in 2022. however, the world shows the opposite pattern, as its standard deviation increased from 0.93 to 1.27. this means the income differences between our six countries became slightly smaller, while differences across the world increased. the event-time graph shows how gdp per capita changed before and after each country's income doubled compared with its 1950 level. cameroon reached this point in 1981, which is shown as year zero on the graph. it helps us compare the growth patterns of the six countries around their doubling years. one limitation is that only six countries are included, so their results cannot represent the experience of every country in the world.
