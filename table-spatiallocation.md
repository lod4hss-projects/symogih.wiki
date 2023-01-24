
# Table **spatial_location**

| column_name          | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:---------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| srid                 | integer                     | YES           | 4326                                                              |            |           |        |
| x_max_decimal        | numeric                     | YES           |                                                                   |            |           |        |
| bbox_wkt             | text                        | YES           |                                                                   |            |           |        |
| altitude             | numeric                     | YES           |                                                                   |            |           |        |
| y_max                | character varying           | YES           |                                                                   |            |           |        |
| modifier             | integer                     | YES           |                                                                   |            |           |        |
| x_min_decimal        | numeric                     | YES           |                                                                   |            |           |        |
| x_max                | character varying           | YES           |                                                                   |            |           |        |
| x_min                | character varying           | YES           |                                                                   |            |           |        |
| y_min                | character varying           | YES           |                                                                   |            |           |        |
| notes                | text                        | YES           |                                                                   |            |           |        |
| comment_end_year     | character varying           | YES           |                                                                   |            |           |        |
| pk_spatial_location  | integer                     | NO            | nextval('bhp.spatial_location_pk_spatial_location_seq'::regclass) |            |           |        |
| creation_time        | timestamp without time zone | YES           |                                                                   |            |           |        |
| modification_time    | timestamp without time zone | YES           |                                                                   |            |           |        |
| coordinate_system    | text                        | YES           |                                                                   |            |           |        |
| concat_standard_name | text                        | YES           |                                                                   |            |           |        |
| concat_splo          | character varying           | YES           |                                                                   |            |           |        |
| y_max_decimal        | numeric                     | YES           |                                                                   |            |           |        |
| begin_year           | integer                     | YES           |                                                                   |            |           |        |
| y_min_decimal        | numeric                     | YES           |                                                                   |            |           |        |
| description          | text                        | YES           |                                                                   |            |           |        |
| precision_measures   | character varying           | YES           |                                                                   |            |           |        |
| creator              | integer                     | YES           |                                                                   |            |           |        |
| comment_begin_year   | character varying           | YES           |                                                                   |            |           |        |
| end_year             | integer                     | YES           |                                                                   |            |           |        |
| fk_abob_type_splo    | integer                     | YES           |                                                                   |            |           |        |
