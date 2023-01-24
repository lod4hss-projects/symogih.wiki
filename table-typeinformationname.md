
# Table **type_information_name**

| column_name              | data_type                   | is_nullable   | column_default                                                              | Remarque   | Mapping   | Note   |
|:-------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_type_information      | integer                     | NO            |                                                                             |            |           |        |
| modification_time        | timestamp without time zone | YES           |                                                                             |            |           |        |
| notes                    | text                        | YES           |                                                                             |            |           |        |
| pk_type_information_name | integer                     | NO            | nextval('bhp.type_information_name_pk_type_information_name_seq'::regclass) |            |           |        |
| name                     | character varying           | YES           |                                                                             |            |           |        |
| creator                  | integer                     | YES           |                                                                             |            |           |        |
| creation_time            | timestamp without time zone | YES           |                                                                             |            |           |        |
| is_standard_name         | boolean                     | YES           |                                                                             |            |           |        |
| modifier                 | integer                     | YES           |                                                                             |            |           |        |
| number_name              | integer                     | YES           |                                                                             |            |           |        |
| lang_iso                 | character                   | YES           |                                                                             |            |           |        |
| concat_tina              | character varying           | YES           |                                                                             |            |           |        |
