
# Table **reproduce_documentation**

| column_name                | data_type                   | is_nullable   | column_default                                                                  | Remarque   | Mapping   | Note   |
|:---------------------------|:----------------------------|:--------------|:--------------------------------------------------------------------------------|:-----------|:----------|:-------|
| creation_time              | timestamp without time zone | YES           |                                                                                 |            |           |        |
| pk_reproduce_documentation | integer                     | NO            | nextval('bhp.reproduce_documentation_pk_reproduce_documentation_seq'::regclass) |            |           |        |
| creator                    | integer                     | YES           |                                                                                 |            |           |        |
| view_time_begin            | character varying           | YES           |                                                                                 |            |           |        |
| notes                      | text                        | YES           |                                                                                 |            |           |        |
| fk_digital_object          | integer                     | NO            |                                                                                 |            |           |        |
| fk_documentation           | integer                     | NO            |                                                                                 |            |           |        |
| view_time_end              | character varying           | YES           |                                                                                 |            |           |        |
| if_publish_diob_on_web     | boolean                     | YES           |                                                                                 |            |           |        |
| modifier                   | integer                     | YES           |                                                                                 |            |           |        |
| description                | text                        | YES           |                                                                                 |            |           |        |
| modification_time          | timestamp without time zone | YES           |                                                                                 |            |           |        |
