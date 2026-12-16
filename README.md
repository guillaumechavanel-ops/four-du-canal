# Prototype : concours de galettes du Four du Canal

Cas pratique Uncode School (fictif). Prototype des niveaux 1 et 2, avec les e-mails du niveau 3 simulés.

## Livrables

| Livrable | Fichier du dépôt | En ligne |
| --- | --- | --- |
| Note de cadrage | `note-de-cadrage.md` | https://claude.ai/artifact/MxgXbr5TDWYycTkFzJVEjN |
| Prototype | `index.html` | https://claude.ai/artifact/RXDMyK6XthjodjYewQqjM9 |
| README | `README.md` | https://claude.ai/artifact/4ED3Uw2kWDBV32L4xbaQ2q |

## Lancer le projet

- **En ligne** : ouvrir la démonstration https://claude.ai/artifact/RXDMyK6XthjodjYewQqjM9
- **En local** : télécharger `index.html` et l'ouvrir dans un navigateur. Aucune installation. Une connexion internet sert seulement à charger les polices.

Pour tester vite : *Espace équipe* → *Gérante* → *Charger des inscrits d'exemple*.

## Ce qui fonctionne vraiment

| Partie | État |
| --- | --- |
| Page du concours, lisible sur téléphone | Fonctionne |
| Inscription : champs vérifiés, majorité déclarée, doublon refusé (e-mail ou téléphone), message clair après l'envoi | Fonctionne |
| Compteurs publics : places encore libres, candidats confirmés, en attente de confirmation, liste d'attente | Fonctionne |
| Liste d'attente au-delà de 30 : quand c'est complet, le formulaire devient « S'inscrire sur liste d'attente » et donne le rang ; place libérée donnée d'elle-même au suivant | Fonctionne |
| Vendeuse : formulaire du comptoir en premier, liste des candidats repliable ; « Annuler l'inscription » avec confirmation | Fonctionne |
| Vendeuse : recherche « Vérifier une inscription » par nom, e-mail ou téléphone, avec réponse claire si la personne n'est pas inscrite | Fonctionne |
| Vendeuse : liste des inscrits, inscription au comptoir (avec ou sans e-mail), « à appeler », appel fait, annulation | Fonctionne |
| Dépôt : la vendeuse relit les allergènes avec le candidat, les corrige si la recette a changé, puis numérote la galette ; le juré voit « vérifiés au dépôt » | Fonctionne. Les allergènes restent une déclaration du candidat : l'outil ne peut pas les contrôler |
| Gérante : liste des inscrits sans les numéros de galette ; « Désister ou retirer » un candidat, avec confirmation, sa place passant au premier de la liste d'attente | Fonctionne |
| Jurés : notes sur 10 par critère, galettes par numéro avec leurs allergènes, sans les noms | Fonctionne |
| Classement : (2 × goût + aspect + feuilletage + créativité) / 5, moyenne des jurés, égalité départagée par le goût ; noms cachés jusqu'à l'annonce | Fonctionne |
| Classement public après l'annonce, « Candidat n° … » sans consentement | Fonctionne |
| Pied de page : mentions légales (éditeur, directrice de la publication, hébergeur) et page « Vos données » (finalités, qui voit quoi, durée, droits, CNIL), avec un lien depuis le formulaire | Fonctionne. Coordonnées de la boutique « à compléter » par la gérante |
| E-mails de confirmation (lien « je confirme »), liste d'attente, place libérée, rappel du 31/12 | **Simulés** : visibles dans la boîte d'envoi avec destinataire, déclencheur et contenu. Aucun n'est envoyé |
| Délai de 48 heures avant « à appeler » | **Simulé** : bouton « 48 heures plus tard » |

## Limites du prototype

- **Données** : gardées dans le navigateur de l'appareil. Chaque appareil a les siennes : plusieurs jurés ne peuvent pas noter en même temps sur leurs téléphones. L'outil réel aura une base partagée.
- **Accès** : aucun contrôle ; on choisit son rôle librement. L'outil réel donnera un accès par rôle : la vendeuse pour les inscrits et les numéros de galette ; la gérante pour les inscrits **sans les numéros**, puisqu'elle est jurée (le prototype le fait déjà dans sa vue) ; chaque juré pour ses seules notes.
- **Échelle de notation sur 10** et **adresse de la boutique** : à confirmer auprès de la gérante.
- Ce prototype valide le parcours ; il ne préjuge pas de l'outil retenu, choisi au livrable d'architecture (la note de cadrage recommande du no-code).

## Vérifications effectuées (15/12/2026)

| Vérification | Résultat |
| --- | --- |
| Envoi du formulaire vide | Refusé : 6 messages, un par champ, et le premier champ en erreur reçoit le focus |
| Deuxième inscription avec le même téléphone | Refusée avec un message clair |
| 31 inscriptions et plus | Les places passent à 0, les suivantes vont en liste d'attente ; une annulation fait monter le premier, avec un e-mail « place libérée » simulé |
| Notation et classement sur 8 galettes d'exemple | Classement cohérent avec la formule ; noms cachés avant l'annonce, numéro à la place du nom sans consentement |
