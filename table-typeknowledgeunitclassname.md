
# Table **type_knowledge_unit_class_name**

| column_name                       | data_type                   | is_nullable   | column_default                                                                        | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| name                              | character varying           | YES           |                                                                                       |            |           |        |
| pk_type_knowledge_unit_class_name | integer                     | NO            | nextval('bhp.type_knowledge_unit_class_name_pk_type_k_unit_class_name_seq'::regclass) |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                       |            |           |        |
| creator                           | integer                     | YES           |                                                                                       |            |           |        |
| is_standard_name                  | boolean                     | YES           |                                                                                       |            |           |        |
| fk_type_knowledge_unit_class      | integer                     | NO            |                                                                                       |            |           |        |
| number_name                       | integer                     | YES           |                                                                                       |            |           |        |
| modifier                          | integer                     | YES           |                                                                                       |            |           |        |
| lang_iso                          | character                   | YES           |                                                                                       |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                       |            |           |        |
| notes                             | text                        | YES           |                                                                                       |            |           |        |
