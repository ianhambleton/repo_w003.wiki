The following DO files create the analytics for the first part of Chapter 2 - an overview of individual causes of death and disability in the Americas. We use 57 individual causes of death. We also use 10 major cause of death groups.<br> 

<details><summary> 

**View the individual causes and major disease groups**</summary><blockquote>

    CVD causes
    1110 Rheumatic heart disease 
    1120 Hypertensive heart disease
    1130 Ischaemic heart disease
    1140 Stroke 
    1150 Cardiomyopathy, myocarditis, endocarditis 
    CANCER causes
    620     Mouth and oropharynx cancers 
    630     Oesophagus cancer 
    640     Stomach cancer 
    650     Colon and rectum cancers 
    660     Liver cancer 
    670     Pancreas cancer 
    680     Trachea, bronchus, lung cancers 
    690     Melanoma and other skin cancers 
    700     Breast cancer 
    710     Cervix uteri cancer 2 
    720     Corpus uteri cancer 2 
    730     Ovary cancer 
    740     Prostate cancer 
    742     Testicular cancer 
    745     Kidney, renal pelvis and ureter cancer 
    750     Bladder cancer 
    751     Brain and nervous system cancers 
    752     Gallbladder and biliary tract cancer 
    753     Larynx cancer 
    754     Thyroid cancer 
    755     Mesothelioma 
    760     Lymphomas, multiple myeloma 
    770     Leukaemia 
    CHRONIC RESPIRATORY DISEASES
    1180    Chronic obstructive pulmonary disease
    1190    Asthma 
    DIABETES
    800      Diabetes
    MENTAL HEALTH / NEUROLOGICAL CONDITIONS
    Mental and substance use disorders
    830      Depressive disorders 
    840      Bipolar disorder 
    850      Schizophrenia 
    860      Alcohol use disorders 
    870      Drug use disorders 1 
    880      Anxiety disorders 
    890      Eating disorders 
    900      Autism and Asperger syndrome 
    910      Childhood behavioural disorders 
    920      Idiopathic intellectual disability 
    Neurological conditions 
    950      Alzheimer disease and other dementias 
    960      Parkinson disease 
    970      Epilepsy 
    980      Multiple sclerosis 
    990      Migraine 
    1000     Non-migraine headache 
    EXTERNAL CAUSES
     Unintentional injuries * 
    1530     Road injury * 
    1540     Poisonings 
    1550     Falls 
    1560     Fire, heat and hot substances 
    1570     Drowning 
    1575     Exposure to mechanical forces 
    1580     Natural disasters 
    Intentional injuries 
    1610     Self-harm * 
    1620     Interpersonal violence * 
    1630     Collective violence and legal intervention

    Major disease groups
    0        All cause
    10       Communicable, maternal, perinatal, nutritional
    600      Noncommunicable
    1100     Cardiovascular Disease
    610      Neoplasms
    1170     Respiratory Disease
    800      Diabetes Mellitis
    820 940  Mental health / Neurological conditions
    1510     Injuries

</blockquote></details>

---
#### Preparing age-standardized mortality rate data 

<details><summary> 

**_(chap2-000a-mr-region-americas.do)_<br>Age-standardized mortality rates for 57 individual causes. By WHO region**</summary><blockquote>

Produced for just the region of the Americas

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2-000-mr-region-americas.dta (Women [sex=2] and Men [sex=1] separately)
- chap2-000-mr-region-both-america.dta (Women and men combined, sex==3)

</blockquote></details>





<details><summary> 

**_(chap2-000a-mr-region-groups.do)_<br>Age-standardized mortality rates for 10 major disease groups. By WHO region**</summary><blockquote>

Produced for all 6 WHO regions

input dataset: 
- who-ghe-deaths-001-who<1-6>-allcauses (WHO2 = The Americas)
- Each number (1-6) represents one WHO region

Saved datasets
- chap2_000a_mr_region-groups.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000a_mr_region_groups_both.dta (Women and men combined, sex==3)

</blockquote></details>



<details><summary> 

**_(chap2-000a-mr-region.do)_<br>Age-standardized mortality rates for 57 individual causes of death. By WHO region**</summary><blockquote>

Produced for all 6 WHO regions

input dataset: 
- who-ghe-deaths-001-who<1-6>-allcauses (WHO2 = The Americas)
- Each number (1-6) represents one WHO region

Saved datasets
- chap2_000a_mr_region.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000a_mr_region_both.dta (Women and men combined, sex==3)

