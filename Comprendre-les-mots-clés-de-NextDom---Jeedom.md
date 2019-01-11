NextDom et Jeedom contiennent un grand nombre de mots clés peu accessible à un non initié. Ce document est là pour essayer de les expliquer.

# EqLogic

EqLogic représente la plupart du temps un équipement. Par exemple, un capteur de présence sera un équipement.

Les classes __\NextDom\Model\Entity\EqLogic__ pour NextDom ou __eqLogic__ pour Jeedom sont les classes parentes.
Les plugins héritent cette classe dans une classe (souvent l'identifiant du plugin) pour créer ses équipements.

_Exemple :_
Le plugin __blea__ possède un fichier __blea.class.php__ se trouvant dans le répertoire __core/class/__.
Dans se fichier, la classe __blea__ est déclarée et hérite de la classe eqLogic.
```
class blea extends eqLogic {
```

## object_id

Identifiant de l'objet auquel l'équipement est lié. Par exemple la lampe du salon (eqLogic) est lié à l'objet salon (object).
Il est ainsi possible d'obtenir tous les équipements liés à un objet avec la méthode __byObjectId__

## logicalId

Identifiant spécifique au plugin. Il permet de retrouver un équipement par un identifiant plus proche de la logique du plugin.
Pour un équipement réseau, ce pourra être une IP ou une adresse MAC. Ce peut être également le numéro de série de l'équipement.

_Exemple :_
Pour obtenir un équipement par se biais, il faut connaitre le plugin qui l'a créé : 
NextDom : 
```
EqLogicManager::byLogicalId('12:34:56:78:90:AB', 'blea');
```

Jeedom : 
```
eqLogic::byLogicalId('12:34:56:78:90:AB', 'blea');
```

## eqType_name

Indique à quel plugin est lié l'équipement (Nom de la classe des équipements du plugin). 
Lorsqu'un eqLogic est chargé, il est neutre (classe eqLogic), pour rétablir l'ensemble de ses fonctionnalités (héritage), c'est ce champ qui est utilisé.

_Exemple avec un équipement du plugin __openzwave__ :_ 
# Chargement depuis la base de données de l'équipement eqLogic dont l'identifiant est 10
# Une entité de type __eqLogic__ est retourné
# Il est transformé en entité de type __openzwave__ par la méthode __EqLogicManager::cast__ pour NextDom, __eqLogic::cast__ pour Jeedom.
# Une entité de type __openzwave__ est obtenu avec ses fonctionnalités propres

## eqReal_id

```
Aucune utilisation trouvée dans les plugins les plus courants.
```

## generic_type

```
Aucune utilisation trouvée dans les plugins les plus courants.
```

# Cmd

Les commandes sont liées aux équipements (EqLogic). Elles représentes des actions (allumer, éteindre, etc.) ou des informations (températures, état, etc.).
Les classes __\NextDom\Model\Entity\Cmd__ pour NextDom ou __cmd__ pour Jeedom sont les classes parentes.
Les plugins héritent cette classe dans une classe (souvent l'identifiant du plugin + Cmd) pour créer ses commandes.

_Exemple :_
Le plugin __blea__ possède un fichier __blea.class.php__ se trouvant dans le répertoire __core/class/__.
Dans se fichier, la classe __bleaCmd__ est déclarée et hérite de la classe cmd.
```
class bleaCmd extends cmd {
```

## eqLogic_id

Identifiant de l'équipement auquel la commande est liée.

## eqType

Identifiant du plugin auquel l'équipement lié appartient.

## logicalId

Identifiant de la commande dont les règles sont définies par le plugin.

## type

Type de commande : Info ou Action

## subType

Sous-type dépendant du type d'action.
* Info
** binary
** numeric
** string
** other
* Action
** color
** message
** slider
** other

## generic_type

Permet d'attribuer à la commande certaines informations par défaut comme l'affichage dans les widgets.

# EqReal

```
Aucune utilisation trouvée.
```

# Object

Objets permettant de lier les équipements. Ils représentent le plus souvent les pièces selon le découpage désiré par l'utilisateur.
C'est l'objet par défaut qui est affiché sur le dashboard (souvent l'objet parent à tous les autres).