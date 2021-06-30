The first section of Chapter 1 presents information on Life Expectancy in the Americas. We downloaded the Life Expectancy data from the World health Organisation Global Health Observatory.
___
<details><summary> 

**Load and prepare global lifetable dataset _(p004-life-global.do)_**</summary><blockquote>

input dataset: 
- lifetable-2019-global.csv  
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  
___
<details><summary> 

**Load and prepare WHO regions lifetable datasets _(p004-life-whoregions.do)_**</summary><blockquote>
 
- lifetable-2019-<region>.csv (africa, americas, eastern-mediterranean, europe, south-east-asia, western pacific) 
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  
___
<details><summary> 

**Load and prepare WB income groups lifetable datasets _(p004-life-wbregions.do)_**</summary><blockquote>
 
input dataset: 
- lifetable-2019-<region>.csv (low-income, low-middle-income, upper-middle-income, high-income) 
Downloaded from WHO GHO website (https://apps.who.int/gho/data/node.main.687?lang=en)
Downloaded on: 15-Apr-2021

</blockquote></details>  
___
<details><summary> 

**Load and prepare country-level lifetable datasets for the Americas only _(p004-life-country.do)_**</summary><blockquote>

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
___
<details><summary> 

**Join the global, regional, and country-level life expectancy datasets _(p004-life-join.do)_**</summary><blockquote>

input datasets: 
- lifetable-2019-<country>.csv (Countries of the Americas)
- lifetable-2019-<region>.csv (low-income, low-middle-income, upper-middle-income, high-income) 
- lifetable-2019-<region>.csv (africa, americas, eastern-mediterranean, europe, south-east-asia, western pacific) 
- lifetable-2019-global.csv  

The final LE dataset becomes
- americas-ex0.dta

</blockquote></details> 
___
XXX