</blockquote></details>





---
<details><summary> 

**_(chap2-000b-mr-subregion-groups.do)_<br>Age-standardized mortality rates for 10 major disease groups. By WHO subregion**</summary><blockquote>

Subregions of the Americas

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_000b_mr_subregion_groups.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000b_mr_subregion_groups_both.dta (Women and men combined, sex==3)

</blockquote></details>



<details><summary> 

**_(chap2-000b-mr-subregion.do)_<br>Age-standardized mortality rates for 57 individual causes of death. By WHO subregion**</summary><blockquote>

Subregions of the Americas

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_000b_mr_subregion.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000b_mr_subregion_both.dta (Women and men combined, sex==3)

</blockquote></details>





---
<details><summary> 

**_(chap2-000c-mr-country-groups.do)_<br>Age-standardized mortality rates for 10 major disease groups. By countries of the Americas**</summary><blockquote>

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_000c_mr_country_groups.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000c_mr_country_groups_both.dta (Women and men combined, sex==3)

</blockquote></details>

<details><summary> 

**_(chap2-000c-mr-subregion.do)_<br>Age-standardized mortality rates for 57 individual causes of death. By countries of the Americas**</summary><blockquote>

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_000c_mr_country.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000c_mr_country_both.dta (Women and men combined, sex==3)

</blockquote></details>




---
<details><summary> 

**_(chap2-000d-deaths.do)_<br>Age-standardized mortality rates for 57 individual causes of death. By countries of the Americas**</summary><blockquote>

Death count for Americas (one region), for subregions of the Americas, and for the 33 countries of the Americas.

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_000d_dths.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_000d_dths_both.dta (Women and men combined, sex==3)

</blockquote></details>


<details><summary> 

**_(chap2-000d-join.do)_<br>Joining the age-standardized mortality rates into one file**</summary><blockquote>

We also use this DO file to replace overall rates with sex-specific rates for certain conditions:
- female cancers
- male concers

input datasets: 

**deaths**
- chap2_000d_dths
- chap2_000d_dths_both

**mortality rates**
- chap2_000a_mr_region.dta 
- chap2_000a_mr_subregion.dta 
- chap2_000a_mr_country.dta 
- chap2_000a_mr_region_both_updated.dta 
- chap2_000a_mr_subregion_both_updated.dta 
- chap2_000a_mr_country_both_updated.dta 

Saved datasets
- chap2_000_mr.dta 

</blockquote></details>

---

Disability adjusted life years are calculated and saved in a similar fashion to datasets (a-d) above.

- (e) WHO regions
- (f) Subregons of the Americas
- (g) 33 countries of the Americas
- (h) Calculation of DALY counts for regions, subregions, and countries. Joining of all calculated datasets.

---

**ANALYSES and GRAPHICS**

<details><summary> 

**_(chap2-002-deaths-panel.do)_<br>Collating deaths between 2000 and 2019 for women and men for major causes of death**</summary><blockquote>

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_deaths_panel.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_deaths_panel_both.dta (Women and men combined, sex==3)

</blockquote></details>



<details><summary> 

**_(chap2-003-daly-panel.do)_<br>Collating DALYs between 2000 and 2019 for women and men for major causes of death**</summary><blockquote>

input dataset: 
- who-ghe-deaths-001-who2-allcauses (WHO2 = The Americas)

Saved datasets
- chap2_daly_panel.dta (Women [sex=2] and Men [sex=1] separately)
- chap2_daly_panel_both.dta (Women and men combined, sex==3)

</blockquote></details>


<details><summary> 

**_(chap2-004-initial-bar.do)_<br>(BAR CHART) Deaths and DALYs between 2000 and 2019 for women and men for major causes of death**</summary><blockquote>

input dataset: 
- chap2_deaths_panel
- chap2_daly_panel

</blockquote></details>



<details><summary> 

**_(chap2-004-initial-panel.do)_<br>(PANEL CHART) Deaths and DALYs between 2000 and 2019 for women and men for major causes of death**</summary><blockquote>

input dataset: 
- chap2_deaths_panel
- chap2_daly_panel

</blockquote></details>



<details><summary> 

**_(chap2-006-initial-slopechart.do)_<br>(SLOPE CHART) Top 20 Causes of Deaths and DALYs in 2019 for women and men combined**</summary><blockquote>

input dataset: 
- chap2_000_mr
- chap2_000_daly

</blockquote></details>
