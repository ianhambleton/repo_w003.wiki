The first section of Chapter 1 presents information on Life Expectancy in the Americas. We downloaded the Life Expectancy data from the World health Organisation Global Health Observatory.
___

These first 5 algorithms prepare the life expectancy data for analysis.
<details><summary> 

**Load and prepare global lifetable dataset _(chap1-ap010-life-global.do)_**</summary><blockquote>

input dataset: 
- lifetable-2019-global.csv  
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**Load and prepare WHO regions lifetable datasets _(chap1-ap020-life-whoregions.do)_**</summary><blockquote>
 
- lifetable-2019-<region>.csv (africa, americas, eastern-mediterranean, europe, south-east-asia, western pacific) 
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**Load and prepare WB income groups lifetable datasets _(chap1-ap030-life-wbregions.do)_**</summary><blockquote>
 
input dataset: 
- lifetable-2019-<region>.csv (low-income, low-middle-income, upper-middle-income, high-income) 
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  

<details><summary> 

**Load and prepare country-level lifetable datasets for the Americas only _(chap1-ap040-life-country.do)_**</summary><blockquote>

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

**Join the global, regional, and country-level life expectancy datasets _(chap1-ap050-life-join.do)_**</summary><blockquote>

input datasets: 
- lifetable-2019-<country>.csv (Countries of the Americas)
- lifetable-2019-<region>.csv (low-income, low-middle-income, upper-middle-income, high-income) 
- lifetable-2019-<region>.csv (africa, americas, eastern-mediterranean, europe, south-east-asia, western pacific) 
- lifetable-2019-global.csv  

The final LE dataset becomes
- americas-ex0.dta

</blockquote></details> 

---



Next, we produce life expectancy graphics and accompanying metrics.


### DO FILE: chap1-life-expectancy-001.do
### Creating choropleth maps of LE0 in 2000 and in 2019
> input datasets: 
> - americas-ex0-full.dta
> - Americas / Caribbean shapefiles from:
> - https://hub.arcgis.com/datasets/UIA::uia-world-countries-boundaries/explore?location=-2.688200%2C0.000000%2C1.54


### DO FILE: chap1-life-expectancy-002-all.do
### Panel Graphic of life expectancy (LE) and Healthy Life Expectancy (HALE) over time for EIGHT subregions of the Americas
> input dataset: 
> - who-lifetable-2019-all.dta
> - who-hale-2019-regions.dta
This graphic is not used. It combines graphs for LE/HALE at birth (top panel set) and LE/HALE at 60 years of age (lower panel set)


### DO FILE: chap1-life-expectancy-002-birth.do
### Panel Graphic of life expectancy (LE) and Healthy Life Expectancy (HALE) AT BIRTH over time for EIGHT subregions of the Americas
> input dataset: 
> - who-lifetable-2019-all.dta
> - who-hale-2019-regions.dta


### DO FILE: chap1-life-expectancy-002-elderly.do
### Panel Graphic of life expectancy (LE) and Healthy Life Expectancy (HALE) AT 60 YEARS over time for EIGHT subregions of the Americas
> input dataset: 
> - who-lifetable-2019-all.dta
> - who-hale-2019-regions.dta


### DO FILE: chap1-life-expectancy-003.do
### Creates most of the metrics we quote in the text associated with the LIFE EXPECTANCY SECTION
> input dataset: 
> - who-lifetable-2019-all.dta
> - who-hale-2019-regions.dta
> - who-ghe-deaths-americas.dta


### DO FILE: chap1-life-expectancy-004-subregions.do
### Panel Equiplot showing range of LE/HALE at birth within each subregion of the Americas.
> input dataset: 
> - who-lifetable-2019-all.dta
> - who-hale-2019-country.dta
This generates an associated discussion of LE/HALE range between countries of the Americas


### DO FILE: chap1-life-expectancy-005-ecological.do
### Panel regression plot - showing association of Health expenditure and health staffing with Life expectancy at birth (for 8 subregions)
> input dataset: 
> - who-lifetable-2019-all.dta
> - who-hale-2019-country.dta
> - Also external datasets:
> - health-expenditure-gho
> - who-ghe-deaths-001-americas
> - World Bank. Per capita GDP. NY.GDP.PCAP.CD
> - doctors-per-10000
> - nurses-per-10000
Brief and not-comprehensive regression work to highlight the role of economics in life expectancy.
