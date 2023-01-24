
# Table **content_numeric_property**

| column_name                 | data_type                   | is_nullable   | column_default                                                                    | Remarque   | Mapping   | Note   |
|:----------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creation_time               | timestamp without time zone | YES           |                                                                                   |            |           |        |
| fk_abob_measurement_unit    | integer                     | YES           |                                                                                   |            |           |        |
| fk_abob_value_type          | integer                     | YES           |                                                                                   |            |           |        |
| modifier                    | integer                     | YES           |                                                                                   |            |           |        |
| pk_content_numeric_property | integer                     | NO            | nextval('bhp.content_numeric_property_pk_content_numeric_property_seq'::regclass) |            |           |        |
| modification_time           | timestamp without time zone | YES           |                                                                                   |            |           |        |
| notes                       | text                        | YES           |                                                                                   |            |           |        |
| fk_content                  | integer                     | NO            |                                                                                   |            |           |        |
| numeric_value               | numeric                     | YES           |                                                                                   |            |           |        |
| creator                     | integer                     | YES           |                                                                                   |            |           |        |
| value_as_in_source          | text                        | YES           |                                                                                   |            |           |        |
| lang_iso_code               | character                   | YES           |                                                                                   |            |           |        |
