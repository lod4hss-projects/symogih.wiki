
# Table **annotation**

| column_name       | data_type                   | is_nullable   | column_default                                        | Remarque   | Mapping   | Note   |
|:------------------|:----------------------------|:--------------|:------------------------------------------------------|:-----------|:----------|:-------|
| pk_annotation     | integer                     | NO            | nextval('bhp.annotation_pk_annotation_seq'::regclass) |            |           |        |
| object_type       | text                        | YES           |                                                       |            |           |        |
| url               | text                        | YES           |                                                       |            |           |        |
| tag               | text                        | YES           |                                                       |            |           |        |
| code              | character varying           | YES           |                                                       |            |           |        |
| annotation        | text                        | YES           |                                                       |            |           |        |
| standard_date     | character varying           | YES           |                                                       |            |           |        |
| modifier          | integer                     | YES           |                                                       |            |           |        |
| creator           | integer                     | YES           |                                                       |            |           |        |
| object_label      | text                        | YES           |                                                       |            |           |        |
| creation_time     | timestamp without time zone | YES           |                                                       |            |           |        |
| modification_time | timestamp without time zone | YES           |                                                       |            |           |        |
| fk_object         | character varying           | YES           |                                                       |            |           |        |
