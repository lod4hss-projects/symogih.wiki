
# Table **classify_documentary_unit**

| column_name                  | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                     | integer                     | YES           |                                                                                     |            |           |        |
| pk_classify_documentary_unit | integer                     | NO            | nextval('bhp.classify_documentary_unit_pk_classify_documentary_unit_seq'::regclass) |            |           |        |
| association_reason           | character varying           | YES           |                                                                                     |            |           |        |
| fk_abstract_object           | integer                     | NO            |                                                                                     |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                                                                     |            |           |        |
| creation_time                | timestamp without time zone | YES           |                                                                                     |            |           |        |
| end_year                     | integer                     | YES           |                                                                                     |            |           |        |
| fk_documentary_unit          | integer                     | NO            |                                                                                     |            |           |        |
| creator                      | integer                     | YES           |                                                                                     |            |           |        |
| begin_year                   | integer                     | YES           |                                                                                     |            |           |        |
| notes                        | text                        | YES           |                                                                                     |            |           |        |
