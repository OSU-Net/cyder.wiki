### Select pairs of enabled dynamic interfaces with the same hostname

(Currently doesn't work because our charsets are wrong.)

```sql
select i1.id, s1.id, s1.name, d1.name, s2.id, s2.name, i2.id from
    dynamic_interface as i1
    inner join `range` as r1 on i1.range_id = r1.id
    inner join domain as d1 on r1.domain_id = d1.id
    inner join system as s1 on i1.system_id = s1.id
    inner join system as s2
        on s1.name collate utf8mb4_bin = s2.name collate utf8mb4_bin and s1.id < s2.id
    inner join dynamic_interface as i2 on s2.id = i2.system_id
    inner join `range` as r2 on i2.range_id = r2.id
    inner join domain as d2 on r2.domain_id = d2.id
    where d1.id = d2.id and i1.dhcp_enabled and i2.dhcp_enabled;
```