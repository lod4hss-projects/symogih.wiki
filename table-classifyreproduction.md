
# Table **classify_reproduction**

| column_name              | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                 | integer                     | YES           |                                                                             |            |           |        |
| notes                    | text                        | YES           |                                                                             |            |           |        |
| modification_time        | timestamp without time zone | YES           |                                                                             |            |           |        |
| fk_abstract_object       | integer                     | YES           |                                                                             |            |           |        |
| pk_classify_reproduction | integer                     | NO            | nextval('bhp.classify_reproduction_pk_classify_reproduction_seq'::regclass) |            |           |        |
| fk_reproduction          | integer                     | NO            |                                                                             |            |           |        |
| creation_time            | timestamp without time zone | YES           |                                                                             |            |           |        |
| creator                  | integer                     | YES           |                                                                             |            |           |        |
