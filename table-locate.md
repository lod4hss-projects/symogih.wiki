
# Table **locate**

| column_name                  | data_type                   | is_nullable   | column_default                                | Remarque   | Mapping   | Note   |
|:-----------------------------|:----------------------------|:--------------|:----------------------------------------------|:-----------|:----------|:-------|
| comment_end_date             | character varying           | YES           |                                               |            |           |        |
| is_standard_gazetteer_object | boolean                     | YES           |                                               |            |           |        |
| end_date                     | character varying           | YES           |                                               |            |           |        |
| fk_named_place               | integer                     | YES           |                                               |            |           |        |
| modification_time            | timestamp without time zone | YES           |                                               |            |           |        |
| fk_spatial_location          | integer                     | YES           |                                               |            |           |        |
| certainty_location           | integer                     | YES           | 1                                             |            |           |        |
| modifier                     | integer                     | YES           |                                               |            |           |        |
| creation_time                | timestamp without time zone | YES           |                                               |            |           |        |
| fk_gazetteer_object          | character varying           | YES           |                                               |            |           |        |
| association_reason           | text                        | YES           |                                               |            |           |        |
| notes                        | text                        | YES           |                                               |            |           |        |
| comment_begin_date           | character varying           | YES           |                                               |            |           |        |
| object_label                 | text                        | YES           |                                               |            |           |        |
| begin_date                   | character varying           | YES           |                                               |            |           |        |
| pk_locate                    | integer                     | NO            | nextval('bhp.locate_pk_locate_seq'::regclass) |            |           |        |
| creator                      | integer                     | YES           |                                               |            |           |        |
| is_standard_location         | boolean                     | YES           |                                               |            |           |        |
