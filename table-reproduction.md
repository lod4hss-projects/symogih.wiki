
# Table **reproduction**

| column_name                        | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:-----------------------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| is_partial_reproduction            | boolean                     | YES           |                                                           |            |           |        |
| reproducing_object_exact_uri       | text                        | YES           |                                                           |            |           |        |
| modifier                           | integer                     | YES           |                                                           |            |           |        |
| creation_time                      | timestamp without time zone | YES           |                                                           |            |           |        |
| concat_repr                        | character varying           | YES           |                                                           |            |           |        |
| reproduced_object_label            | text                        | YES           |                                                           |            |           |        |
| fk_reproduced_object               | character varying           | YES           |                                                           |            |           |        |
| modification_time                  | timestamp without time zone | YES           |                                                           |            |           |        |
| complement                         | text                        | YES           |                                                           |            |           |        |
| reproduced_object_exact_uri        | text                        | YES           |                                                           |            |           |        |
| concat_classes                     | text                        | YES           |                                                           |            |           |        |
| reproducing_object_exact_reference | text                        | YES           |                                                           |            |           |        |
| notes                              | text                        | YES           |                                                           |            |           |        |
| reproducing_object_label           | text                        | YES           |                                                           |            |           |        |
| reproduced_object_exact_reference  | text                        | YES           |                                                           |            |           |        |
| fk_abob_type_reproduction          | integer                     | YES           |                                                           |            |           |        |
| description                        | text                        | YES           |                                                           |            |           |        |
| pk_reproduction                    | integer                     | NO            | nextval('bhp.reproduction_pk_reproduction_seq'::regclass) |            |           |        |
| fk_reproducing_object              | character varying           | YES           |                                                           |            |           |        |
| creator                            | integer                     | YES           |                                                           |            |           |        |
