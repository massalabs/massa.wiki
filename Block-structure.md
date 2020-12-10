Endorsement:
    - numero de slot du bloc endorsé dans son thread
    - hash du bloc endorsé
    - clé publique de l'endorser
    - signature de l'endorser

Operation::Transaction:
    - numéro de slot de début de validité
    - numéro de slot de fin de validité
    - clé publique de l'émetteur
    - adresse du destinataire
    - montant
    - montant des frais de transaction
    - signature de l'émetteur

Q:
Tous les trucs qui composent une transaction ont une taille fixe ?

Si le temps de validité est écoulé sans que la transaction passe il se passe quoi ?

Du coup ça permet d'avoir une borne supérieure sur le temps que met une transaction à etre acceptée

Est-ce que plus la fin de la validité approche plus y a d'intérêt à inclure cette transaction ?

Elle risque pas de toujours passer derrière si y a toujours plus de transactions avec des frais de transactions plus élevés ?

Les frais de transaction non nuls c'est meme quand on créé des blocks avec ses propres transactions ?