The following DO files create the analytics for the second part of Chapter 1 - dealing with deaths - number of deaths and age-standardized mortality rates for WHO-regions and for PAHO subregions. 

---
#### Preparing age-standardized mortality rate data 

<details><summary> 

**_(chap2-100-cvd-rate-subregion.do)_<br>Calculation of age-standardized mortality rates for PAHO-subregions**</summary><blockquote>

Algorithm to produce age-standardized mortality rates for each PAHO subregion.
Age-standardized to the WHO (2000) standard population
 
input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_001.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_cvd_001_both.dta (Women and men combined, sex==3)

</blockquote></details>

<details><summary> 

**_(chap2-102-cvd-rate-region.do)_<br>Calculation of age-standardized mortality rates for WHO-regions**</summary><blockquote>

Algorithm to produce age-standardized mortality rates for each WHO region.
Age-standardized to the WHO (2000) standard population
 
input dataset: 
- who-ghe-deaths-001-<who1>/<who6>-allcauses (WHO<1-6> = The 6 WHO regions)

Saved datasets
- chap2_cvd_002.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_cvd_002_both.dta (Women and men combined, sex==3)

</blockquote></details>


<details><summary> 

**_(chap2-104-cvd-rate-country.do)_<br>Calculation of age-standardized mortality rates for countries of the Americas**</summary><blockquote>

Algorithm to produce age-standardized mortality rates for each of 33 countries in the Americas.
Age-standardized to the WHO (2000) standard population
 
input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_003.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_cvd_003_both.dta (Women and men combined, sex==3)

</blockquote></details>


<details><summary> 

**_(chap2-106-cvd-rate-join.do)_<br>Joining the ortality rate datasets into a single mortality rate dataset**</summary><blockquote>

Algorithm to join age-standardized mortality rates for WHo regions, PAHO subregions, and countries of the Americas. 
Age-standardized to the WHO (2000) standard population
Also merge in the DEATH COUNT dataset
 
input datasets: 
- MORTALITY RATE DATA
- chap2_cvd_001.dta (PAHO subgroups. women and men separately)
- chap2_cvd_001_both.dta (PAHO subgroups. women and men combined)
- chap2_cvd_002.dta (WHO groups. women and men separately)
- chap2_cvd_002_both.dta (WHO groups. women and men combined)
- chap2_cvd_003.dta (Countries. women and men separately)
- chap2_cvd_003_both.dta (Countries. women and men combined)
- DEATHS DATA
- chap2_cvd_dths.dta
- chap2_cvd_dths_both.dta

Saved datasets
- chap2_cvd_mr.dta

</blockquote></details>

---

#### Preparing age-standardized DALY rate data 

<details><summary> 

**_(chap2-110-cvd-daly-subregion.do)_<br>Calculation of age-standardized DALY rates for PAHO-subregions**</summary><blockquote>

Algorithm to produce age-standardized DALY rates for each PAHO subregion.
Age-standardized to the WHO (2000) standard population (up to 75+ years)
 
input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_daly_001.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_cvd_001_daly_both.dta (Women and men combined, sex==3)

</blockquote></details>

<details><summary> 

**_(chap2-112-cvd-daly-region.do)_<br>Calculation of age-standardized DALY rates for WHO-regions**</summary><blockquote>

Algorithm to produce age-standardized DALY rates for each WHO region.
Age-standardized to the WHO (2000) standard population (up to 75+ years)
 
input dataset: 
- who-ghe-deaths-001-<who1>/<who6>-allcauses (WHO<1-6> = The 6 WHO regions)

Saved datasets
- chap2_cvd_daly_002.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_cvd_daly_002_both.dta (Women and men combined, sex==3)

</blockquote></details>


<details><summary> 

**_(chap2-114-cvd-daly-country.do)_<br>Calculation of age-standardized DALY rates for countries of the Americas**</summary><blockquote>

Algorithm to produce age-standardized DALY rates for each of 33 countries in the Americas.
Age-standardized to the WHO (2000) standard population (up to 75+ years)
 
