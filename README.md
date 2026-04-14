# Campaign Performance Analysis

## Overview
This project looks at how two ad campaigns - Facebook and AdWords - performed over a year.

The idea was to understand what actually drives conversions and which platform is doing a better job overall.

---

## Objective
To explore how clicks, conversions, and cost behave across both campaigns and see which one is more effective.

---

## What I did
- Started with basic data checks to understand the dataset  
- Looked at distributions of clicks and conversions  
- Compared averages and variation using simple stats  
- Checked how clicks relate to conversions using scatter plots and correlation  
- Looked at how often high-conversion days happen (not just averages)  
- Tested whether the difference between platforms is actually significant  
- Built a simple model to see how clicks impact conversions  
- Finally, focused on efficiency by comparing conversion rate and cost per conversion  

---

## Key Findings
- Facebook has a much stronger relationship between clicks and conversions  
- AdWords gets more clicks, but they don’t convert as well  
- Facebook consistently gives higher conversions (and this is statistically significant)  
- Conversion rate is much higher for Facebook (~27%) vs AdWords (~10%)  
- Cost per click is similar, but cost per conversion is way lower for Facebook  

---

## Conclusion
Even though AdWords brings in more clicks, Facebook performs better overall because those clicks actually convert.

So in this dataset, Facebook is clearly more efficient and cost-effective.

---

## Tools Used
- Python  
- Pandas  
- Matplotlib & Seaborn  
- Scikit-learn  
- Scipy  

---

## Dataset
Daily campaign data for 2023 including views, clicks, conversions, and cost for both platforms.

---

## How to Run
- Open the notebook  
- Load the dataset (`campaign_data.csv`)  
- Run all cells step by step  
