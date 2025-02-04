### Code
```
SELECT person_name AS person_name,
       award_name AS award_name,
       a.award_date
  FROM award a
       JOIN
       person p ON a.fk_person = p.pk_person
```
### Code
```
SELECT person_name AS person_name,
       award_name AS award_name,
       a.award_date
  FROM award a
       JOIN
       person p ON a.fk_person = p.pk_person
```