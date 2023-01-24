
# Table **association_imco**

| column_name                 | data_type                   | is_nullable   | column_default                                                    | Remarque   | Mapping   | Note   |
|:----------------------------|:----------------------------|:--------------|:------------------------------------------------------------------|:-----------|:----------|:-------|
| comment_end_year            | character varying           | YES           |                                                                   |            |           |        |
| end_year                    | integer                     | YES           |                                                                   |            |           |        |
| creator                     | integer                     | YES           |                                                                   |            |           |        |
| modifier                    | integer                     | YES           |                                                                   |            |           |        |
| fk_immovable_construction_2 | integer                     | YES           |                                                                   |            |           |        |
| comment_begin_year          | character varying           | YES           |                                                                   |            |           |        |
| pk_association_imco         | integer                     | NO            | nextval('bhp.association_imco_pk_association_imco_seq'::regclass) |            |           |        |
| begin_year                  | integer                     | YES           |                                                                   |            |           |        |
| modification_time           | timestamp without time zone | YES           |                                                                   |            |           |        |
| notes                       | text                        | YES           |                                                                   |            |           |        |
| fk_abob_type_associate_imco | integer                     | YES           |                                                                   |            |           |        |
| creation_time               | timestamp without time zone | YES           |                                                                   |            |           |        |
| fk_immovable_construction_1 | integer                     | YES           |                                                                   |            |           |        |
| association_reason          | text                        | YES           |                                                                   |            |           |        |
