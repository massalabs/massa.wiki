User stories générales:
En tant que MassaOwner, je peux que les opérations de la blockchaine ne soit pas centraliée afin de garantir son indépendance.

## Personna:

User
Possède ou veux posséder des massas
Identifié par une ou plusieurs adresses.

NodeOwner
Personne qui fait fonctionner un noeud

## User stories fonctionnelles

1) En tant que User je veux avoir des tokens initiaux afin de participer au plus tôt au projet.
2) En tant que User, je peux déplacer des massas d'une de mes adresses vers une autre adresse afin de faire du commerce ou de la spéculation, organiser mes portefeuilles.
4) En tant que User, je veux que ma balance soit stable si je ne fais pas de transaction afin de garder mes avoirs.
5) En tant que User, je veux que mes avoir reste disponible tant que la blockchaine existe afin de garder mes avoirs.
6) En tant que NodeOwner, je veux que les transactions valides soient exécutée, afin de garantir le bon fonctionnement de la blockchaine et que je récupère mes gains.
7) En tant que NodeOwner, je veux détecter les transactions invalides quand je crée un block afin de préserver mes investissements.
8) En tant que User, je veux que ma transaction si elle n'a pas été exécutée au bout d'un certain temps soit annulée afin que je puisse en crée une autre qui aura plus de chance d'être executée (fee plus important par exemple.)
9) En tant que NodeOwner, je veux que la blockchain soit résistante aux attaques afin de garantir mes investissemenents (définir les attaques possibles liées aux transactions).
10) En tant que NodeOwner je veux faire le moins de calculs possible afin que ça me coute le moins possible en electricité et matériel. 


## Détails

1 => Le ledger démarre avec un état initial non vide. Il contient les MassaOwner initiaux. Intégrée dans un configuration initale. Les autres nodes charge le ledger à partir d'un node boostrap. Envoie du ledger des derniers block finaux les plus anciens en stock.
2 et 3) => Les MassaOwner doivent pouvoir créer des transactions: comment?
2 => les balances en massa seront écrites dans un ledger afin de les garder dans  le temps.
5 => Les transactions créées doivent être executée ou rejetée si elle sont invalides. Comment exécuter une transaction de manière distribuée.
4 => Un massaowner ne peux pas dépenser une adresse qu'il ne possède pas. Comment crée une transaction et garantir que celui qui dépense possède bien les massa qu'il dépense.
7 => les transactions doivent avoir une durée de vie limité: ajout d'un slot max de validité.
9 et 10 => les transactions qui débute trop dans l'avenir sont rejetées.


## Data
Configuration initiale: Contient l'état initiale du ledger au démarrage de la blockchain. A détailler. Chargé quand on crée un block génésis.
Ledger: journal qui enregistre les montants en massa des MassaOwner appelé balance. Permet de garantir la validité des transactions.
La blockchaine possède un ledger distribué sur la chaine car chaque block doit pouvoir le consulter quand il veut. User 5) et 6)
Le taille du ledger ne rentre pas dans la RAM.

UserAddress: Address unique qui identifie un User dans les transactions le Hash de la clé public.
L'adresse identifie sans ambiguité le thread auquel elle appartient

Node block creator: Node qui crée des nouveaux block. Chaque nouveau block identifié le NodeOwner pour crédit ses fee.

Block final: Block qui ne peut pu être changé.

Les données d'un block qui a été traité sont fixes dans le temps. Il est possible de définir un résumée des actions du block sur le ledger.


Transaction:
Données qui décrivent l'échange de massa entre 3 UserAddress :emetteur, destinataire, node block creator owner
Avec comme valeur le montant et le fee.
Signée pour garantir son unicité
Le thread de la transaction défini par son émétteur.
période de fin validitée: identifie la période de fin de validité de la transaction.
Les transactions sont identifiées de manière unique par le hash de leur signature.
Periode de début de validité: Une transaction commence à sa période de validité en en paramètre N
    - pub key de l'envoyeur
    - adresse de reception
    - slot de validité
    - montant
    - frais de transaction librement décidé
    - signature de l'émetteur

Transaction valide: une transaction hors bloc est valide quand:
 * son contenu est valide: structure, signature, ...
 * elle débite un compte avec assez de massa
 * elle n'a pas déjà été appliquée
 * ses périodes de validitée sont correctes (début / fin)

## Process
### Gestion du ledger:

#### Ajout d'une adresse dans le ledger:
 * dès qu'une adresse est crédité d'argent, elle est ajoutée au le ledger.
 * dès que la balance d'une adresse est égale à zéro elle est supprimé du ledger.

#### Ecriture dans le ledger:
Comme les blocks sont supprimés au bout d'un moment, le ledger ne peut pas être recalculé.
Une version est donc gardé compatible avec les block présents.
* Nécessité de conserver l'état complet du ledger thread N en sortie du bloc final le plus récent de active_blocks dans le thread N
* La balance de n'importe quelle adresse en entrée ou sortie d'un bloc postérieur peut ensuite être effectuée en parcourant le graphe et appliquant les modifs des blocs sur la balance de l'adresse que l'on regarde

