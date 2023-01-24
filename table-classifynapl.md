
# Table **classify_napl**

| column_name        | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| notes              | text                        | YES           |                                                             |            |           |        |
| end_year           | integer                     | YES           |                                                             |            |           |        |
| modification_time  | timestamp without time zone | YES           |                                                             |            |           |        |
| pk_classify_napl   | integer                     | NO            | nextval('bhp.classify_napl_pk_classify_napl_seq'::regclass) |            |           |        |
| creator            | integer                     | YES           |                                                             |            |           |        |
| association_reason | text                        | YES           |                                                             |            |           |        |
| modifier           | integer                     | YES           |                                                             |            |           |        |
| begin_year         | integer                     | YES           |                                                             |            |           |        |
| fk_abstract_object | integer                     | YES           |                                                             |            |           |        |
| fk_named_place     | integer                     | YES           |                                                             |            |           |        |
| creation_time      | timestamp without time zone | YES           |                                                             |            |           |        |
