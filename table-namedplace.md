
# Table **named_place**

| column_name            | data_type                   | is_nullable   | column_default                                          | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:--------------------------------------------------------|:-----------|:----------|:-------|
| notes_end              | character                   | YES           |                                                         | Qualifie le début d'existence du lieu           |           |  Voir Compléments.      |
| fk_abob_type_napl      | integer                     | YES           |                                                         |  Type de lieu. Probablement à considérer comme des classes différentes.         |           |Voir Compléments.        |
| certainty_begin        | character                   | YES           |                                                         | Certitude de l'année de début d'existence du lieu.|           |Voir Compléments.|
| concat_classes         | text                        | YES           |                                                         |            |           |        |
| concat_standard_name   | character varying           | YES           |                                                         |            |           |        |
| concat_napl            | character varying           | YES           |                                                         |            |           |        |
| modifier               | integer                     | YES           |                                                         |            |           |        |
| comment_begin_year     | character varying           | YES           |                                                         |            |           |        |
| pk_named_place         | integer                     | NO            | nextval('bhp.named_place_pk_named_place_seq'::regclass) |            |           |        |
| begin_year             | integer                     | YES           |                                                         |            |           |        |
| notes                  | text                        | YES           |                                                         |            |           |        |
| concat_names           | text                        | YES           |                                                         |            |           |        |
| standard_latitude      | numeric                     | YES           |                                                         |            |           |        |
| creator                | integer                     | YES           |                                                         |            |           |        |
| comment_end_year       | character varying           | YES           |                                                         |            |           |        |
| count_text_property    | integer                     | YES           | 0                                                       |            |           |        |
| certainty_end          | character                   | YES           |                                                         |            |           |        |
| creation_time          | timestamp without time zone | YES           |                                                         |            |           |        |
| end_year               | integer                     | YES           |                                                         |            |           |        |
| standard_longitude     | numeric                     | YES           |                                                         |            |           |        |
| modification_time      | timestamp without time zone | YES           |                                                         |            |           |        |
| notes_begin            | character                   | YES           |                                                         |            |           |        |
| historical_period      | character varying           | YES           |                                                         |            |           |        |
| standard_text_property | text                        | YES           |                                                         |            |           |        |
