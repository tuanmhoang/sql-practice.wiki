## Query
```
SELECT * FROM students
WHERE surname like '%.' or surname = '';
```

## Without index

![image](https://user-images.githubusercontent.com/37680968/144830551-138939ac-ae62-4d0f-ab13-674d1af924b0.png)

## With btree index

```
create index idx_student_surname on students using btree (surname);
```

![image](https://user-images.githubusercontent.com/37680968/144831043-a0200c4e-db28-4a23-822f-8fa59529b362.png)

## With hash index

```
create index idx_student_surname on students using hash (surname);
```

![image](https://user-images.githubusercontent.com/37680968/144831301-90868884-95af-405f-8a17-af6d0b0239d4.png)