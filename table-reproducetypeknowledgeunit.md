
# Table **reproduce_type_knowledge_unit**

| column_name                      | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:---------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                            | text                        | YES           |                                                                                     |            |           |        |
| creation_time                    | timestamp without time zone | YES           |                                                                                     |            |           |        |
| modification_time                | timestamp without time zone | YES           |                                                                                     |            |           |        |
| modifier                         | integer                     | YES           |                                                                                     |            |           |        |
| is_standard_reproduction         | boolean                     | YES           |                                                                                     |            |           |        |
| url_graphe                       | character varying           | YES           |                                                                                     |            |           |        |
| end_date                         | character varying           | YES           |                                                                                     |            |           |        |
| description                      | text                        | YES           |                                                                                     |            |           |        |
| pk_reproduce_type_knowledge_unit | integer                     | NO            | nextval('bhp.reproduce_type_knowledge_unit_pk_reproduce_type_k_unit_seq'::regclass) |            |           |        |
| fk_type_knowledge_unit           | character varying           | NO            |                                                                                     |            |           |        |
| begin_date                       | character varying           | YES           |                                                                                     |            |           |        |
| creator                          | integer                     | YES           |                                                                                     |            |           |        |
| fk_diob                          | integer                     | YES           |                                                                                     |            |           |        |
| reproduction_type                | character varying           | YES           |                                                                                     |            |           |        |