Mettre à jour en complet le ledger quand un block vient de passer final:
 * le ledger complet de l'ancien block final le + récent passe au nouveau block final le + récent
 * applique les transactions du nouveau bloc final le + récent au ledger complet de son thread.
 * on garde le Delta du ledger de tous les blocs finaux

#### Etat initial du ledger
Etat initial défini par les blocks génésis et les adresse initiales: Dans le fichier de configuration il y a les ledger des block genesis pour tous les threads. Les Deltadu ledger sont vide car pas de transaction dans les blocks génériques.

Au bootstrap, le ledger est envoyé avec le reste de l'état de consensus.

#### Calcul sur le / les ledgers
Calcul du ledger en entrée d'un bloc B du thread N:
 * on récupère le ledger du thread N en sortie du parent de B dans le thread N.
 * on y ajoute les crédits des autres parents (Delta du ledger) qui ont pour destinataire des adresses du thread N.

Calcul du ledger en sortie d'un bloc B du thread N:
 * Prend le ledger thread N en entrée
 * si le bloc est dans le thread du créateur de bloc, ajouter config.block_reward à la balance du créateur de bloc dans le ledger thread N, sinon l'ajouter à la liste des crédits du Delta du ledger vers le thread de createur de bloc
 * pour chacune des transactions dans l'ordre où elles apparaissent dans le bloc:
  * vérification de la validité (voir vérification de la validité d'une transaction au sein d'un bloc)
 * Si tx est valide, elle est appliquée:
  * soustraction des dépenses au ledger du thread N
  * ajout au ledger thread N des crédits vers des adresses du thread N
  * ajout des crédits vers des adresses d'autres threads à la liste des crédits de sortie

 Note: Une transaction est déjà appliquée quand:
  * elle a déjà été appliquée au même block
  * elle a été appliqué à un block ancètre du même thread (On regarde en arrière jusqu'à Tx moins la période de validité de la transaction, inutile de regarder plus en arrière)
 
#### vérification de la validité d'une transaction au sein d'un bloc
La transaction tx est INVALIDE si l'un de cas cas est vérifié:
   * sa structure ou signature est invalide
   * le thread de l'émetteur n'est pas le meme que celui du bloc B
   * la période du bloc est en dehors de `[tx.fin_validité - config.tx_validity_periods + 1, tx.fin_validité]`
   * la tx dépense plus de coins que ce dont dispose l'adresse émettrice
   * la tx a déjà été appliquée dans le bloc ou dans les ancêtres du bloc dans le meme thread

=> contrainte sur combien de blocks finaux on doit garder dans active_blocks.

### Gestion des transcations

#### Creation d'une transaction:
 Chaque User à un client dans lequel il a enregistré sa clé privée.
 le client crée une transaction et l'envoie à l'Api pour être traitée.
 Le node recevant la transaction la traite comme si elle l'avait reçu de l'extérieur (voir Réception d'une transaction par un node).

### Réception d'une transaction par un node:
Quand une transaction est créée, elle est envoyée à l'ensemble des nodes block creator via le mécanisme de Gossip actuel: envoie à tous les peers si la transaction n'a pas déjà été reçu. Si elle a été reçu on ne fait rien.
Quand un node reçoit une nouvelle transaction il réalise le processus suivant:
 * il valide que la transaction est nouvelle: définir comment?
 * il valide les données de la transaction (complète, signature, hash) sauf celles liées au ledger. Si NOK on rejète la transaction
 * On valide que la transaction n'est pas trop dans l'avenir: paramètre de la config. Si NOK on rejète la transaction.
 * il vérifie la validité de la transaction: Si la période de fin de validité d'une tx est inférieure ou égale à la période du bloc final le plus récent du thread de la transaction, alors la transaction est invalide.
 * il l'envoye à l'ensemble des peers auquels il est connecté via le mécanisme de Gossip actuel. Ce process ne doit pas bloquer la suite du traitement.
 * il stocke la transaction dans son pool de transaction en attente.

### Supression d'une transaction du transaction pool:
Les 2 conditions pour éliminer une transcation du pool:
 * la période de fin de validité devient inférieur ou égale à la période du dernier block final de son thread.
 * Si un block final de son thread la incluse et executée.
 * Si il n'y a plus de place dans le pool j'élime celle qui on le fee / par la taille (num::rational) le plus bas.

#### Ajout des transaction à un block créé:
Quand un node doit créer un block il ajoute des transaction à celui-ci.
Le processus d'ajout des transactions à un block est le suivant:
 * Seule les transactions dont l'émeteur appartient au même thread peut être ajouté au block créé.
 * le node trie les transactions du même thread qui sont dans le pool par fee / par la taille (num::rational) du plus haut au le plus bas. Pour chaque tx:
 * 1 - filterer les tx du pool: garder celles du thread où le bloc va être créé
 * 2 - les trier par fee / par la taille (num::rational) du plus haut au plus bas + privilégie les tx qui le concernent en premier
 * 3 - parcourir dans cet ordre, pour chaque tx tant qu'il y a de la place dans le bloc:
  * vérifier si appender la tx au bloc la rendrait invalide (cf regles vérification de la validité d'une transaction au sein d'un bloc) => skip
  * si ok, appender la tx à notre bloc et mise à jour du ledger courant.
 * A la fin le block est créé et propagé comme actuellement.