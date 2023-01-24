
# Table **classify_material_object**

| column_name                 | data_type                   | is_nullable   | column_default                                                                    | Remarque   | Mapping   | Note   |
|:----------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_abstract_object          | integer                     | NO            |                                                                                   |            |           |        |
| creator                     | integer                     | YES           |                                                                                   |            |           |        |
| association_reason          | character varying           | YES           |                                                                                   |            |           |        |
| modifier                    | integer                     | YES           |                                                                                   |            |           |        |
| fk_material_object          | integer                     | NO            |                                                                                   |            |           |        |
| pk_classify_material_object | integer                     | NO            | nextval('bhp.classify_material_object_pk_classify_material_object_seq'::regclass) |            |           |        |
| modification_time           | timestamp without time zone | YES           |                                                                                   |            |           |        |
| end_year                    | integer                     | YES           |                                                                                   |            |           |        |
| notes                       | character varying           | YES           |                                                                                   |            |           |        |
| begin_year                  | integer                     | YES           |                                                                                   |            |           |        |
| creation_time               | timestamp without time zone | YES           |                                                                                   |            |           |        |
