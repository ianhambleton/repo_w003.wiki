The following DO files create the analytics for Chapter 2: Cardiovascular Diseases. 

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