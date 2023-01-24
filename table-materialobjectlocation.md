
# Table **material_object_location**

| column_name                 | data_type                   | is_nullable   | column_default                                                                    | Remarque   | Mapping   | Note   |
|:----------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------|:-----------|:----------|:-------|
| notes                       | text                        | YES           |                                                                                   |            |           |        |
| modifier                    | integer                     | YES           |                                                                                   |            |           |        |
| pk_material_object_location | integer                     | NO            | nextval('bhp.material_object_location_pk_material_object_location_seq'::regclass) |            |           |        |
| complete_location           | text                        | YES           |                                                                                   |            |           |        |
| fk_repository               | character varying           | YES           |                                                                                   |            |           |        |
| maob_identifier             | text                        | YES           |                                                                                   |            |           |        |
| creator                     | integer                     | YES           |                                                                                   |            |           |        |
| modification_time           | timestamp without time zone | YES           |                                                                                   |            |           |        |
| fk_collection               | character varying           | YES           |                                                                                   |            |           |        |
| fk_settlement               | character varying           | YES           |                                                                                   |            |           |        |
| is_visible                  | boolean                     | YES           |                                                                                   |            |           |        |
| concat_maob_location        | text                        | YES           |                                                                                   |            |           |        |
| fk_material_object          | integer                     | NO            |                                                                                   |            |           |        |
| creation_time               | timestamp without time zone | YES           |                                                                                   |            |           |        |
