https://mit-lcp.github.io/mimic-schema-spy/tables/caregivers.html

```
drop materialized view  if exists cg_fk_overview;
create materialized view cg_fk_overview as 
select row_id,subject_id,icustay_id,charttime,'chartevents' as table_name, cgid, hadm_id from mimiciii.chartevents
union
select row_id,subject_id,icustay_id,charttime,'datetimeevents' as table_name, cgid, hadm_id from mimiciii.datetimeevents
union
select row_id,subject_id,icustay_id,charttime,'inputevents_cv' as table_name, cgid, hadm_id from mimiciii.inputevents_cv
union
select row_id,subject_id,icustay_id,NULL as charttime,'inputevents_mv' as table_name, cgid, hadm_id from mimiciii.inputevents_mv
union
select row_id,subject_id,NULL as icustay_id,charttime,'noteevents' as table_name, cgid, hadm_id from mimiciii.noteevents
union
select row_id,subject_id,icustay_id,charttime,'outputevents' as table_name, cgid, hadm_id from mimiciii.outputevents
union
select row_id,subject_id,icustay_id,NULL as charttime,'procedureevents_mv' as table_name, cgid, hadm_id from mimiciii.procedureevents_mv
;
```
