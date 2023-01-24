
# Table **associate_spatial_data_cfic**

| column_name                    | data_type                   | is_nullable   | column_default                                                                          | Remarque   | Mapping   | Note   |
|:-------------------------------|:----------------------------|:--------------|:----------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| fk_concrete_form_imco          | integer                     | YES           |                                                                                         |            |           |        |
| creator                        | integer                     | YES           |                                                                                         |            |           |        |
| creation_time                  | timestamp without time zone | YES           |                                                                                         |            |           |        |
| modifier                       | integer                     | YES           |                                                                                         |            |           |        |
| fk_digital_object              | integer                     | YES           |                                                                                         |            |           |        |
| modification_time              | timestamp without time zone | YES           |                                                                                         |            |           |        |
| pk_associate_spatial_data_cfic | integer                     | NO            | nextval('bhp.associate_spatial_data_cfic_pk_associate_spatial_data_cfic_seq'::regclass) |            |           |        |
| fk_geometry                    | integer                     | YES           |                                                                                         |            |           |        |
