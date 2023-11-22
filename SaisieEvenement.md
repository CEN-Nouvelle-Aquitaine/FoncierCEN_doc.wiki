<a name="addevent" />

## Ajouter un événement d'animation foncière

La saisie et la modification des événements d'animation foncière se base sur un logigramme afin de respecter un ordre logique d'enchaînement.

Pour des raisons de lisibilité, le logigramme a été scindé en deux parties qui sont consultables en pdf:

- [logigramme de la maîtrise par acquisition](logigrammes/logigramme_maitrise_acquisition.pdf){:target="_blank"}
- [logigramme de la maîtrise hors acquisition](logigrammes/logigramme_maitrise_hors_acquisition.pdf){:target="_blank"}

</br>

L'ajout d'un événément d'animation foncière est possible en sélectionnant l'onglet *Animation* puis en rendant actif le bouton *Ajouter* ou bien lors de l'ajout de parcelles suivies.

Une fois le bouton *Ajouter* actif, il faut cliquer sur la parcelle concernée afin d'afficher les informations liées à l'événément.

### Ajout d'un même événement sur plusieurs parcelles

Il est possible de sélectionner plusieurs parcelles pour leur rajouter le même événénement **seulement si ces parcelles ont le même événement en cours**. Le cas échéant, un message *Action groupée impossible* apparaît.

Certains événéments ont pour effet de créer un lot de parcelles (voir ci-dessous), ces parcelles étant alors indissociables. Le fait de cliquer sur une des parcelles du lot a pour effet de sélectionner automatiquement les autres parcelles de ce lot.

### Saisie des informations liées à l'événement d'animation foncière

Les champs disponibles à la saisie pour un événement sont les suivants :


- **Evenement** (liste déroulante)

Les événéments à disposition sont conditionnés à l'événément en cours sur la/les parcelle(s). Cela permet de suivre une logique d'enchaînement de l'animation foncière conformément au logigramme des événements.

- **Date de l'événement** (calendrier)

Date à laquelle l'événement a eu lieu. On ne peut pas indiquer une date inférieure à la date de l'événément en cours.

- **Commentaires** (texte)

Commentaires éventuels sur l'événément.

### Notion de lot

Certains événements ont la caractéristique de créer un lot. Il s'agit d'un groupe de parcelles liées entre elles par un document et partageant des informations communes ne pouvant pas être individualisées (par exemple pour un acte d'acquisition, le prix d'achat est global pour l'ensemble des parcelles).

Les champs disponibles à la saisie pour un lot (selon l'événement) sont les suivants  :



### Evénement "jocker"

Si le logigramme est très utile pour un suivi en temps réel de l'animation foncière, l'intégration de parcelles anciennes peut s'avérer laborieux surtout quand on ne connaît pas tout l'historique ou bien qu'il n'est pas nécessaire de le conserver.

Afin d'accélérer la saisie, l'événément *Historique inconnu* (id 62) est disponible en tant que premier événément. Une fois sélectionné, il permet de pouvoir renseigner n'importe quel autre événémént du logigramme.



<a name="updateevent" />

## Modifier un événement d'animation foncière

La modification d'un événément permet de modifier l'événément en cours. Cette modification est là aussi liée au logigramme d'animation foncière et se basera ainsi sur l'avant dernier événément renseigné sur la parcelle.

La modification d'un événément d'animation foncière est possible en sélectionnant l'onglet *Animation* puis en rendant actif le bouton *Modifier*.

La modification n'est pas possible sur des parcelles liées par un lot.

*Exemple de modification de l'événement sur une parcelle suivie:*
![Ajout](images/modification_event.png)