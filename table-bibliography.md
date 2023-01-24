
# Table **bibliography**

| column_name            | data_type                   | is_nullable   | column_default                                            | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:----------------------------------------------------------|:-----------|:----------|:-------|
| modification_time      | timestamp without time zone | YES           |                                                           |            |           |        |
| recomposed_reference   | text                        | YES           |                                                           |            |           |        |
| creation_time          | timestamp without time zone | YES           |                                                           |            |           |        |
| fk_nid                 | integer                     | YES           |                                                           |            |           |        |
| modifier               | integer                     | YES           |                                                           |            |           |        |
| standard_text_property | text                        | YES           |                                                           |            |           |        |
| concat_bibl            | character varying           | YES           |                                                           |            |           |        |
| pk_bibliography        | integer                     | NO            | nextval('bhp.bibliography_pk_bibliography_seq'::regclass) |            |           |        |
| authors_list           | text                        | YES           |                                                           |            |           |        |
| biblio_type            | character varying           | YES           |                                                           |            |           |        |
| count_text_property    | integer                     | YES           | 0                                                         |            |           |        |
| creator                | integer                     | YES           |                                                           |            |           |        |
| year                   | integer                     | YES           |                                                           |            |           |        |
