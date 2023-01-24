
# Table **ownership_history**

| column_name          | data_type                   | is_nullable   | column_default                                                      | Remarque   | Mapping   | Note   |
|:---------------------|:----------------------------|:--------------|:--------------------------------------------------------------------|:-----------|:----------|:-------|
| modification_date    | date                        | NO            | now()                                                               |            |           |        |
| notes                | text                        | YES           |                                                                     |            |           |        |
| fk_object            | character varying           | YES           |                                                                     |            |           |        |
| modifier             | integer                     | YES           |                                                                     |            |           |        |
| modification_time    | timestamp without time zone | NO            | now()                                                               |            |           |        |
| pk_ownership_history | integer                     | NO            | nextval('bhp.ownership_history_pk_ownership_history_seq'::regclass) |            |           |        |
| creator              | integer                     | YES           |                                                                     |            |           |        |
| creation_time        | timestamp without time zone | NO            | now()                                                               |            |           |        |
| fk_previous_owner    | integer                     | YES           |                                                                     |            |           |        |
| fk_current_owner     | integer                     | NO            |                                                                     |            |           |        |
