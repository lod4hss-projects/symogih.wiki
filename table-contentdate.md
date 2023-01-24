
# Table **content_date**

| column_name               | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:--------------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| concatenated_hour         | character varying           | YES           |                                                           |            |           |        |
| notes_hour                | text                        | YES           |                                                           |            |           |        |
| concatenated_date         | character varying           | YES           |                                                           |            |           |        |
| pk_content_date           | integer                     | NO            | nextval('bhp.content_date_pk_content_date_seq'::regclass) |            |           |        |
| certainty_date            | integer                     | YES           |                                                           |            |           |        |
| date_hour_label           | text                        | YES           |                                                           |            |           |        |
| creator                   | integer                     | YES           |                                                           |            |           |        |
| date_margin               | integer                     | YES           |                                                           |            |           |        |
| hour_margin               | integer                     | YES           |                                                           |            |           |        |
| modification_time         | timestamp without time zone | YES           |                                                           |            |           |        |
| notes_date                | text                        | YES           |                                                           |            |           |        |
| certainty_hour            | integer                     | YES           |                                                           |            |           |        |
| day                       | integer                     | YES           |                                                           |            |           |        |
| month                     | integer                     | YES           |                                                           |            |           |        |
| year                      | integer                     | YES           |                                                           |            |           |        |
| secondes                  | integer                     | YES           |                                                           |            |           |        |
| minutes                   | integer                     | YES           |                                                           |            |           |        |
| fk_content                | integer                     | NO            |                                                           |            |           |        |
| hours                     | integer                     | YES           |                                                           |            |           |        |
| modifier                  | integer                     | YES           |                                                           |            |           |        |
| creation_time             | timestamp without time zone | YES           |                                                           |            |           |        |
| complement                | text                        | YES           |                                                           |            |           |        |
| fk_abob_type_content_date | integer                     | YES           |                                                           |            |           |        |
| notes                     | text                        | YES           |                                                           |            |           |        |
