
# Table **documentation**

| column_name                           | data_type                   | is_nullable   | column_default                                              | Remarque   | Mapping   | Note   |
|:--------------------------------------|:----------------------------|:--------------|:------------------------------------------------------------|:-----------|:----------|:-------|
| description                           | text                        | YES           |                                                             |            |           |        |
| fk_abstract_object_type_documentation | integer                     | YES           |                                                             |            |           |        |
| exact_date                            | character varying           | YES           |                                                             |            |           |        |
| documenting_entity_year               | integer                     | YES           |                                                             |            |           |        |
| is_source_identification_object       | boolean                     | YES           |                                                             |            |           |        |
| pk_documentation                      | integer                     | NO            | nextval('bhp.documentation_pk_documentation_seq'::regclass) |            |           |        |
| modification_time                     | timestamp without time zone | YES           |                                                             |            |           |        |
| exact_title                           | text                        | YES           |                                                             |            |           |        |
| exact_uri                             | text                        | YES           |                                                             |            |           |        |
| exact_reference                       | character varying           | YES           |                                                             |            |           |        |
| modifier                              | integer                     | YES           |                                                             |            |           |        |
| notes                                 | text                        | YES           |                                                             |            |           |        |
| fk_documented_object                  | character varying           | YES           |                                                             |            |           |        |
| documented_object_label               | text                        | YES           |                                                             |            |           |        |
| exact_date_comment                    | character varying           | YES           |                                                             |            |           |        |
| concat_docu                           | character varying           | YES           |                                                             |            |           |        |
| identifier                            | character varying           | YES           |                                                             |            |           |        |
| recomposed_documentation              | text                        | YES           |                                                             |            |           |        |
| fk_documenting_entity                 | character varying           | YES           |                                                             |            |           |        |
| creation_time                         | timestamp without time zone | YES           |                                                             |            |           |        |
| separator                             | character varying           | YES           |                                                             |            |           |        |
| long_lasting_identifier               | character varying           | YES           |                                                             |            |           |        |
| creator                               | integer                     | YES           |                                                             |            |           |        |
