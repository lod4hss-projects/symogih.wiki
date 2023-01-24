
# Table **concrete_form_imco_text_property**

| column_name                         | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                            | integer                     | YES           |                                                                                          |            |           |        |
| pk_concrete_form_imco_text_property | integer                     | NO            | nextval('bhp.concrete_form_imco_text_prope_pk_concrete_form_imco_text_pr_seq'::regclass) |            |           |        |
| concat_cfitp                        | character varying           | YES           |                                                                                          |            |           |        |
| property_type                       | character varying           | YES           |                                                                                          |            |           |        |
| fk_concrete_form_imco               | integer                     | NO            |                                                                                          |            |           |        |
| text                                | text                        | YES           |                                                                                          |            |           |        |
| modification_time                   | timestamp without time zone | YES           |                                                                                          |            |           |        |
| notes                               | text                        | YES           |                                                                                          |            |           |        |
| creation_time                       | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                             | integer                     | YES           |                                                                                          |            |           |        |
| lang_iso_code                       | character                   | YES           |                                                                                          |            |           |        |
