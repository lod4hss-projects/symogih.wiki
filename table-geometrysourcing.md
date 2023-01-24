
# Table **geometry_sourcing**

| column_name          | data_type                   | is_nullable   | column_default                                                      | Remarque   | Mapping   | Note   |
|:---------------------|:----------------------------|:--------------|:--------------------------------------------------------------------|:-----------|:----------|:-------|
| is_standard          | boolean                     | YES           |                                                                     |            |           |        |
| fk_digital_object    | integer                     | YES           |                                                                     |            |           |        |
| modification_time    | timestamp without time zone | YES           |                                                                     |            |           |        |
| fk_geometry          | integer                     | YES           |                                                                     |            |           |        |
| notes                | text                        | YES           |                                                                     |            |           |        |
| description          | text                        | YES           |                                                                     |            |           |        |
| fk_sourcing_entity   | character varying           | YES           |                                                                     |            |           |        |
| modifier             | integer                     | YES           |                                                                     |            |           |        |
| creation_time        | timestamp without time zone | YES           |                                                                     |            |           |        |
| exact_uri            | text                        | YES           |                                                                     |            |           |        |
| creator              | integer                     | YES           |                                                                     |            |           |        |
| exact_reference      | text                        | YES           |                                                                     |            |           |        |
| pk_geometry_sourcing | integer                     | NO            | nextval('bhp.geometry_sourcing_pk_geometry_sourcing_seq'::regclass) |            |           |        |
