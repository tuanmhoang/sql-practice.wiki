## Query
```
-- assume pass mark is 5
explain analyze
select s.id as subject_id, count(r.student_id) as no_of_students
from subjects s
join exam_results r on r.subject_id = s.id
where r.mark >= 5
group by s.id
order by no_of_students desc;
```

## Without index

![image](https://user-images.githubusercontent.com/37680968/144835601-4947f2e0-d656-4162-b6bd-1dd0ccf64d02.png)

## With index

**btree**

```
create index idx_results_mark on exam_results using btree (mark);
```
![image](https://user-images.githubusercontent.com/37680968/144836864-ff1f79a5-ad9e-4309-83d2-9835af735400.png)

**hash**

```
create index idx_results_mark on exam_results using hash (mark);
```
--> too much data, takes too long to create index using hash.