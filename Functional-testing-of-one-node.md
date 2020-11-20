Je l'ai mis en français car au départ je pensais l'envoyer par mail. Je te traduirai au fur et à mesure du dev.
# API de test d'un noeud:

## Idée
Pouvoir démarrer un noeud (appelé noeud principal) avec sa conf et tester des scénarios d’envoi / réception de données entre 1 à N faux noeud (noeud mock).
Le but est de pouvoir tester d'un point de vu fonctionnel le code des noeuds sur des scénarios précis.

## Fonctions proposées:
### Fonctionne dans un test Rust.
- Démarrer le noeud principal avec sa config.
- Démarre un noeud mock avec un scénario sous forme de liste de messages reçus avec réponse et envoyés un message sans demande initiale.
  * implémente le hanshake pour s’astreindre du problème de génération aléatoire des données.
  * Définir un ordre entre ces messages
  * simuler des coupures de connexion.
  * Vérifier que tous les messages ont bien été reçus
  * Vérifier que le noeud principal n'a pas eu d'erreur.
- Lancer un test et définir le résultat attendu.
- Terminer le test et vérifier le résultat.

### Détail d'implémentation
La difficulté est de demander au noeud principal de se connecter en local sur des ports différents.
Le plus simple est de modifier la fonction 
> crate::network::connection_controller::out_connector_fn

lorsque que l'on est en test et se connecter sur des ports différents.
Pour gérer les 2 cas, on peut utiliser
```
  #[cfg(not(test))]
  pub async fn out_connector_fn(..) {code normal}

  #[cfg(test)]
  pub async fn out_connector_fn(..) {code de mock}
```
  Le code de mock utilise l'adresse IP pour définir le port. Par exemple il n'attend que des IP en 127.0.0.xxx et utilise les xxx pour définir un port comme suit: 5000 + xxx
  L'outil de mock prépare à l'avance la base de noeud et démarre les noeud mock avant le démarrage du noeud principal.
  Comme cela vu du noeud principal les noeud mock ont des IP différentes et on peut les lancer en local sur la même IP et des ports différents.

Les messages reçu ou envoyés sont définis sous forme de structure désérialisée et non de données brutes.

Le noeud principal est vu dans son ensemble, les fonctions interne ne sont pas testée unitairement.

Le fonctionnement de l'API sera du type:
Description du scénario:
 * nombre de noeud mock.
 * définition des messages reçus et envoyés par noeud
 * optionnel: définir quand la connexion se coupe dans le scénario.
 * Résultat attendu: messages bien reçus et état du noeud principale (démarré / arrêté), panic ou pas générale.


