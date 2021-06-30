The first section of Chapter 1 presents information on Life Expectancy in the Americas. We downloaded the Life Expectancy data from the World health Organisation Global Health Observatory.
___

These first 5 algorithms prepare the life expectancy data for analysis.
<details><summary> 

**_(ap200-life-global.do)_<br>Load and prepare global lifetable dataset**</summary><blockquote>

input dataset: 
- lifetable-2019-global.csv  
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**_(ap210-life-whoregions.do)_<br>Load and prepare WHO regions lifetable datasets**</summary><blockquote>
 
- lifetable-2019-<region>.csv (africa, americas, eastern-mediterranean, europe, south-east-asia, western pacific) 
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**_(ap220-life-wbregions.do)_<br>Load and prepare WB income groups lifetable datasets**</summary><blockquote>
 
input dataset: 
- lifetable-2019-<region>.csv (low-income, low-middle-income, upper-middle-income, high-income) 
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**_(ap230-life-country.do)_<br>Load and prepare country-level lifetable datasets for the Americas only**</summary><blockquote>

input dataset: 
- lifetable-2019-<country>.csv, where countries are:
- antigua
- argentina 
- bahamas 
- barbados
- belize
- bolivia
- brazil
- canada
- chile
- colombia
- costarica
- cuba
- dominican republic
- ecuador
- el salvador
- grenada
- guatemala
- guyana
- haiti
- honduras
- jamaica
- mexico
- nicaragua
- panama
- paraguay
- peru
- st lucia
- st vincent
- suriname
- trinidad
- uruguay
- usa 

> Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
> Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**_(ap240-life-join.do)_<br>Join the global, regional, and country-level life expectancy datasets**</summary><blockquote>

input datasets: 
- lifetable-2019-<country>.csv (Countries of the Americas)
- lifetable-2019-<region>.csv (low-income, low-middle-income, upper-middle-income, high-income) 
- lifetable-2019-<region>.csv (africa, americas, eastern-mediterranean, europe, south-east-asia, western pacific) 
- lifetable-2019-global.csv  

The final LE dataset becomes
- americas-ex0.dta

</blockquote></details> 


<details><summary> 

**_(ap250-life-hale-country.do)_<br>Prepare country-level HALE dataset in preparation for graphing**</summary><blockquote>

input datasets: 
- hale-2019-country.csv

The final LE dataset becomes
- who-hale-2019-country.dta

</blockquote></details> 





<details><summary> 

**_(ap260-life-hale-country.do)_<br>Prepare regional HALE dataset in preparation for graphing**</summary><blockquote>

input datasets: 
- hale-2019-region.csv

The final LE dataset becomes
- who-hale-2019-regions.dta

</blockquote></details> 

---

Next, we produce life expectancy graphics and accompanying metrics.

<details><summary> 

**_(chap1-life-010-stats)_<br>Basic Life Expectancy at birth summary by regions for 2000, 2005, 2010, 2015, 2019**</summary><blockquote>

input dataset: 
- who-lifetable-2019-all.dta

</blockquote></details>  

<details><summary> 

**_(chap1-life-020-choropleth)_<br>Choropleth maps of LE0 in 2000 and in 2019**</summary><blockquote>

input datasets: 
- americas-ex0-full.dta
- Americas / Caribbean shapefiles from:
- https://hub.arcgis.com/datasets/UIA::uia-world-countries-boundaries/explore?location=-2.688200%2C0.000000%2C1.54

</blockquote></details>  

<details><summary> 

**_(chap1-life-030-panel.do)_<br>Panel Graphic of life expectancy (LE) and Healthy Life Expectancy (HALE) over time for EIGHT subregions of the Americas**</summary><blockquote>

input dataset: 
- who-lifetable-2019-all.dta
- who-hale-2019-regions.dta
This graphic is not used. It combines graphs for LE/HALE at birth (top panel set) and LE/HALE at 60 years of age (lower panel set)

</blockquote></details>  

<details><summary> 

**_(chap1-life-040-panel-birth.do)_<br>Panel Graphic of life expectancy (LE) and Healthy Life Expectancy (HALE) AT BIRTH over time for EIGHT subregions of the Americas**</summary><blockquote>

input dataset: 
- who-lifetable-2019-all.dta
- who-hale-2019-regions.dta

</blockquote></details>  

<details><summary> 

**_(chap1-life-050-panel-elderly.do)_<br>Panel Graphic of life expectancy (LE) and Healthy Life Expectancy (HALE) AT 60 YEARS over time for EIGHT subregions of the Americas**</summary><blockquote>

input dataset: 
- who-lifetable-2019-all.dta
- who-hale-2019-regions.dta

</blockquote></details>  

<details><summary> 

**_(chap1-life-060-stats2.do)_<br>Creates most of the metrics we quote in the text associated with the LIFE EXPECTANCY SECTION**</summary><blockquote>

input dataset: 
- who-lifetable-2019-all.dta
- who-hale-2019-regions.dta
- who-ghe-deaths-americas.dta

</blockquote></details>  

<details><summary> 

**_(chap1-life-070-equiplot.do)_<br>Panel Equiplot showing range of LE/HALE at birth within each subregion of the Americas**</summary><blockquote>

This generates an associated discussion of LE/HALE range between countries of the Americas

input dataset: 
- who-lifetable-2019-all.dta
- who-hale-2019-country.dta

</blockquote></details>  

<details><summary> 

**_(chap1-life-080-regression.do)_<br>Panel regression plot - showing association of Health expenditure and health staffing with Life expectancy at birth**</summary><blockquote>

Brief and not-comprehensive regression work to highlight the role of economics in life expectancy.

input dataset: 
- who-lifetable-2019-all.dta
- who-hale-2019-country.dta
- Also external datasets:
- health-expenditure-gho
- who-ghe-deaths-001-americas
- World Bank. Per capita GDP. NY.GDP.PCAP.CD
- doctors-per-10000
- nurses-per-10000
