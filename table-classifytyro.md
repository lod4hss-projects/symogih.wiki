
# Table **classify_tyro**

| column_name        | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| notes              | text                        | YES           |                                                             |            |           |        |
| fk_type_role       | integer                     | YES           |                                                             |            |           |        |
| creation_time      | timestamp without time zone | YES           |                                                             |            |           |        |
| pk_classify_tyro   | integer                     | NO            | nextval('bhp.classify_tyro_pk_classify_tyro_seq'::regclass) |            |           |        |
| modifier           | integer                     | YES           |                                                             |            |           |        |
| fk_type_role_class | integer                     | NO            |                                                             |            |           |        |
| modification_time  | timestamp without time zone | YES           |                                                             |            |           |        |
| creator            | integer                     | YES           |                                                             |            |           |        |
