
# Table **material_object_composition**

| column_name                    | data_type                   | is_nullable   | column_default                                                                          | Remarque   | Mapping   | Note   |
|:-------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creation_time                  | timestamp without time zone | YES           |                                                                                         |            |           |        |
| modifier                       | integer                     | YES           |                                                                                         |            |           |        |
| pk_material_object_composition | integer                     | NO            | nextval('bhp.material_object_composition_pk_material_object_composition_seq'::regclass) |            |           |        |
| modification_time              | timestamp without time zone | YES           |                                                                                         |            |           |        |
| fk_material_object_parent      | integer                     | YES           |                                                                                         |            |           |        |
| fk_material_object             | integer                     | NO            |                                                                                         |            |           |        |
| creator                        | integer                     | YES           |                                                                                         |            |           |        |
| notes                          | text                        | YES           |                                                                                         |            |           |        |
