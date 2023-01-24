
# Table **social_characteristic_text_property**

| column_name                            | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:---------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| property_type                          | character varying           | YES           |                                                                                          |            |           |        |
| concat_sctp                            | character varying           | YES           |                                                                                          |            |           |        |
| creator                                | integer                     | YES           |                                                                                          |            |           |        |
| modifier                               | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                      | timestamp without time zone | YES           |                                                                                          |            |           |        |
| text                                   | text                        | YES           |                                                                                          |            |           |        |
| creation_time                          | timestamp without time zone | YES           |                                                                                          |            |           |        |
| pk_social_characteristic_text_property | integer                     | NO            | nextval('bhp.social_characteristic_text_pr_pk_social_characteristic_text_seq'::regclass) |            |           |        |
| notes                                  | text                        | YES           |                                                                                          |            |           |        |
| lang_iso_code                          | character                   | YES           |                                                                                          |            |           |        |
| fk_social_characteristic               | integer                     | NO            |                                                                                          |            |           |        |
