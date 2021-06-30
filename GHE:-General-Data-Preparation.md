We received the GHE death data as a single (rather large) Stata file. The following algorithms performed some initial data preparation, which was mostly to extract necessary information, and create a series of more manageable file sizes:

---
<details><summary> 

**Load the GHE disease burden file _(ap10-load-ghe-burden.do)_**</summary><blockquote>

**Input dataset: dths_yld_daly.dta**
- Received as a large Stata dataset, from Bochen Cao (WHO). 

**Prepare file for attaching regions to country data**
1. First load a country-region dataset (algorithm: -kountry-). 
2. This allows us to automatically attach UN regions to the dataset
3. Manually add UN subregions, WHO regions, and informal PAHO subregions. This involves some preparation of region indicator information.

**Add metadata to disease burden dataset**
1. Next load the burden dataset (dths_yld_daly.dta)
2. Add variable metadata
3. Save full dataset as (who-ghe-burden-001.dta)

**Save data subsets to reduce filesize:**
1. YLL: who-ghe-yll-001.dta
2. YLD: who-ghe-yld-001.dta
3. DALY: who-ghe-daly-001.dta
4. DEATHS: who-ghe-deaths-001.dta

</blockquote></details>
  
---


<details><summary> 

**Further GHE disease burden file restrictions. Part I _(ap20-ghe-burden-byregion.do)_**</summary><blockquote>

Further dataset reductions to reduce filesize. 
Input datasets: 
- who-ghe-yll-001
- who-ghe-yld-001 
- who-ghe-daly-001 
- who-ghe-deaths-001

*** NOTE:** 
There is a version of this DO file called
**p002-ghe-burden-byregion-allcauses.do**
Which does not restrict GHE CAUSES

**Restrict to limited set of GHE causes**
List as follows:
     0       (All causes)
     10      (Communicable, maternal, perinatal, nutritional)
     20      (Infectious)
     420     (Maternal)
     490     (Neonatal)
     540     (Nutritional deficiencies)
     600     (Noncommunicable diseases)
     610     (Malignant neoplasms)
     800     (Diabetes)
     820     (Mental and substance use disorders)
     830     (Depressive disorders)
     940     (Neurological conditions)
     950     (Alzeimer's disease and other dementias)
     1100    (Cardiovascular diseases)
     1130    (Ischaemic Heart disease)
     1140    (Stroke)
     1170    (Respiratory Diseases)
     1510    (Injuries)
     1520    (Unintentional injuries)
     1530    (Road injury)
     1540    (poisonings)
     1550    (falls)
     1560    (fire)
     1570    (drowning)
     1575    (machanical)
     1580    (disasters)
     1590    (Other)
     1600    (intentional injuries)
     1610    (suicide)
     1620    (homicide)
     1630    (conflict)


**Restrict to regional datasets- one for each UN and WHO region**
'var' = yll / yld / daly / deaths 
- who-ghe-`var'-001-africa
- who-ghe-`var'-001-americas
- who-ghe-`var'-001-asia
- who-ghe-`var'-001-europe
- who-ghe-`var'-001-oceania
- who-ghe-`var'-001-who1 (Africa)
- who-ghe-`var'-001-who2 (Americas)
- who-ghe-`var'-001-who3 (Eastern Mediterranean)
- who-ghe-`var'-001-who4 (Europe)
- who-ghe-`var'-001-who5 (South-East Asia)
- who-ghe-`var'-001-who6 (Western Pacific)

</blockquote></details>  

---

<details><summary> 

**Further GHE disease burden file restrictions. Part II _(ap30-ghe-burden-byregion-allcauses.do)_**</summary><blockquote>

Same as previous DO file except _**without**_ CAUSE restriction
We use this for Chapter 2 individual causes of death


</blockquote></details>  

---

<details><summary> 

**Americas dataset without restricting cause of death _(ap40-ghe-burden-leading.do)_** </summary><blockquote>

input dataset: 
- who-ghe-yll-001 
- who-ghe-yld-001 
- who-ghe-daly-001 
- who-ghe-deaths-001

Save data subset(s):
- who-ghe-yll-americas
- who-ghe-yld-americas
- who-ghe-daly-americas
- who-ghe-deaths-americas

</blockquote></details>  

---
