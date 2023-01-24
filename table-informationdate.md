
# Table **information_date**

| column_name                   | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| modifier                      | integer                     | YES           |                                                                   |            |           |        |
| hours                         | integer                     | YES           |                                                                   |            |           |        |
| notes_hour                    | text                        | YES           |                                                                   |            |           |        |
| date_margin                   | integer                     | YES           |                                                                   |            |           |        |
| concatenated_date             | character                   | YES           |                                                                   |            |           |        |
| concatenated_hour             | character                   | YES           |                                                                   |            |           |        |
| minutes                       | integer                     | YES           |                                                                   |            |           |        |
| creator                       | integer                     | YES           |                                                                   |            |           |        |
| certainty_hour                | integer                     | YES           |                                                                   |            |           |        |
| year                          | integer                     | YES           |                                                                   |            |           |        |
| date_hour_label               | text                        | YES           |                                                                   |            |           |        |
| notes                         | text                        | YES           |                                                                   |            |           |        |
| complement                    | text                        | YES           |                                                                   |            |           |        |
| pk_information_date           | integer                     | NO            | nextval('bhp.information_date_pk_information_date_seq'::regclass) |            |           |        |
| notes_date                    | integer                     | YES           | 3                                                                 |            |           |        |
| modification_time             | timestamp without time zone | YES           |                                                                   |            |           |        |
| fk_information                | integer                     | NO            |                                                                   |            |           |        |
| secondes                      | integer                     | YES           |                                                                   |            |           |        |
| fk_abob_type_information_date | integer                     | YES           |                                                                   |            |           |        |
| hour_margin                   | integer                     | YES           |                                                                   |            |           |        |
| day                           | integer                     | YES           |                                                                   |            |           |        |
| certainty_date                | integer                     | YES           | 1                                                                 |            |           |        |
| month                         | integer                     | YES           |                                                                   |            |           |        |
| creation_time                 | timestamp without time zone | YES           |                                                                   |            |           |        |
