# SQL

## Link

```sql
SELECT <fields>
FROM <owner>
LEFT JOIN <owned> ON <owner.link> = <owned.id>
```

Fields from the owned object will be prepended with something, and `jdbcToInstance(ResultSet)` will have to be prepared to handle that.

## Multilink

```sql
SELECT <fields>
FROM <owner>
LEFT JOIN <relationship> ON <owner.id> = <relationship.owner>
LEFT JOIN <owned ON <relationship.owned> = <owned.id>
```

When parsing the result set, multilinks must be handled cleverly, as each row will contain duplicates of the owning object's information with different owned object's information.