
# Table **type_knowledge_unit_modification**

| column_name                         | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:------------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| url_old_mcd                         | character varying           | YES           |                                                                                     |            |           |        |
| date                                | character varying           | YES           |                                                                                     |            |           |        |
| creation_time                       | timestamp without time zone | YES           |                                                                                     |            |           |        |
| creator                             | integer                     | YES           |                                                                                     |            |           |        |
| modification_time                   | timestamp without time zone | YES           |                                                                                     |            |           |        |
| fk_type_knowledge_unit              | character varying           | NO            |                                                                                     |            |           |        |
| notes                               | text                        | YES           |                                                                                     |            |           |        |
| content                             | text                        | YES           |                                                                                     |            |           |        |
| modifier                            | integer                     | YES           |                                                                                     |            |           |        |
| pk_type_knowledge_unit_modification | integer                     | NO            | nextval('bhp.type_knowledge_unit_modif_pk_type_knowledge_unit_modif_seq'::regclass) |            |           |        |
