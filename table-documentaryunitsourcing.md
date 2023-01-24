
# Table **documentary_unit_sourcing**

| column_name                    | data_type                   | is_nullable   | column_default                                                                      | Remarque   | Mapping   | Note   |
|:-------------------------------|:----------------------------|:--------------|:------------------------------------------------------------------------------------|:-----------|:----------|:-------|
| exact_reference_sourcing_notes | text                        | YES           |                                                                                     |            |           |        |
| pk_documentary_unit_sourcing   | integer                     | NO            | nextval('bhp.documentary_unit_sourcing_pk_documentary_unit_sourcing_seq'::regclass) |            |           |        |
| fk_documentary_unit            | integer                     | YES           |                                                                                     |            |           |        |
| sourcing_order                 | integer                     | YES           |                                                                                     |            |           |        |
| creation_time                  | timestamp without time zone | YES           |                                                                                     |            |           |        |
| modifier                       | integer                     | YES           |                                                                                     |            |           |        |
| fk_sourcing_entity             | character varying           | YES           |                                                                                     |            |           |        |
| exact_reference_sourcing       | text                        | YES           |                                                                                     |            |           |        |
| modification_time              | timestamp without time zone | YES           |                                                                                     |            |           |        |
| creator                        | integer                     | YES           |                                                                                     |            |           |        |
