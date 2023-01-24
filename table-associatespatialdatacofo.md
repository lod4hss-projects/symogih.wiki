
# Table **associate_spatial_data_cofo**

| column_name                    | data_type                   | is_nullable   | column_default                                                                          | Remarque   | Mapping   | Note   |
|:-------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| modification_time              | timestamp without time zone | YES           |                                                                                         |            |           |        |
| fk_concrete_form               | integer                     | YES           |                                                                                         |            |           |        |
| modifier                       | integer                     | YES           |                                                                                         |            |           |        |
| association_reason             | text                        | YES           |                                                                                         |            |           |        |
| creator                        | integer                     | YES           |                                                                                         |            |           |        |
| pk_associate_spatial_data_cofo | integer                     | NO            | nextval('bhp.associate_spatial_data_cofo_pk_associate_spatial_data_cofo_seq'::regclass) |            |           |        |
| notes                          | text                        | YES           |                                                                                         |            |           |        |
| creation_time                  | timestamp without time zone | YES           |                                                                                         |            |           |        |
| fk_geometry                    | integer                     | YES           |                                                                                         |            |           |        |
| fk_digital_object              | integer                     | YES           |                                                                                         |            |           |        |
