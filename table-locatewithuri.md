
# Table **locate_with_uri**

| column_name                  | data_type                   | is_nullable   | column_default                                                  | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:----------------------------------------------------------------|:-----------|:----------|:-------|
| creation_time                | timestamp without time zone | YES           |                                                                 |            |           |        |
| modifier                     | integer                     | YES           |                                                                 |            |           |        |
| fk_abob_type_locate_with_uri | integer                     | YES           |                                                                 |            |           |        |
| pk_locate_with_uri           | integer                     | NO            | nextval('bhp.locate_with_uri_pk_locate_with_uri_seq'::regclass) |            |           |        |
| comment_end_date             | text                        | YES           |                                                                 |            |           |        |
| is_standard_location         | boolean                     | YES           |                                                                 |            |           |        |
| fk_resource_address          | integer                     | YES           |                                                                 |            |           |        |
| notes                        | text                        | YES           |                                                                 |            |           |        |
| begin_date                   | character varying           | YES           |                                                                 |            |           |        |
| fk_located_object            | character varying           | YES           |                                                                 |            |           |        |
| creator                      | integer                     | YES           |                                                                 |            |           |        |
| end_date                     | character varying           | YES           |                                                                 |            |           |        |
| is_standard_located_object   | boolean                     | YES           |                                                                 |            |           |        |
| comment_begin_date           | text                        | YES           |                                                                 |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                                                 |            |           |        |
| concat_lowu                  | character varying           | YES           |                                                                 |            |           |        |
| association_reason           | text                        | YES           |                                                                 |            |           |        |
| object_label                 | text                        | YES           |                                                                 |            |           |        |
