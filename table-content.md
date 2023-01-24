
# Table **content**

| column_name                   | data_type                   | is_nullable   | column_default                                  | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:------------------------------------------------|:-----------|:----------|:-------|
| exact_uri                     | text                        | YES           |                                                 |            |           |        |
| sourcing_concat_standard_name | text                        | YES           |                                                 |            |           |        |
| fk_type_content               | integer                     | NO            | 3                                               |            |           |        |
| is_rdf_publishable            | boolean                     | NO            | false                                           |            |           |        |
| fk_sourcing_entity            | character varying           | YES           |                                                 |            |           |        |
| notes                         | text                        | YES           |                                                 |            |           |        |
| is_web_publishable            | boolean                     | YES           | false                                           |            |           |        |
| content_label                 | text                        | YES           |                                                 |            |           |        |
| pk_content                    | integer                     | NO            | nextval('bhp.content_pk_content_seq'::regclass) |            |           |        |
| standard_date_type            | character varying           | YES           |                                                 |            |           |        |
| exact_reference               | text                        | YES           |                                                 |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                 |            |           |        |
| sourcing_type                 | smallint                    | YES           |                                                 |            |           |        |
| concat_cont                   | character varying           | YES           |                                                 |            |           |        |
| is_visible                    | boolean                     | YES           | true                                            |            |           |        |
| creator                       | integer                     | YES           |                                                 |            |           |        |
| modifier                      | integer                     | YES           |                                                 |            |           |        |
| sourcing_reliability_degree   | smallint                    | YES           | 3                                               |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                 |            |           |        |
| standard_date                 | character varying           | YES           |                                                 |            |           |        |
