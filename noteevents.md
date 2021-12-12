```
mimic=# select category, count(*) from  mimiciii.noteevents group by category;
     category      | count  
-------------------+--------
 Case Management   |    967
 Consult           |     98
 Discharge summary |  59652
 ECG               | 209051
 Echo              |  45794
 General           |   8301
 Nursing           | 223556
 Nursing/other     | 822497
 Nutrition         |   9418
 Pharmacy          |    103
 Physician         | 141624
 Radiology         | 522279
 Rehab Services    |   5431
 Respiratory       |  31739
 Social Work       |   2670
(15 rows)
```