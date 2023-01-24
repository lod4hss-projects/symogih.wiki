
# Table **bibliography_text_property**

| column_name                   | data_type                   | is_nullable   | column_default                                                                        | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_bibliography_text_property | integer                     | NO            | nextval('bhp.bibliography_text_property_pk_bibliography_text_property_seq'::regclass) |            |           |        |
| creator                       | integer                     | YES           |                                                                                       |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                                                       |            |           |        |
| fk_bibliography               | integer                     | NO            |                                                                                       |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                                                       |            |           |        |
| modifier                      | integer                     | YES           |                                                                                       |            |           |        |
| text                          | text                        | YES           |                                                                                       |            |           |        |
| concat_bitp                   | character varying           | YES           |                                                                                       |            |           |        |
| lang_iso_code                 | character                   | YES           |                                                                                       |            |           |        |
| property_type                 | character varying           | YES           |                                                                                       |            |           |        |
| notes                         | text                        | YES           |                                                                                       |            |           |        |