input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_daly_003.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_cvd_003_daly_both.dta (Women and men combined, sex==3)

</blockquote></details>


<details><summary> 

**_(chap2-116-cvd-daly-join.do)_<br>Joining the DALY rate datasets into a single DALY rate dataset**</summary><blockquote>

Algorithm to join age-standardized DALY rates for WHO regions, PAHO subregions, and countries of the Americas. 
Age-standardized to the WHO (2000) standard population (to 75+ years)
Also merge in the DEATHS COUNT dataset
Also merge in the DALY count dataset
 
input datasets: 
- MORTALITY RATE DATA
- chap2_cvd_daly_001.dta (PAHO subgroups. women and men separately)
- chap2_cvd_daly_001_both.dta (PAHO subgroups. women and men combined)
- chap2_cvd_daly_002.dta (WHO groups. women and men separately)
- chap2_cvd_daly_002_both.dta (WHO groups. women and men combined)
- chap2_cvd_daly_003.dta (Countries. women and men separately)
- chap2_cvd_daly_003_both.dta (Countries. women and men combined)
- DEATHS DATA
- chap2_cvd_dths.dta
- chap2_cvd_dths_both.dta
- DALY DATA
- chap2_cvd_daly.dta
- chap2_cvd_daly_both.dta

Saved datasets
- chap2_cvd_mr.dta

</blockquote></details>

---

#### Preparing DEATH, DALY, YLL totals

<details><summary> 

**_(chap2-150-cvd-daly.do)_<br>Calculation of DALY totals.**</summary><blockquote>

Algorithm to calculate DALY totals by WHO region, PAHO subregion, and for countries of the Americas.

input dataset: 
- who-ghe-daly-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_daly.dta

</blockquote></details>


<details><summary> 

**_(chap2-160-cvd-deaths.do)_<br>Calculation of DEATH COUNT totals.**</summary><blockquote>

Algorithm to calculate DEATH COUNT totals by WHO region, PAHO subregion, and for countries of the Americas.

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_dths.dta
- chap2_cvd_dths_both.dta

</blockquote></details>


<details><summary> 

**_(chap2-170-cvd-yll.do)_<br>Calculation of YLL totals.**</summary><blockquote>

Algorithm to calculate YLL totals by WHO region, PAHO subregion, and for countries of the Americas.

input dataset: 
- who-ghe-daly-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_cvd_yll.dta

</blockquote></details>

---

#### Analysis algorithms 

The following algorithms produce metrics and other analytics for Chapter 2, CVD.

<details><summary> 

**_(chap2-200-cvd-stats.do)_<br>Calculation of YLL totals.**</summary><blockquote>

Metrics related to CVD report text.

input dataset: 
- who-ghe-daly-001-who2-allcauses (WHO2 = The Americas)
- chap2_cvd_mr

</blockquote></details>


<details><summary> 

**_(chap2-210-cvd-table.do)_<br>Initial Table of summary metrics for CVD.**</summary><blockquote>

Metrics and sparkline graphics grouped into a visual table.

input dataset: 
- chap2_cvd_mr

output file:
- table_cvd.docx

</blockquote></details>


<details><summary> 

**_(chap2-220-cvd-byage.do)_<br>(Equiplot) Percentage of all deaths/DALYs in 5 broad age groups.**</summary><blockquote>

The broad age groups are:
- young children
- adolescents
- young adults
- older adults
- elderly

input dataset: 
- chap2_cvd_byage (Dataset created in: chap2-102-cvd-rate-region)
- chap2_cvd_byage_daly (Dataset created in: chap2-112-cvd-daly-region)

</blockquote></details>


<details><summary> 

**_(chap2-230-cvd-equiplot.do)_<br>(Panel Equiplot) Mortality rate equiplot among 33 countries of the Americas, for 5 panels (CVD causes of deaths)**</summary><blockquote>

input dataset: 
- chap2_cvd_mr
- chap2_cvd_daly

</blockquote></details>

