
# Table **classify_type_knowledge_unit**

| column_name                     | data_type                   | is_nullable   | column_default                                                                    | Remarque   | Mapping   | Note   |
|:--------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                           | text                        | YES           |                                                                                   |            |           |        |
| fk_type_knowledge_unit_class    | integer                     | YES           |                                                                                   |            |           |        |
| modification_time               | timestamp without time zone | YES           |                                                                                   |            |           |        |
| modifier                        | integer                     | YES           |                                                                                   |            |           |        |
| creator                         | integer                     | YES           |                                                                                   |            |           |        |
| fk_type_knowledge_unit          | character varying           | NO            |                                                                                   |            |           |        |
| specification                   | text                        | YES           |                                                                                   |            |           |        |
| pk_classify_type_knowledge_unit | integer                     | NO            | nextval('bhp.classify_type_knowledge_unit_pk_classify_type_k_unit_seq'::regclass) |            |           |        |
| creation_time                   | timestamp without time zone | YES           |                                                                                   |            |           |        |
