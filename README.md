# Economic indicators and recorded state-based violence, 1990–2024

[economic-data.json](economic-data.json) contains 105 annual observations for Ukraine, Iraq and Sri Lanka. Each row is a country and year. Missing values are null.

## Sources and calculations

- World Bank, World Development Indicators, November 2026 release. [Real GDP per person](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD) is in constant 2015 US dollars. Each country's index is relative to its own 2000 value. Annual growth is the percentage change from the previous year.
- [Consumer price inflation](https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG) and [real export growth](https://data.worldbank.org/indicator/NE.EXP.GNFS.KD.ZG) are World Bank annual percentage rates. Inflation bands group these rates and inflationRising compares consecutive years.
- Uppsala Conflict Data Program, [Organized Violence Country-Year dataset 26.1](https://ucdp.uu.se/downloads/organizedviolencecy/UCDP_OrganizedViolenceCY_Codebook_261.pdf). The violence field uses sb_exist to indicate recorded state-based violence within a country's borders. It does not measure conflict intensity. See Sundberg and Melander (2013), [Introducing the UCDP Georeferenced Event Dataset](https://doi.org/10.1177/0022343313484347).

Source data downloaded 10 December 2026. The index, annual output growth, bands and comparison flags are derived for this project.
