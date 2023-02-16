
# Table **actor**

| column_name            | data_type                   | is_nullable   | column_default                              | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:--------------------------------------------|:-----------|:----------|:-------|
| concat_actr            | character varying           | YES           |                                             |            |           |        |
| certainty_end          | character                   | YES           |                                             |            |           |        |
| standard_text_property | text                        | YES           |                                             |            |           |        |
| creator                | integer                     | YES           |                                             |            |           |        |
| count_text_property    | integer                     | YES           | 0                                           |            |           |        |
| modifier               | integer                     | YES           |                                             |            |           |        |
| concat_standard_name   | character varying           | YES           |                                             |            |           |        |
| certainty_begin        | character                   | YES           |                                             |            |           |        |
| fk_abob_type_actor     | integer                     | YES           | 104                                         |            |           |        |
| concat_names           | text                        | YES           |                                             |            |           |        |
| end_year               | integer                     | YES           |                                             |            |           |        |
| notes                  | text                        | YES           |                                             |            |           |        |
| creation_time          | timestamp without time zone | YES           |                                             |            |           |        |
| pk_actor               | integer                     | NO            | nextval('bhp.actor_pk_actor_seq'::regclass) |            |           |        |
| modification_time      | timestamp without time zone | YES           |                                             |            |           |        |
| notes_begin            | character                   | YES           |                                             |            |           |        |
| begin_year             | integer                     | YES           |                                             |            |           |        |
| gender_iso             | character                   | YES           | 1                                           |            |           |        |
| notes_end              | character                   | YES           |                                             |            |           |        |

Questions:
- Quel est le but/sens des colonnes `notes_begin` et `notes_end`? Je trouve dans ces colonnes uniquement les valeurs suivantes: [1, 2, 3, 4, 5, vide].
- De même avec la colonne `notes`?
- A quoi correspond la colonne `concat_name`? Je ne vois pas le lien avec la table `actor_name`.
- A quoi correspond les colonnes `standard_text_property` et `count_text_property`? J'observe des balises html dans certaines `standard_text_property`.
- Pour les *names* et les *text_property*, faisons nous confiance à ce qu'il y a dans la table `actor`, ou est-il préférable de prendre ces informations directement dans les tables `actor_name`, `actor_text_property`?