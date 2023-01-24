
# Table **content_role_text_property**

| column_name                             | data_type                   | is_nullable   | column_default                                                                        | Remarque   | Mapping   | Note   |
|:----------------------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| lang_iso_code                           | character                   | YES           |                                                                                       |            |           |        |
| creation_time                           | timestamp without time zone | YES           |                                                                                       |            |           |        |
| notes                                   | text                        | YES           |                                                                                       |            |           |        |
| is_label                                | boolean                     | YES           |                                                                                       |            |           |        |
| concat_crtp                             | character varying           | YES           |                                                                                       |            |           |        |
| fk_content_role                         | integer                     | NO            |                                                                                       |            |           |        |
| fk_abob_type_content_role_text_property | integer                     | NO            |                                                                                       |            |           |        |
| modifier                                | integer                     | YES           |                                                                                       |            |           |        |
| modification_time                       | timestamp without time zone | YES           |                                                                                       |            |           |        |
| creator                                 | integer                     | YES           |                                                                                       |            |           |        |
| text                                    | text                        | YES           |                                                                                       |            |           |        |
| pk_content_role_text_property           | integer                     | NO            | nextval('bhp.content_role_text_property_pk_content_role_text_property_seq'::regclass) |            |           |        |
