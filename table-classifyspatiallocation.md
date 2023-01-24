
# Table **classify_spatial_location**

| column_name                  | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| pk_classify_spatial_location | integer                     | NO            | nextval('bhp.classify_spatial_location_pk_classify_spatial_location_seq'::regclass) |            |           |        |
| begin_year                   | integer                     | YES           |                                                                                     |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                                                                     |            |           |        |
| modifier                     | integer                     | YES           |                                                                                     |            |           |        |
| end_year                     | integer                     | YES           |                                                                                     |            |           |        |
| creator                      | integer                     | YES           |                                                                                     |            |           |        |
| fk_spatial_location          | integer                     | NO            |                                                                                     |            |           |        |
| creation_time                | timestamp without time zone | YES           |                                                                                     |            |           |        |
| notes                        | text                        | YES           |                                                                                     |            |           |        |
| association_reason           | text                        | YES           |                                                                                     |            |           |        |
| fk_abstract_object           | integer                     | NO            |                                                                                     |            |           |        |
