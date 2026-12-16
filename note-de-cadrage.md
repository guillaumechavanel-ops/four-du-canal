# Note de cadrage : concours amateur de pâtisserie du Four du Canal

| Champ | Valeur |
| --- | --- |
| **Projet** | Inscriptions, notation et classement du premier concours amateur de pâtisserie |
| **Commanditaire** | Le Four du Canal, pâtisserie indépendante. Sponsor : la gérante (nom non communiqué) |
| **Version, date** | v1, 2026-12-15 (version initiale) |
| **Rédigé par** | Guillaume Chavanel |
| **Validé par, le** | *vide tant que non validée* |

**Sources.** Le brief du cas et un échange de quinze questions avec la gérante (annexe). Ses réponses sont simulées pour l'exercice : je les tiens pour vraies sauf avis contraire de sa part.

---

## 1. Contexte et enjeux

Le Four du Canal organise son **premier concours amateur de pâtisserie** le **samedi 2 janvier 2027**, de 14 h à 18 h, à la boutique, sur le thème de la galette des rois. Les candidats déposent une galette faite chez eux entre 14 h et 14 h 30 ; trois jurés la goûtent ; les résultats sont lus vers 17 h 30.

Aucun outil n'existe. Le plus proche vécu est la dégustation de l'an dernier : inscriptions sur un **cahier au comptoir**, notes sur des **fiches papier**. Le site WordPress de la boutique dépend d'un prestataire indépendant, absent jusqu'au 4 janvier ; la boutique communique surtout par Instagram et par sa messagerie Gmail.

**Déclencheur** : janvier est un mois creux, et la gérante veut faire venir du monde. Le concours vient d'être décidé : il reste moins de trois semaines, en pleine période des fêtes.

**Enjeu** : réussir une première édition qui remplit la boutique au moment des résultats.

## 2. Diagnostic : irritants et opportunités

| Irritant | Effet observé, source | Opportunité |
| --- | --- | --- |
| Doublons : chaque inscription est écrite à la main au comptoir, sans vérifier si le nom y figure déjà | Doublons à la dégustation, déclaré par la gérante ; nombre à recompter dans le cahier s'il a été gardé | Une liste unique où l'on ne peut pas s'inscrire deux fois |
| Absents : l'inscription gratuite n'engage à rien, et rien ne rappelle le rendez-vous | Des absents à la dégustation, déclaré par la gérante ; même pièce | Confirmer l'inscription et rappeler le rendez-vous |
| Places perdues : avec 30 places, un désistement sans liste d'attente laisse une place vide | Risque, pas d'incident vécu | Donner la place libérée au suivant |
| Classement à la main : 3 jurés, 4 critères dont un compte double, à additionner en moins de trois heures | Risque d'erreur et de retard à l'annonce | Calculer le classement dès la dernière note |
| Coordonnées exposées : un cahier au comptoir est lisible par qui se trouve derrière | Déduit du cahier et de la règle de la gérante : « personne d'autre ne doit voir les téléphones » | Réserver les coordonnées à ceux qui en ont besoin |
| Information introuvable : le concours ne peut pas être annoncé sur le site avant le 4/01 | La dernière modification du site a pris deux semaines | Une page publiable sans le prestataire |

**Le problème que ce projet traite**

La boutique doit réunir jusqu'à trente candidats majeurs en douze jours d'inscription au mieux, en pleine période des fêtes. La dernière fois qu'elle a pris des inscriptions, elle a eu des doublons et des absents, sans savoir qui viendrait vraiment. Le jour J, trois jurés devront noter jusqu'à trente galettes et annoncer un classement juste à heure fixe, devant les clients.

## 3. Parties prenantes et besoins

