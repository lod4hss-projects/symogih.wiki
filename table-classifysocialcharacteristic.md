
# Table **classify_social_characteristic**

| column_name                       | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                          | integer                     | YES           |                                                             |            |           |        |
| fk_abstract_object                | integer                     | YES           |                                                             |            |           |        |
| creator                           | integer                     | YES           |                                                             |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                             |            |           |        |
| begin_year                        | integer                     | YES           |                                                             |            |           |        |
| notes                             | text                        | YES           |                                                             |            |           |        |
| fk_social_characteristic          | integer                     | YES           |                                                             |            |           |        |
| end_year                          | integer                     | YES           |                                                             |            |           |        |
| pk_classify_social_characteristic | integer                     | NO            | nextval('bhp.classify_soch_pk_classify_soch_seq'::regclass) |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                             |            |           |        |
| association_reason                | text                        | YES           |                                                             |            |           |        |
