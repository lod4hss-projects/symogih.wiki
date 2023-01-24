
# Table **classify_diob**

| column_name        | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| creation_time      | timestamp without time zone | YES           |                                                             |            |           |        |
| fk_abstract_object | integer                     | NO            |                                                             |            |           |        |
| pk_classify_diob   | integer                     | NO            | nextval('bhp.classify_diob_pk_classify_diob_seq'::regclass) |            |           |        |
| creator            | integer                     | YES           |                                                             |            |           |        |
| association_reason | text                        | YES           |                                                             |            |           |        |
| modification_time  | timestamp without time zone | YES           |                                                             |            |           |        |
| begin_date         | character varying           | YES           |                                                             |            |           |        |
| notes              | text                        | YES           |                                                             |            |           |        |
| fk_digital_object  | integer                     | NO            |                                                             |            |           |        |
| end_date           | character varying           | YES           |                                                             |            |           |        |
| modifier           | integer                     | YES           |                                                             |            |           |        |
