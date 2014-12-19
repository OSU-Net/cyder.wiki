### Dynamic interfaces with the same system name

```sql
select d1.id, s1.id, s1.name, s2.id, s2.name from
  dynamic_interface as d1
  inner join system as s1 on d1.system_id = s1.id
  inner join system as s2 on s1.name = s2.name and s1.id != s2.id
  inner join dynamic_interface as d2 on s2.id = d2.system_id;
```