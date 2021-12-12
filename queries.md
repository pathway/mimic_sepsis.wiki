```
select r,subject_id  from (
select mimiciii.icustays.*, "r:reward" as r  from sepsis_final_data_withtimes
left join mimiciii.icustays on sepsis_final_data_withtimes."m:icustayid"::integer = icustays.icustay_id
where  "r:reward"<>0
) aa

limit 3;

-- join icu stays with live/die rows from sepsis_final_data_withtimes
select r,subject_id  from (

-- inner part is more useful
select mimiciii.icustays.*, "r:reward" as r  from sepsis_final_data_withtimes
left join mimiciii.icustays on sepsis_final_data_withtimes."m:icustayid"::integer = icustays.icustay_id
where  "r:reward"<>0

) aa

-- join admission + icustay_id, along with RL row
select mimiciii.admissions.*, mimiciii.icustays.*, "r:reward" as r  from sepsis_final_data_withtimes
left join mimiciii.icustays on sepsis_final_data_withtimes."m:icustayid"::integer = icustays.icustay_id
left join mimiciii.admissions on  mimiciii.admissions.hadm_id=mimiciii.icustays.hadm_id
where  "r:reward"<>0
;


```
