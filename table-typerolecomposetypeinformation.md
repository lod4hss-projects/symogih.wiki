
# Table **type_role_compose_type_information**

| column_name                           | data_type                   | is_nullable   | column_default                                                                           | Remarque   | Mapping   | Note   |
|:--------------------------------------|:----------------------------|:--------------|:-----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| possible_objects                      | character varying           | YES           |                                                                                          |            |           |        |
| creation_time                         | timestamp without time zone | YES           |                                                                                          |            |           |        |
| notes                                 | text                        | YES           |                                                                                          |            |           |        |
| end_date_association                  | character varying           | YES           |                                                                                          |            |           |        |
| description                           | text                        | YES           |                                                                                          |            |           |        |
| cardinality                           | integer                     | YES           | 1                                                                                        |            |           |        |
| pk_type_role_compose_type_information | integer                     | NO            | nextval('bhp.type_role_compose_type_inform_pk_type_role_compose_type_inf_seq'::regclass) |            |           |        |
| weight                                | integer                     | YES           |                                                                                          |            |           |        |
| creator                               | integer                     | YES           |                                                                                          |            |           |        |
| fk_type_information                   | integer                     | NO            |                                                                                          |            |           |        |
| modifier                              | integer                     | YES           |                                                                                          |            |           |        |
| modification_time                     | timestamp without time zone | YES           |                                                                                          |            |           |        |
| is_dissociated                        | boolean                     | YES           |                                                                                          |            |           |        |
| fk_type_role                          | integer                     | NO            |                                                                                          |            |           |        |
| complement                            | text                        | YES           |                                                                                          |            |           |        |