Priorité MoSCoW : Must (indispensable en première version), Should (attendu, l'outil démarre sans), Could (souhaitable).

| Partie prenante | Type | Rôle | Besoin reformulé | Priorité |
| --- | --- | --- | --- | --- |
| Gérante | Direction | Sponsor | Remplir le concours, savoir à tout moment combien sont inscrits | Must |
| Gérante | Métier | Jurée, lit les résultats | Noter et disposer d'un classement juste à 17 h 30 | Must |
| Vendeuse | Métier | Utilisatrice clé | Savoir qui est inscrit, gérer désistements et liste d'attente sans recopier | Must |
| Chef pâtissier invité, cliente fidèle | Métier | Jurés | Noter vite sur les quatre critères, connaître les allergènes de la galette avant de goûter | Must |
| Candidats amateurs | Métier | Destinataires | Comprendre les règles, s'inscrire, être sûrs d'être inscrits, savoir où et quand déposer | Must |
| Clients présents aux résultats | Métier | Informés | Voir le classement final | Should |
| Prestataire du site | IT | Informé | Aucun travail avant le 4/01, un lien à ajouter ensuite | Could |
| Assureur | Sécurité-juridique | Informé | Que seuls des majeurs participent | Must (règle) |

**Qui voit quoi, qui fait quoi**

| Rôle | Voit | Peut faire | Ne doit pas voir |
| --- | --- | --- | --- |
| Candidat | La présentation, le règlement, la confirmation de son inscription | S'inscrire ; se désister en prévenant la boutique ou par le lien de l'e-mail | Les autres candidats |
| Vendeuse | Inscrits, coordonnées, liste d'attente, candidats à appeler | Inscrire au comptoir, annuler, marquer un appel fait, numéroter les galettes au dépôt | Les notes avant l'annonce |
| Juré | Les galettes par numéro, avec leurs allergènes | Saisir ses notes | Coordonnées, nom derrière chaque numéro, notes des autres jurés avant la fin |
| Gérante | Tout, sauf pendant la dégustation où elle note par numéro | Valider la liste, clore les inscriptions, publier le classement, reprendre les fiches de secours | Le nom derrière chaque numéro jusqu'à l'annonce |
| Public | Le classement final | Rien | Notes détaillées, coordonnées |

Les galettes sont notées par numéro : la gérante et une cliente fidèle sont jurées et connaissent des candidats. Seule la vendeuse garde la correspondance numéro-nom jusqu'à l'annonce.

## 4. Vision et objectifs

**Vision** : une première édition où chaque candidat sait qu'il est inscrit et quand venir, où la boutique connaît à l'avance la liste exacte des participants, et où le jury annonce à l'heure un classement incontesté. Elle sert à la gérante, à la vendeuse, aux jurés et aux candidats, et laisse une liste de clients volontaires pour la suite.

| Objectif | Indicateur | Valeur de départ, origine |
| --- | --- | --- |
| Au moins 20 inscrits confirmés, sans doublon, au 30/12/2026 au soir | Inscrits confirmés (lien cliqué ou joints par téléphone) ; doublons à la clôture | 0, première édition ; cible déclarée par la gérante |
| Au moins 80 % des inscrits confirmés présents au dépôt le 02/01/2027 | Présents / inscrits confirmés | À établir : taux d'absence de la dégustation, à recompter dans le cahier |
| Classement annoncé au plus tard à 17 h 30 le 02/01/2027, sans erreur | Heure d'annonce ; recalcul à la main de trois candidats tirés au hasard | Aucun précédent mesuré |

## 5. Périmètre

Le brief fixe un socle : une page de présentation et d'inscription. Je le reprends, et je tranche ce qu'il laisse ouvert.

**Ce qui entre dans la première version**

- Une page lisible sur téléphone : date, lieu, horaires de dépôt, thème, règles, places (information introuvable)
- Une inscription qui fait confirmer la majorité, refuse un doublon d'e-mail ou de téléphone et affiche une confirmation claire (doublons, coordonnées exposées)
- Au comptoir, le candidat saisit lui-même son adresse sur un support informatique de la boutique, sans la dire à voix haute ni l'écrire sur papier ; sans adresse, la vendeuse l'inscrit et l'outil le marque « à appeler » (coordonnées exposées, absents)
- Une liste d'attente au-delà de 30, la place libérée passant d'elle-même au suivant (places perdues)
- La gestion des inscrits par la vendeuse et la gérante
- Au dépôt, la vendeuse relit les allergènes avec le candidat et les corrige si la recette a changé, avant de numéroter la galette : ils restent une déclaration du candidat
- La saisie des notes par chaque juré, galette par galette, et le calcul du classement : goût compté double, égalité départagée par le goût (classement à la main)
- Un e-mail de confirmation avec un lien « je confirme mon inscription » : sans clic sous 48 heures, le candidat passe dans la liste « à appeler », ce qui rattrape aussi une adresse mal saisie (absents)
- Un rappel par e-mail le 31/12 au matin, le 1er janvier étant férié (absents)

**Les sujets à décider, et ma recommandation**

| Sujet | Recommandation | Pourquoi |
| --- | --- | --- |
| Page dans le site ou séparée | Page séparée, annoncée sur Instagram et par un e-mail de la gérante, reliée au site après le 4/01 | Attendre le prestataire ferait perdre toute la période d'inscription |
| Niveau de réalisation (brief) | Niveau 2 engagé ; e-mails du niveau 3 en Should | Le classement juste est au cœur du problème ; les e-mails dépendent d'un accord sur l'adresse d'envoi |
| Envoi des e-mails | Réel si la gérante valide l'adresse d'envoi avant le 21/12 ; sinon en test, et tous les inscrits passent par les appels du 30/12 | Ne jamais annoncer un envoi qui n'a pas eu lieu |
| Saisie des notes | Sur téléphone, fiches papier en secours | Supprime le calcul à la main ; le papier couvre une panne |

**Hors de la première version** (exclu de ce projet, sans préjuger d'une version ultérieure)

- **Le paiement** : le concours est gratuit et la gérante ne veut pas en gérer.
- **Les modifications du site** : seul un lien sera ajouté après le 4/01.
- **Une lettre d'information** : le consentement est recueilli à l'inscription, l'envoi relève d'une décision commerciale ultérieure.
- **Photos et palmarès en ligne** : il faudrait l'accord des candidats sur leur image et leur nom.
- **Les éditions suivantes et un concours paramétrable** : évolution possible si cette édition réussit. La gérante réglerait elle-même le nom, le produit (galette, tarte ou autre), les dates, les places et les critères, et retrouverait les éditions passées. Elle repassera par le cadrage, avec le bilan de celle-ci.
- **Des comptes candidats** : un concours d'un après-midi ne justifie pas un mot de passe de plus.

## 6. Contraintes

| Registre | Contrainte | Qui l'impose |
| --- | --- | --- |
| Métier | 30 places, liste d'attente au-delà ; clôture le 30/12 au soir ; dépôt le 02/01 de 14 h à 14 h 30 | La gérante |
| Métier | Goût, aspect, feuilletage, créativité ; goût compté double ; égalité départagée par le goût ; participation gratuite | La gérante |
| Technique | Site non modifiable avant le 4/01 ; pas d'outil d'envoi en masse, messagerie Gmail | Indisponibilité du prestataire ; existant |
| Réglementaire | Participants majeurs | L'assureur |
| Réglementaire | Données limitées au nécessaire ; consentement séparé pour les nouvelles ; suppression du reste au 31/01/2027 | RGPD ; durée fixée par la gérante |
| Sécurité et accès | Coordonnées réservées à la gérante et à la vendeuse ; notes réservées au jury | La gérante |
| Accessibilité | Rien ne repose sur la seule couleur ; formulaire utilisable sur téléphone, erreurs expliquées | Le brief |
| Éco-conception | Page légère (pas de vidéo, images compressées), données supprimées au 31/01 | Proposée par le rédacteur |
| Délai | Page en ligne au plus tard le lundi 21/12/2026 ; concours le 02/01/2027 | La gérante |

## 7. Faisabilité no-code et recommandation

*Feux : 🟢 aucune difficulté ; 🟠 point d'attention, traité par une réserve ; 🔴 obstacle.*

| Critère | Ce que disent les sources | Feu |
| --- | --- | --- |
| Volume | 30 candidats et une liste d'attente ; au plus 360 notes | 🟢 |
| Règles métier | Âge, plafond, liste d'attente, pondération, départage : peu de règles, toutes énoncées | 🟢 |
| Sensibilité | Coordonnées de particuliers, allergènes d'une préparation | 🟠 |
| Intégrations | Aucune avec le site ; envoi depuis la messagerie de la boutique, à valider | 🟠 |
| Criticité | Pic le 02/01 : une panne retarde l'annonce | 🟠 |

**Verdict** : faisable en no-code, avec un secours papier le jour J et une adresse d'envoi validée.

**Limites** : pas de paiement, pas de compte candidat ; la majorité est déclarée, pas prouvée.

**Risques** : peu d'inscriptions (douze jours au mieux, pendant les fêtes) ; saisie bloquée le jour J (réseau, juré peu à l'aise) ; e-mails classés en indésirables.

**Conditions de succès** : page validée avant le 21/12, répétition avec les jurés avant le 2/01, vendeuse formée à la liste d'attente.

**Recommandation** : no-code total, avec une page autonome reliée au site plus tard. Les volumes et les règles sont faibles ; le vrai risque est le délai, que seule une solution montée en quelques jours sans le prestataire permet de tenir.

## 8. Hypothèses clés à valider

| Hypothèse | Ce qui casse si elle est fausse | Test | Qui, quand | Priorité |
| --- | --- | --- | --- | --- |
| Les jurés peuvent noter sur téléphone pendant la dégustation | Retour au calcul à la main | Répétition sur place avec deux galettes fictives | Gérante, 29/12 | Haute |
| Chaque critère est noté sur 10 | Classement faux | Question à la gérante | Gérante, avant la notation | Haute |
| La gérante accepte d'envoyer depuis la messagerie de la boutique | Pas de confirmation ni de rappel réels | Question, puis envoi test | Gérante, 21/12 | Moyenne |
| Elle accepte des inscriptions sans e-mail, téléphone obligatoire | Candidats écartés, ou inscrits injoignables | Question à la gérante | Gérante, 21/12 | Moyenne |
| Un candidat se désiste en prévenant la boutique ou par le lien | Places vides le jour J | Question ; tester que le lien libère la place | Gérante, 21/12 | Moyenne |
| Les candidats arrivent surtout par Instagram, sur téléphone | Page pensée pour le mauvais écran | Compter les inscriptions venues d'Instagram sur trois jours | Rédacteur, 24/12 | Moyenne |
| Le nom des candidats peut figurer au classement affiché | Classement à anonymiser | Case de consentement à l'inscription | Gérante, 21/12 | Basse |

## 9. Organisation et validation

| Jalon | Livré | Valide | Date |
| --- | --- | --- | --- |
| 1 | Note de cadrage validée | Gérante | 16/12/2026 |
| 2 | Page et inscription en ligne | Gérante | Visée le 18/12 ; au plus tard le 21/12 (imposée) |
| 3 | Outil des inscrits, des notes et du classement, validé après répétition avec le jury | Gérante | 29/12/2026 |
| 4 | Clôture, liste définitive | Gérante | 30/12/2026 au soir (imposée) |
| 5 | Concours et annonce ; suppression des données non consenties | Gérante | 02/01/2027 (imposée) ; 31/01/2027 |

**Mesures provisoires**

| Mesure | Qui | Jusqu'à quand | Ce que l'outil reprend |
| --- | --- | --- | --- |
| Annoncer le concours sur Instagram sans date d'ouverture, publiée une fois la page validée ; aucune inscription au comptoir avant la mise en ligne | Gérante | Mise en ligne | Toutes les inscriptions, en une liste |
| Fiches papier de notation, reprises par la gérante si la saisie tombe | Gérante | 02/01/2027 | Les notes |

**Appels de rappel** : le 30/12, la vendeuse appelle les candidats « à appeler » (sans e-mail ou sans clic) : le 31, chacun prépare le réveillon. Un candidat inscrit au comptoir le 30 après les appels reçoit le rappel de vive voix.

**Suivi** : un point de dix minutes avec la gérante à chaque jalon ; le nombre d'inscrits chaque soir du 21 au 30/12.

**Points ouverts, à confirmer avec la gérante avant de démarrer** : échelle de notation ; adresse exacte de la boutique ; accord sur l'adresse d'envoi des e-mails et sur les clients à qui elle peut écrire ; inscriptions sans e-mail ; publication du nom des candidats ; support informatique disponible au comptoir ; besoin particulier d'un juré ; date exacte du « lundi » ; budget ; cahier de la dégustation pour recompter doublons et absents.

**Retour du commanditaire** : *note à présenter de vive voix à la gérante.*

---

## Annexe : questions posées et réponses obtenues

Réponses simulées pour l'exercice.

| # | Question posée | Réponse obtenue (résumée) |
| --- | --- | --- |
| 1 | Première édition ? Comment s'est passée la dernière ? | Première fois ; dégustation l'an dernier, cahier au comptoir, doublons et absents |
| 2 | Pourquoi maintenant, à quoi verrez-vous la réussite ? | Janvier creux ; 20 candidats et la boutique pleine aux résultats |
| 3 | Déroulé de la journée ? | Samedi 2/01, 14 h à 18 h, galette des rois, dépôt 14 h à 14 h 30, résultats vers 17 h 30 |
| 4 | Qui peut participer, combien ? | Amateurs majeurs (assureur), 30 places, liste d'attente |
| 5 | Que savoir d'un candidat ? | Nom, prénom, e-mail, téléphone, allergènes de sa galette |
| 6 | Coût ? | Gratuit, pas de paiement |
| 7 | Date limite, désistement ? | 30/12 au soir ; place libérée donnée au suivant |
| 8 | Jury et notation ? | Trois jurés ; goût, aspect, feuilletage, créativité ; goût × 2 ; fiches papier |
| 9 | Classement, égalité ? | Moyenne, goût compté double ; égalité départagée par le goût ; la gérante lit les résultats |
| 10 | Qui voit quoi ? | Vendeuse : inscrits ; jury : notes ; téléphones réservés |
| 11 | Site WordPress ? | Prestataire absent jusqu'au 4/01 ; la dernière modification a pris deux semaines |
| 12 | Canaux actuels ? | Instagram, Gmail ; pas de lettre d'information |
| 13 | Messages aux candidats ? | Confirmation (adresse, heure de dépôt), rappel la veille |
| 14 | Mise en ligne, validation ? | Lundi au plus tard ; la gérante valide |
| 15 | Que garder après ? | Les e-mails des volontaires ; le reste supprimé |
