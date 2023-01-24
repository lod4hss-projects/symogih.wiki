
# Table **actor_name**

| column_name        | data_type                   | is_nullable   | column_default                                        | Remarque   | Mapping   | Note   |
|:-------------------|:----------------------------|:--------------|:------------------------------------------------------|:-----------|:----------|:-------|
| modification_time  | timestamp without time zone | YES           |                                                       |            |           |        |
| comment_begin_year | character varying           | YES           |                                                       |            |           |        |
| lang_iso           | character                   | YES           |                                                       |            |           |        |
| comment_end_year   | character varying           | YES           |                                                       |            |           |        |
| apposition         | character varying           | YES           |                                                       |            |           |        |
| begin_day          | integer                     | YES           |                                                       |            |           |        |
| name_type          | character varying           | YES           |                                                       |            |           |        |
| first_name         | character varying           | YES           |                                                       |            |           |        |
| name               | character varying           | YES           |                                                       |            |           |        |
| creation_time      | timestamp without time zone | YES           |                                                       |            |           |        |
| concat_acna        | character varying           | YES           |                                                       |            |           |        |
| name_number        | integer                     | YES           |                                                       |            |           |        |
| ordinal_text       | character varying           | YES           |                                                       |            |           |        |
| end_year           | integer                     | YES           |                                                       |            |           |        |
| particle           | character varying           | YES           |                                                       |            |           |        |
| begin_year         | integer                     | YES           |                                                       |            |           |        |
| pk_actor_name      | integer                     | NO            | nextval('bhp.actor_name_pk_actor_name_seq'::regclass) |            |           |        |
| fk_abob_name_type  | integer                     | YES           |                                                       |            |           |        |
| creator            | integer                     | YES           |                                                       |            |           |        |
| ordinal_num        | integer                     | YES           |                                                       |            |           |        |
| preposition        | character varying           | YES           |                                                       |            |           |        |
| end_day            | integer                     | YES           |                                                       |            |           |        |
| end_month          | integer                     | YES           |                                                       |            |           |        |
| concat_name        | character varying           | YES           |                                                       |            |           |        |
| notes              | text                        | YES           |                                                       |            |           |        |
| fk_actor           | integer                     | NO            |                                                       |            |           |        |
| modifier           | integer                     | YES           |                                                       |            |           |        |
| title              | character varying           | YES           |                                                       |            |           |        |
| is_standard_name   | boolean                     | YES           |                                                       |            |           |        |
| begin_month        | integer                     | YES           |                                                       |            |           |        |
