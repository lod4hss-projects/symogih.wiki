
# Table **immovable_construction_text_property**

| column_name                             | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modification_time                       | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creation_time                           | timestamp without time zone | YES           |                                                                                          |            |           |        |
| concat_ictp                             | character varying           | YES           |                                                                                          |            |           |        |
| lang_iso_code                           | character                   | YES           |                                                                                          |            |           |        |
| notes                                   | text                        | YES           |                                                                                          |            |           |        |
| text                                    | text                        | YES           |                                                                                          |            |           |        |
| creator                                 | integer                     | YES           |                                                                                          |            |           |        |
| modifier                                | integer                     | YES           |                                                                                          |            |           |        |
| pk_immovable_construction_text_property | integer                     | NO            | nextval('bhp.immovable_construction_text_p_pk_immovable_construction_tex_seq'::regclass) |            |           |        |
| property_type                           | character varying           | YES           |                                                                                          |            |           |        |
| fk_immovable_construction               | integer                     | NO            |                                                                                          |            |           |        |
