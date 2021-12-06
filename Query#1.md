### Query #1 
```
SELECT distinct primary_skill 
FROM students
WHERE (LENGTH(primary_skill) - LENGTH(replace(primary_skill, ' ', ''))) > 0;
```

**With no index**

![image](https://user-images.githubusercontent.com/37680968/144825847-85e62308-2377-42b1-a93f-4d1f71fa4d18.png)

**With btree index**

```
create index idx_student_primary_skill on students using btree (primary_skill);
```

![image](https://user-images.githubusercontent.com/37680968/144826803-8fa67dcb-050c-4ae9-9bd1-0ba95731eef3.png)

**With hash index**
```
create index idx_student_primary_skill on students using hash (primary_skill);
```
![image](https://user-images.githubusercontent.com/37680968/144827773-90210101-63a1-4c3c-8920-ea91bd4f52d8.png)