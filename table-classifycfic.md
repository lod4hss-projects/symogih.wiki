
# Table **classify_cfic**

| column_name           | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:----------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| begin_year            | integer                     | YES           |                                                             |            |           |        |
| creation_time         | timestamp without time zone | YES           |                                                             |            |           |        |
| end_year              | integer                     | YES           |                                                             |            |           |        |
| fk_concrete_form_imco | integer                     | YES           |                                                             |            |           |        |
| creator               | integer                     | YES           |                                                             |            |           |        |
| fk_abstract_object    | integer                     | YES           |                                                             |            |           |        |
| notes                 | text                        | YES           |                                                             |            |           |        |
| modifier              | integer                     | YES           |                                                             |            |           |        |
| modification_time     | timestamp without time zone | YES           |                                                             |            |           |        |
| association_reason    | text                        | YES           |                                                             |            |           |        |
| pk_classify_cfic      | integer                     | NO            | nextval('bhp.classify_cfic_pk_classify_cfic_seq'::regclass) |            |           |        |
