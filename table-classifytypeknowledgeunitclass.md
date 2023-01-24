
# Table **classify_type_knowledge_unit_class**

| column_name                           | data_type                   | is_nullable   | column_default                                                                          | Remarque   | Mapping   | Note   |
|:--------------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_type_knowledge_unit_class2         | integer                     | NO            |                                                                                         |            |           |        |
| creation_time                         | timestamp without time zone | YES           |                                                                                         |            |           |        |
| association_type                      | character varying           | YES           |                                                                                         |            |           |        |
| description                           | text                        | YES           |                                                                                         |            |           |        |
| fk_type_knowledge_unit_class1         | integer                     | NO            |                                                                                         |            |           |        |
| modification_time                     | timestamp without time zone | YES           |                                                                                         |            |           |        |
| modifier                              | integer                     | YES           |                                                                                         |            |           |        |
| notes                                 | text                        | YES           |                                                                                         |            |           |        |
| creator                               | integer                     | YES           |                                                                                         |            |           |        |
| pk_classify_type_knowledge_unit_class | integer                     | NO            | nextval('bhp.classify_type_knowledge_unit_class_pk_classify_type_k_unit_seq'::regclass) |            |           |        |
