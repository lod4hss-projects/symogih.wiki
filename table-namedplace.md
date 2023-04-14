
# Table **named_place**

| column_name            | data_type                   | is_nullable   | column_default                                          | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:--------------------------------------------------------|:-----------|:----------|:-------|
| notes_end              | character                   | YES           |                                                         | Qualifie le début d'existence du lieu           |           |  Voir Compléments.      |
| fk_abob_type_napl      | integer                     | YES           |                                                         |  Type de lieu. Probablement à considérer comme des classes différentes.         |           |Voir Compléments.        |
| certainty_begin        | character                   | YES           |                                                         | Certitude de l'année de début d'existence du lieu.|           |Voir Compléments.|
| concat_classes         | text                        | YES           |                                                         | Liste des classes (classement) concaténées du lieu repris par un trigger de la table classify_napl.           |Ne pas importer.||
| concat_standard_name   | character varying           | YES           |                                                         | Nom concaténé standard du lieu reconstitué par trigger de la table named_place_name.           ||        |
| concat_napl            | character varying           | YES           |                                                         |  Identifiant du lieu.          |           |        |
| modifier               | integer                     | YES           |                                                         |Identifiant du dernier modificateur (table 'admin_users').            |           |        |
| comment_begin_year     | character varying           | YES           |                                                         |N’apparaît pas dans la BHP, probablement obsolète.            |           |        |
| pk_named_place         | integer                     | NO            | nextval('bhp.named_place_pk_named_place_seq'::regclass) |Clé primaire de la table.            |           |        |
| begin_year             | integer                     | YES           |                                                         | Date de début d'existence du lieu.           |           |        |
| notes                  | text                        | YES           |                                                         |Notes complémentaires.            |           |        |
| concat_names           | text                        | YES           |                                                         |Liste des noms concaténés du lieu repris par un trigger de la table named_place_name.            |Ne pas importer.|        |
| standard_latitude      | numeric                     | YES           |                                                         |Latitude standard du lieu repris de la table spatial_location.            |           |        |
| creator                | integer                     | YES           |                                                         | Identifiant du créateur (table 'admin_users').           |           |        |
| comment_end_year       | character varying           | YES           |                                                         |N’apparaît pas dans la BHP, probablement obsolète.            |           |        |
| count_text_property    | integer                     | YES           | 0                                                       |Nombre de descriptions créées pour un acteur à partir de la table actor_text_property.            | Ne pas importer. |        |
| certainty_end          | character                   | YES           |                                                         |Certitude de l'année de décès.            |           |Voir Compléments.|
| creation_time          | timestamp without time zone | YES           |                                                         |Date de création du lieu.            |           |        |
| end_year               | integer                     | YES           |                                                         |Date de fin d'existence du lieu.            |           |        |
| standard_longitude     | numeric                     | YES           |                                                         | Longitude standard du lieu repris de la table spatial_location.           |           |        |
| modification_time      | timestamp without time zone | YES           |                                                         |Date de dernière modification.            |           |        |
| notes_begin            | character                   | YES           |                                                         |Qualifie la date de début.            |           |Voir Compléments.|
| historical_period      | character varying           | YES           |                                                         |N’apparaît pas dans la BHP, probablement obsolète.            |           |        |
| standard_text_property | text                        | YES           |                                                         |Description standard du lieu reprise par trigger de la table actor_text_property.        | Ne pas importer.|        |

## Compléments particuliers

### fk_abob_type_napl

Voir ce ticket : https://github.com/Semantic-Data-for-Humanities/Alignement_symogih.org/issues/30

| Type | Id AbOb | Nombre d'instances de NaPl |
| ----- | ------------ | -------------------------------------- |
| Lieu habité |	156	| 49644 |
| Région géographique |	245	| 84 |
| Adresse |	695	| 30587 |
| Élément géographique naturel |	696	| 576 |
| Territoire |	697	| 46371 |
| Surface d'infrastructure |	698	| 202 |


GM:
En regardant l'analyse exploratoire, on se rend compte qu'il y a que 4% des places qui ont une certainty (begin et end) non nulle (égale à 1). La donnée est donc majoritairement absente (~96% de null) de la base de donnée. Y a t'il un intérêt de tout de même la garder?