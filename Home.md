![foncierCEN](images/foncierCEN.png)


Bienvenue sur le wiki du projet FoncierCEN!


1. <a href="#what">Qu'est ce que FoncierCEN?</a>
1. <a href="#ethique">Ethique du projet</a>
1. <a href="#concept">Concepts clés</a>

<a name="what" />

## Qu'est ce que FoncierCEN?

FoncierCEN est une application web qui permet de consigner toutes les informations liées à l'animation foncière réalisée par les techniciens du réseau des Conservatoire d'espaces naturels (CEN) sur l'ensemble des parcelles cadastrales d'intérêt écologique identifiées à l'échelle d'un territoire.

Ces informations brutes sont ainsi mobilisables dynamiquement pour construire et partager des données métier de qualité ainsi que des indicateurs fiables.

#### Technologie employée

- Back : Laravel
- Front : Vue.js
- Database : PostgreSQL/PostGIS
- Authentifiaction avec Keycloak
- Déploiement via Docker

La mise à jour des référentiels ainsi que les intégrations en masse sont réalisées avec l'ETL FME Form et sa version serveur FME Flow.

#### Génèse et historique du projet

Dès le début de l'année 2019, une réflexion est menée au sein du CEN Aquitaine sur la nécéssité d'harmoniser la gestion des informations foncières, un des coeur de métier phare des CEN avec le volet connaissance.

Avec la fusion des CEN Limousin, Aquitaine, et Poitou-Charentes effective au 1er janvier 2020, la Région Nouvelle-Aquitaine prévoit via son programme NéoTerra de subventionner le tout nouveau CEN Nouvelle-Aquitaine pour lancer une grande campagne de sécurisation de milieux naturels par acquisition foncière.

Il faut donc développer sans délai une application qui pourra rendre compte en temps réel de l'avancée des acquisitions tout en prévoyant une intégration de l'existant à l'échelle de la Nouvelle-Aquitaine.

Après une rapide analyse des besoins, le développement en interne de l'application est assuré par Rémy LEBRUN (code) et Thomas GACHET (base de données), le recettage étant assuré en continu par l'Antenne Dordogne du CEN.

En quelques mois, une première version est déployée, testée et mise en production en octobre 2019.

<a name="ethique" />

## Ethique du projet

L'application est développée sous licence libre par le service DSI du Consevatoire d'espaces naturels de Nouvelle-Aquitaine.

Le code source de l'application est donc accessible à tous (Open Source) et peut donc être librement déployée et utilisée par d'autres structures sous les conditions de la licence AGPL v3.

Les contributions au développement sont les bienvenues!

<a name="concept" />

## Concepts clés

FoncierCEN s'articule autour des concepts suivants :

- #### Parcelle cadastrale

Toutes les informations sont saisies par les utilisateurs **à la parcelle cadastrale**, entité la plus précise. Le référentiel utilisé est celui mis à disposition par [Etalab](https://cadastre.data.gouv.fr/datasets/cadastre-etalab).

- #### Événements d'animation foncière

L'animation foncière se base sur un **logigramme d’événements** permettant de consigner de manière logique (notion d'événements parent/enfant) l'enchaînement des actions réalisées sur une **parcelle suivie**, de la simple prise de contact avec un propriétaire jusqu'à l'acquisition.

- #### Catégorie d'animation foncière

De manière automatique, une parcelle est ainsi classée dans une catégorie d'animation foncière selon le dernier événement associé. On peut ainsi connaître en temps réel les parcelles en **maîtrise foncière ou d'usage** par le CEN (MFU)

- #### Aire prioritaire d'intervention foncière

Les parcelles peuvent être regroupées entre elles au sein d'une aire prioritaire d'intervention foncière. Cela permet de définir des territoires cohérents dans lesquels les parcelles sont suivies en animation foncière.

- #### Site géré

Au sein d'une aire prioritaire d'intervention foncière, les parcelles maîtrisées (en MFU) peuvent être regroupées entre elles au sein d'un ou plusieurs sites gérés. Cette entité de référence est la base du travail du CEN pour mener ses actions de gestion et de restauration des milieux naturels ainsi que la mise en place de suivi écologiques.

