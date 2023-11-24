<base target="_blank">
<a name="addevent" />

## Ajouter un événement d'animation foncière

La saisie et la modification des événements d'animation foncière se base sur un logigramme afin de respecter un ordre logique d'enchaînement.

Pour des raisons de lisibilité, le logigramme a été scindé en deux parties qui sont consultables en pdf:

- [logigramme de la maîtrise par acquisition](logigrammes/logigramme_maitrise_acquisition.pdf)
- [logigramme de la maîtrise hors acquisition](logigrammes/logigramme_maitrise_hors_acquisition.pdf)

</br>

L'ajout d'un événément d'animation foncière est possible en sélectionnant l'**onglet *Animation*** puis en rendant actif le bouton *Ajouter* ou bien lors de l'ajout de parcelles suivies.

Une fois le bouton *Ajouter* actif, il faut cliquer sur la parcelle concernée afin d'afficher les informations liées à l'événément.

### Ajout d'un même événement sur plusieurs parcelles

Il est possible de sélectionner plusieurs parcelles pour leur rajouter le même événénement **seulement si ces parcelles ont le même événement en cours**. Le cas échéant, un message *Action groupée impossible* apparaît.

Certains événéments ont pour effet de créer un lot de parcelles (voir ci-dessous), ces parcelles étant alors indissociables. Le fait de cliquer sur une des parcelles du lot a pour effet de sélectionner automatiquement les autres parcelles de ce lot.

</br>

### Raccourcis dans les événements

Si le logigramme est très utile pour un suivi en temps réel de l'animation foncière, la saisie peut s'avérer chronophage surtout quand on ne connaît pas tout l'historique ou bien qu'il n'est pas nécessaire de le conserver.

Deux fonctionnalités sont disponibles pour faciliter la saisie si besoin :

- **Bouton "Prendre un raccourci" et événéments pivot** 

Ce bouton s'affiche au dessus de la liste déroulante de saisie de l'évenement quand il est possible de restreindre la saisie aux évenements dit "pivot".

Ces événéments, en bleu dans les différents logigrammes, sont les plus significatifs dans chaque catégorie d'animation foncière. 

A l'éctivation du bouton, seuls les évenements pivots qui viennent après l'évenement en cours s'affichent. Il est donc possible de sauter des étapes d'animation foncière pour ne gartder que certains évenements importants.

Le bouton "Prendre un raccourci" n'est logiquement pas disponible dans les cas suivants : 

- lors de la saisie du premier évenement sur une parcelle
- si l'événement en cours est l'évenement jocker (voir ci-après)
- si aucun événément pivot n'est disponible à la suite de l'événement en cours
- si le seul événement disponible à la suite de l'événement en cours est un événément pivot
- si un événément en cours nécessite de saisir un évenement non pivot à sa suite (par exemple pour notifier après un abandon d'animation foncière la reprise de celle-ci) 

</br>

*Exemple de saisie classique d'un événément à partir de l'événément "3 - Notification d'intérêt" (les évenements disponibles sont les évenements enfants directements liés) :*
![Ajout](images/ajout_event_normal.png)

</br>

*Exemple de saisie en mode raccourci d'un événément à partir de l'événément "3 - Notification d'intérêt" (les évenements disponibles sont tous les événements pivot qui viennent après) :*
![Ajout](images/ajout_event_raccourci.png)
</br>

- **Evénement jocker**

L'événément *Historique inconnu* (id 62) est disponible en tant que premier événément. Une fois sélectionné, il permet de pouvoir renseigner n'importe quel autre événément du logigramme lors de l'ajout d'un nouvel événement.

</br>

### Notion de lot

Certains événements ont la caractéristique de créer un lot. Il s'agit d'un groupe de parcelles liées entre elles par un document et partageant des informations communes ne pouvant pas être individualisées (par exemple pour un acte d'acquisition, le prix d'achat est global pour l'ensemble des parcelles).

</br>

### Champs disponibles à la saisie

Les champs disponibles à la saisie pour un événement sont les suivants :


- **Evenement** (liste déroulante)

Les événéments à disposition sont conditionnés à l'événément en cours sur la/les parcelle(s). Cela permet de suivre une logique d'enchaînement de l'animation foncière conformément au logigramme des événements.

- **Date de l'événement** (calendrier)

Date à laquelle l'évenement a eu lieu. On ne peut pas indiquer une date inférieure à la date de l'événément en cours.

- **Commentaires** (texte)

Commentaires éventuels sur l'événement.

Si l'événément sélectionné est lié à un lot, il est possible de renseigner des champs supplementaires en cliquant sur le bouton Infos supp. qui apparaît en haut du formaulaire.

Ces champs supplémentaires sont les suivants :




<a name="updateevent" />

## Modifier un événement d'animation foncière

La modification d'un événément permet de modifier l'événément en cours. Cette modification est là aussi liée au logigramme d'animation foncière et se basera ainsi sur l'avant dernier événément renseigné sur la parcelle.

La modification d'un événément d'animation foncière est possible en sélectionnant l'onglet *Animation* puis en rendant actif le bouton *Modifier*.

La modification n'est pas possible sur des parcelles liées par un lot.