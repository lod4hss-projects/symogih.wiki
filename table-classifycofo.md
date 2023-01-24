
# Table **classify_cofo**

| column_name        | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| notes              | text                        | YES           |                                                             |            |           |        |
| association_reason | text                        | YES           |                                                             |            |           |        |
| end_year           | integer                     | YES           |                                                             |            |           |        |
| modification_time  | timestamp without time zone | YES           |                                                             |            |           |        |
| begin_year         | integer                     | YES           |                                                             |            |           |        |
| fk_abstract_object | integer                     | YES           |                                                             |            |           |        |
| fk_concrete_form   | integer                     | YES           |                                                             |            |           |        |
| creator            | integer                     | YES           |                                                             |            |           |        |
| modifier           | integer                     | YES           |                                                             |            |           |        |
| pk_classify_cofo   | integer                     | NO            | nextval('bhp.classify_cofo_pk_classify_cofo_seq'::regclass) |            |           |        |
| creation_time      | timestamp without time zone | YES           |                                                             |            |           |        |
