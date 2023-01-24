
# Table **social_characteristic_name**

| column_name                   | data_type                   | is_nullable   | column_default                                                                        | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| begin_year                    | integer                     | YES           |                                                                                       |            |           |        |
| comment_begin_year            | character varying           | YES           |                                                                                       |            |           |        |
| comment_end_year              | character varying           | YES           |                                                                                       |            |           |        |
| end_year                      | integer                     | YES           |                                                                                       |            |           |        |
| concat_scna                   | character varying           | YES           |                                                                                       |            |           |        |
| is_standard_name              | boolean                     | YES           |                                                                                       |            |           |        |
| begin_day                     | integer                     | YES           |                                                                                       |            |           |        |
| fk_social_characteristic      | integer                     | NO            |                                                                                       |            |           |        |
| lang_iso                      | character                   | YES           |                                                                                       |            |           |        |
| pk_social_characteristic_name | integer                     | NO            | nextval('bhp.social_characteristic_name_pk_social_characteristic_name_seq'::regclass) |            |           |        |
| begin_month                   | integer                     | YES           |                                                                                       |            |           |        |
| end_month                     | integer                     | YES           |                                                                                       |            |           |        |
| name                          | character varying           | YES           |                                                                                       |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                                                       |            |           |        |
| fk_abob_soch_name_type        | integer                     | YES           |                                                                                       |            |           |        |
| name_number                   | integer                     | YES           |                                                                                       |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                                                       |            |           |        |
| notes                         | text                        | YES           |                                                                                       |            |           |        |
| creator                       | integer                     | YES           |                                                                                       |            |           |        |
| name_type                     | character varying           | YES           |                                                                                       |            |           |        |
| modifier                      | integer                     | YES           |                                                                                       |            |           |        |
| end_day                       | integer                     | YES           |                                                                                       |            |           |        |
