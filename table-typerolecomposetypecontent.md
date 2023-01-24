
# Table **type_role_compose_type_content**

| column_name                       | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:----------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| cardinality                       | integer                     | YES           | 1                                                                                        |            |           |        |
| fk_type_content                   | integer                     | NO            |                                                                                          |            |           |        |
| modification_time                 | timestamp without time zone | YES           |                                                                                          |            |           |        |
| creator                           | integer                     | YES           |                                                                                          |            |           |        |
| complement                        | text                        | YES           |                                                                                          |            |           |        |
| weight                            | integer                     | YES           |                                                                                          |            |           |        |
| creation_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| possible_objects                  | character varying           | YES           |                                                                                          |            |           |        |
| pk_type_role_compose_type_content | integer                     | NO            | nextval('bhp.type_role_compose_type_conten_pk_type_role_compose_type_con_seq'::regclass) |            |           |        |
| is_dissociated                    | boolean                     | YES           |                                                                                          |            |           |        |
| fk_type_role                      | integer                     | NO            |                                                                                          |            |           |        |
| modifier                          | integer                     | YES           |                                                                                          |            |           |        |
| end_date_association              | character varying           | YES           |                                                                                          |            |           |        |
| notes                             | text                        | YES           |                                                                                          |            |           |        |
| description                       | text                        | YES           |                                                                                          |            |           |        |
