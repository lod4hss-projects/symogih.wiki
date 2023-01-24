
# Table **associate_project_type**

| column_name               | data_type                   | is_nullable   | column_default                                                                | Remarque   | Mapping   | Note   |
|:--------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_abstract_object        | integer                     | YES           |                                                                               |            |           |        |
| modification_time         | timestamp without time zone | YES           |                                                                               |            |           |        |
| descriptif                | text                        | YES           |                                                                               |            |           |        |
| fk_object_prefix          | character varying           | YES           |                                                                               |            |           |        |
| notes                     | text                        | YES           |                                                                               |            |           |        |
| creator                   | integer                     | YES           |                                                                               |            |           |        |
| creation_time             | timestamp without time zone | YES           |                                                                               |            |           |        |
| pk_associate_project_type | integer                     | NO            | nextval('bhp.associate_project_type_pk_associate_project_type_seq'::regclass) |            |           |        |
| modifier                  | integer                     | YES           |                                                                               |            |           |        |
| fk_collective_actor       | integer                     | YES           |                                                                               |            |           |        |
