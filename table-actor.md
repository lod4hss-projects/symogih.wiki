
# Table **actor**

| column_name            | data_type                   | is_nullable   | column_default                              | Remarque   | Mapping   | Note   |
|:-----------------------|:----------------------------|:--------------|:--------------------------------------------|:-----------|:----------|:-------|
| concat_actr            | character varying           | YES           |                                             |Identifiant de l'acteur.|           |        |
| certainty_end          | character                   | YES           |                                             |Certitude de l'année de décès.|           |Voir Compléments.|
| standard_text_property | text                        | YES           |                                             |Description standard de l'acteur reprise par trigger de la table actor_text_property.|Ne pas importer.|        |
| creator                | integer                     | YES           |                                             |Identifiant du créateur (table 'admin_users').|           |        |
| count_text_property    | integer                     | YES           | 0                                           |Nombre de descriptions créées pour un acteur à partir de la table actor_text_property.|Ne pas importer.|        |
| modifier               | integer                     | YES           |                                             |Identifiant du dernier modificateur (table 'admin_users').|           |        |
| concat_standard_name   | character varying           | YES           |                                             |Nom concaténé de l'acteur reconstitué par trigger de la table actor_name.|           ||
| certainty_begin        | character                   | YES           |                                             |Certitude de l'année de naissance.|           |Voir Compléments.|
| fk_abob_type_actor     | integer                     | YES           | 104                                         |Type d'acteur.|           |104 correspond à Être humain.|
| concat_names           | text                        | YES           |                                             |Liste des noms concaténés de l'acteur repris par un trigger de la table actor_name.|Ne pas importer.|        |
| end_year               | integer                     | YES           |                                             |Année de décès.|           |        |
| notes                  | text                        | YES           |                                             |Notes complémentaires|           |        |
| creation_time          | timestamp without time zone | YES           |                                             |Date de création de l'acteur.|           |Il serait bien de conserver cette donnée.|
| pk_actor               | integer                     | NO            | nextval('bhp.actor_pk_actor_seq'::regclass) |Clé primaire de la table.|           |        |
| modification_time      | timestamp without time zone | YES           |                                             |Date de dernière modification de la fiche.|           |Il serait bien de conserver cette donnée.|
| notes_begin            | character                   | YES           |                                             |Qualifie l'année de naissance|           |Voir Compléments.|
| begin_year             | integer                     | YES           |                                             |Année de naissance.|           |        |
| gender_iso             | character                   | YES           | 1                                           |Code ISO 5218 du genre.|           |Voir Compléments|
| notes_end              | character                   | YES           |                                             |Qualifie l'année de décès|           |Voir Compléments.|

## Questions
- GM: Quel est le but/sens des colonnes `notes_begin` et `notes_end`? Je trouve dans ces colonnes uniquement les valeurs suivantes: [1, 2, 3, 4, 5, vide].
  - VA : `notes_begin` qualifie l'année de naissance, `notes_end` l'année de décès avec les valeurs suivantes :
    - 1 Jusqu'à (inclus)
    - 2 Exact
    - 3 Autour de
    - 4 À partir de (inclus)
    - 5 n'est pas utilisé
- GM: De même avec la colonne `notes`?
  - VA : C'est un champ de notes complémentaires.
- GM: A quoi correspond la colonne `concat_name`? Je ne vois pas le lien avec la table `actor_name`.
  - VA : Cette colonne est remplie par un trigger qui reprend l'ensemble des noms d'un acteur présents dans la table `actor_name`. Elle ne sert que pour faciliter la recherche et ne devra donc pas être importée.
- GM: A quoi correspondent les colonnes `standard_text_property` et `count_text_property`? J'observe des balises html dans certaines `standard_text_property`.
  - VA : `standard_text_property` est la description standard de l'acteur reprise par trigger de la table `actor_text_property`. Elle ne sert que pour faciliter la recherche et ne devra donc pas être importée.
  - `count_text_property` indique le nombre de descriptions créées pour un acteur à partir de la table `actor_text_property`. Cette colonne ne sera pas importée.
- GM: Pour les *names* et les *text_property*, faisons nous confiance à ce qu'il y a dans la table `actor`, ou est-il préférable de prendre ces informations directement dans les tables `actor_name`, `actor_text_property`?
  - VA : Il est préférable de prendre les informations directement dans les tables correspondantes.
  - GM: Est ce que cela signifie qu'on n'importera pas le champ `actor.notes` au profit de `actor_text_property.text` ?
    - VA : Les deux champs seront importés. `actor.notes` en tant que commentaire, `actor_text_property.text` en tant que définition.

## Compléments
### notes_begin et notes_end
1. Jusqu'à (inclus)
1. Exact
1. Autour de
1. À partir de (inclus)

### certainty_begin et certainty_end
1. certain
1. reconstituée
1. postulée

### fk_abob_type_actor
- 104 : Être humain
- 105 : Animal
- 106 : Personnage symbolique

### gender.iso
- 0 : inconnu
- 1 : masculin
- 2 : féminin