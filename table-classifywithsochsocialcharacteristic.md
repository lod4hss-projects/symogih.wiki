
# Table **classify_with_soch_social_characteristic**

| column_name                                 | data_type                   | is_nullable   | column_default                                                                  | Remarque   | Mapping   | Note   |
|:--------------------------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_classify_with_soch_social_characteristic | integer                     | NO            | nextval('bhp.classify_with_soch_soch_pk_classify_with_soch_soch_seq'::regclass) |            |           |        |
| begin_year                                  | integer                     | YES           |                                                                                 |            |           |        |
| modification_time                           | timestamp without time zone | YES           |                                                                                 |            |           |        |
| association_reason                          | text                        | YES           |                                                                                 |            |           |        |
| fk_social_characteristic1                   | integer                     | YES           |                                                                                 |            |           |        |
| modifier                                    | integer                     | YES           |                                                                                 |            |           |        |
| end_year                                    | integer                     | YES           |                                                                                 |            |           |        |
| creation_time                               | timestamp without time zone | YES           |                                                                                 |            |           |        |
| fk_social_characteristic2                   | integer                     | YES           |                                                                                 |            |           |        |
| notes                                       | text                        | YES           |                                                                                 |            |           |        |
| creator                                     | integer                     | YES           |                                                                                 |            |           |        |
