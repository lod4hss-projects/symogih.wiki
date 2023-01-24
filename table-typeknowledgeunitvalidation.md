
# Table **type_knowledge_unit_validation**

| column_name                       | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                          | integer                     | YES           |                                                                                     |            |           |        |
| pk_type_knowledge_unit_validation | integer                     | NO            | nextval('bhp.type_knowledge_unit_valid_pk_type_knowledge_unit_valid_seq'::regclass) |            |           |        |
| fk_type_knowledge_unit            | character varying           | NO            |                                                                                     |            |           |        |
| creator                           | integer                     | YES           |                                                                                     |            |           |        |
| is_valid                          | boolean                     | YES           |                                                                                     |            |           |        |
| notes                             | text                        | YES           |                                                                                     |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                     |            |           |        |
| fk_user                           | integer                     | YES           |                                                                                     |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                     |            |           |        |
