
# Table **type_role_class_name**

| column_name             | data_type                   | is_nullable   | column_default                                                            | Remarque   | Mapping   | Note   |
|:------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_type_role_class_name | integer                     | NO            | nextval('bhp.type_role_class_name_pk_type_role_class_name_seq'::regclass) |            |           |        |
| name                    | character varying           | YES           |                                                                           |            |           |        |
| number_name             | integer                     | YES           |                                                                           |            |           |        |
| fk_type_role_class      | integer                     | NO            |                                                                           |            |           |        |
| modifier                | integer                     | YES           |                                                                           |            |           |        |
| creator                 | integer                     | YES           |                                                                           |            |           |        |
| notes                   | text                        | YES           |                                                                           |            |           |        |
| lang_iso                | character                   | YES           |                                                                           |            |           |        |
| modification_time       | timestamp without time zone | YES           |                                                                           |            |           |        |
| is_standard_name        | boolean                     | YES           |                                                                           |            |           |        |
| creation_time           | timestamp without time zone | YES           |                                                                           |            |           |        |
