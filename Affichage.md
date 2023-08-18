
<a name="interface" />

## Interface générale


L'application se veut sobre et efficace et centrée sur l'**expérience cartographique**.

Une fois connecté, le menu ***Gérer les parcelles*** nous amène au cœur de l'application.

La tiers gauche de la fenêtre est réservé à l'affichage des informations tandis que les deux-tiers droits sont réservés aux données cartographiques.

<br>

*Aperçu de l'interface générale :*
![Interface](images/interface_generale.png)


4 onglets sont disponibles dans le tiers-gauche :

- *Recherche* : pour afficher le module de recherche (voir la section [*Rechercher une entité*](Recherche))
- *Affichage* : pour paramétrer l'affichage (voir la section [*Gestion de l'affichage*](Affichage#gestion))
- *Parcelles* : activé par défaut pour effectuer des actions sur les parcelles (ajouter des parcelles non suivies ou bien consulter les informations de parcelles existantes)
- *Animation* : pour ajouter/modifier ou consulter des événements d'animation foncière sur des parcelles suivies


</br>

<a name="admin" />

## Affichage du référentiel administratif

Les entités administratives s'affichent sur la carte au fur et à mesure du zoom effectué.

1. Région
2. Département
3. Commune
4. Section cadastrale
6. Parcelles

<br>

*Exemple d'affichage des sections cadastrales et des parcelles:*
![affichage_entites](images/affichage_entites.png)



<a name="saisie" />

## Affichage des informations saisies

A un certain niveau de zoom, les informations renseignées dans FoncierCEN apparaissent en plus des entités administratives de manière intéractive :

1. Les **Aires prioritaires d'intervention foncière** apparaîssent au niveau de zoom communal 
2. Les **parcelles suivies** apparaîssent au niveau de zoom parcellaire


### Aires foncières

*Exemple d'affichage d'une aire foncière et ses renseignements basiques sous forme de pop-up :*
![Aire](images/affichage_aires.png)


### Parcelles suivies

Les parcelles suivies en animation foncière s'affichent sur la carte selon deux styles (voir la section [*Gestion de l'affichage*](Affichage#gestion) pour basculer entre les deux) :

* la catégorie d'animation foncière en cours (selon le dernier événément en cours sur la parcelle)
* la priorité (selon la priorité d'intervention spécifiée sur la parcelle)

<br>

*Exemple d'affichage des parcelles suivies selon leur catégorie d'animation foncière et légende associée :*
![af_categorie](images/affichage_categories.png)

<br>

![legende_af](images/legende_af.png)

<br>

*Exemple d'affichage des parcelles suivies selon leur priorité d'intervention et légende associée :*
![af_interet](images/affichage_interet.png)

<br>

![legende_interet](images/legende_interet.png)

<br>
<a name="gestion" />

## Gestion de l'affichage

Une personnalisation de l'affichage est disponible via l'onglet *Affichage*, qui a pour effet de faire apparaître un volet sur la gauche sans incidence sur une éventuelle saisie ou recherche en cours.

Toutes les préférences listées ci-dessous sont enregistrables via le bouton *Enregistrer mes préférences* (enregistrement du contexte en cours) afin de retrouver ses réglages lors de la connexion suivante.

Le bouton *Recharger les préférence* est prévu pour revenir aux préférences enregistrées.

### Modifier le style des parcelles suivies

Via l'onglet *Analyse thématique*, on peut peut choisir le style d'affichage des parcelles suivies (voir ci-dessus)

### Ajouter des ressources sur la carte

Le deuxième onglet *Ressources* permet d'afficher sur la carte des informations supplémentaires comme par exemple des périmètres d'intérêt écologique.

Une gestion de l'affichage est disponible par couche.

### Pop-up des informations sur les parcelles suivies

Le troisième onglet *Options* permet d'activer ou non l'affichage au survol d'un résumé des informations sous forme de pop-up pour les parcelles suivies.

<br>

*Affichage du résumé des informations liées au survol de la parcelle suivie:*
![popup_parcelle](images/popup_parcelle.png)

<br>
<a name="consult_af" />

## Afficher l'historique de l'animation foncière sur une parcelle

