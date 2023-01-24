
# Table **classify_imco**

| column_name               | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:--------------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| creator                   | integer                     | YES           |                                                             |            |           |        |
| notes                     | text                        | YES           |                                                             |            |           |        |
| modification_time         | timestamp without time zone | YES           |                                                             |            |           |        |
| modifier                  | integer                     | YES           |                                                             |            |           |        |
| fk_abstract_object        | integer                     | YES           |                                                             |            |           |        |
| end_year                  | integer                     | YES           |                                                             |            |           |        |
| pk_classify_imco          | integer                     | NO            | nextval('bhp.classify_imco_pk_classify_imco_seq'::regclass) |            |           |        |
| fk_immovable_construction | integer                     | NO            |                                                             |            |           |        |
| begin_year                | integer                     | YES           |                                                             |            |           |        |
| creation_time             | timestamp without time zone | YES           |                                                             |            |           |        |
| association_reason        | text                        | YES           |                                                             |            |           |        |
