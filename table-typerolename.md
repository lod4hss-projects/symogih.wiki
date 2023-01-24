
# Table **type_role_name**

| column_name       | data_type                   | is_nullable   | column_default                                                | Remarque   | Mapping   | Note   |
|:------------------|:----------------------------|:--------------|:--------------------------------------------------------------|:-----------|:----------|:-------|
| creator           | integer                     | YES           |                                                               |            |           |        |
| pk_type_role_name | integer                     | NO            | nextval('bhp.type_role_name_pk_type_role_name_seq'::regclass) |            |           |        |
| name_number       | integer                     | YES           |                                                               |            |           |        |
| is_standard_name  | boolean                     | YES           |                                                               |            |           |        |
| modification_time | timestamp without time zone | YES           |                                                               |            |           |        |
| creation_time     | timestamp without time zone | YES           |                                                               |            |           |        |
| notes             | text                        | YES           |                                                               |            |           |        |
| fk_type_role      | integer                     | NO            |                                                               |            |           |        |
| modifier          | integer                     | YES           |                                                               |            |           |        |
| lang_iso          | character                   | YES           |                                                               |            |           |        |
| name              | character varying           | YES           |                                                               |            |           |        |
