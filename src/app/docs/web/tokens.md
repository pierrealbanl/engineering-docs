---
title: 3. Les tokens
sidebar_label: 3. Les tokens
sidebar_position: 3
---

# Les tokens

Tu te connectes une fois à une application, et elle te reconnaît pendant des semaines. Elle ne garde pourtant pas ton mot de passe dans un coin. Alors, comment fait-elle ? Elle garde un **token**.

Cette page explique ce que c’est, ce qu’il contient, et pourquoi il faut le protéger comme une clé.

## 3.1. L’idée : le bracelet du parc d’attractions

Tu arrives dans un parc d’attractions. À l’entrée, tu montres ton billet et ta carte d’identité. L’employé vérifie, puis attache un **bracelet** à ton poignet.

Toute la journée, à chaque manège, tu montres simplement le bracelet. Personne ne te redemande ta carte d’identité. Le bracelet dit déjà tout :

- tu as **payé** ;
- il est valable **aujourd’hui** seulement ;
- sa couleur indique les manèges **auxquels tu as droit** ;
- il est **difficile à imiter**.

> Un **token** (*jeton* en français) est un texte que le serveur te donne après avoir vérifié qui tu es, et que tu montres ensuite à chaque demande pour prouver que tu as le droit de la faire.

### 3.1.1. Un mot, plusieurs sens

Le mot « token » veut dire « jeton », et on l’emploie dans plusieurs domaines. Ne les mélange pas :

| Domaine                      | Ce qu’est un token                                              |
|:-----------------------------|:----------------------------------------------------------------|
| **Le web** (cette page)      | Un badge qui prouve ton identité ou tes droits                  |
| **L’intelligence artificielle** | Un petit morceau de texte, un mot ou un bout de mot          |
| **Les cryptomonnaies**       | Une unité de valeur enregistrée dans une blockchain             |

## 3.2. Pourquoi ne pas envoyer le mot de passe à chaque fois

Rappelle-toi : [HTTP oublie tout](#/docs/web-http-https-cookies) entre deux requêtes. Il faut donc prouver qui l’on est **à chaque fois**. L’idée la plus simple serait de renvoyer le mot de passe avec chaque demande. Ce serait une très mauvaise idée :

| Avec le mot de passe                                            | Avec un token                                         |
|:----------------------------------------------------------------|:------------------------------------------------------|
| L’application doit le garder quelque part, au risque d’un vol    | Elle garde seulement le token                         |
| Volé, il ouvre tout, et peut-être aussi tes autres comptes       | Volé, il ne sert que sur ce service                   |
| Il reste valable jusqu’à ce que tu le changes                    | Il expire tout seul, parfois en quelques minutes      |
| Il donne tous les droits                                         | Il peut n’en donner que quelques-uns                  |
| Le vérifier est volontairement lent                              | Le vérifier est très rapide                           |

:::info
Pourquoi vérifier un mot de passe est-il *volontairement* lent ? Pour décourager les voleurs. Un serveur sérieux ne conserve jamais ton mot de passe, mais son **empreinte**, calculée par une opération lourde. Une fraction de seconde ne te gêne pas. Pour un voleur qui veut essayer des milliards de mots de passe, c’est un mur.
:::

## 3.3. Authentification et autorisation

Deux mots se ressemblent beaucoup, et même les adultes les confondent :

| Mot                  | La question             | Au parc                                            |
|:---------------------|:------------------------|:---------------------------------------------------|
| **Authentification** | *Qui* es-tu ?           | Montrer sa carte d’identité à l’entrée             |
| **Autorisation**     | *Qu’as-tu le droit* de faire ? | Avoir la bonne couleur de bracelet pour ce manège |

On peut très bien être authentifié sans être autorisé. Le parc sait parfaitement qui tu es, mais tu mesures 1,20 m et ce manège demande 1,40 m.

HTTP a d’ailleurs deux codes différents : `401` signifie « je ne sais pas qui tu es, connecte-toi », et `403` signifie « je sais qui tu es, et c’est non ».

## 3.4. Le voyage d’un token

```mermaid
sequenceDiagram
    participant A as Application
    participant S as Serveur
    A->>S: Identifiant et mot de passe
    Note over S: Vérifie, puis fabrique un token
    S-->>A: Voici ton token
    Note over A: Range le token
    A->>S: Mes messages, avec le token
    Note over S: Vérifie le token
    S-->>A: Voici tes messages
    A->>S: Mes messages, avec un token expiré
    S-->>A: 401, reconnecte-toi
```

1. **La connexion.** Tu donnes ton mot de passe, une seule fois.
2. **La fabrication.** Le serveur vérifie et crée un token.
3. **Le rangement.** L’application le garde sur ton appareil.
4. **L’utilisation.** Elle le joint à chaque requête, le plus souvent dans un en-tête.
5. **La vérification.** Le serveur regarde le token avant de faire quoi que ce soit.
6. **L’expiration.** Un jour, le token n’est plus valable, et il en faut un nouveau.

L’en-tête ressemble à ceci :

```http
GET /messages HTTP/1.1
Host: api.exemple.fr
Authorization: Bearer mF9x2B5fAKEjqM4zT1
```

Le mot *Bearer* veut dire « porteur ». Il contient un avertissement : **celui qui porte le token est accepté.** Le serveur ne vérifie pas que c’est bien toi qui le tiens, exactement comme un billet de cinéma. Si tu le perds, celui qui le trouve voit le film.

## 3.5. Deux façons de fabriquer un token

### 3.5.1. Le token opaque : un numéro de vestiaire

Au vestiaire, on te donne le ticket n° 583. Le ticket, à lui seul, ne dit rien : ni ton nom, ni la couleur de ton manteau. Il faut aller regarder au crochet 583.

Un **token opaque** est une longue suite de caractères tirée au hasard. Le serveur garde de son côté une liste : « ce token appartient à Léa, jusqu’à vendredi ». À chaque requête, il consulte sa liste.

### 3.5.2. Le token autonome : un passeport

Un passeport, au contraire, contient les informations : nom, date de naissance, date de fin. Le douanier n’a pas besoin de téléphoner à la mairie. Il lit et vérifie que le document est authentique.

Le plus connu des tokens de ce type s’appelle **JWT**, pour *JSON Web Token*.

| | Token opaque | Token autonome (JWT) |
|:--|:--|:--|
| Image | Ticket de vestiaire | Passeport |
| Contient des informations ? | Non | Oui |
| Le serveur doit-il consulter une liste ? | Oui, à chaque fois | Non, il vérifie la signature |
| Peut-on l’annuler tout de suite ? | Oui, on le raye de la liste | Difficile : il reste valable jusqu’à sa date de fin |
| Idéal pour | Garder un contrôle total | De nombreux serveurs qui vérifient chacun de leur côté |

## 3.6. Un JWT vu de l’intérieur

Un JWT est composé de **trois parties séparées par des points** :

```text
eyJhbGciOiJIUzI1NiJ9 . eyJuYW1lIjoiTGVhIn0 . 4kP9xQ7signature
      en-tête               contenu            signature
```

(Les espaces sont ajoutés ici pour la lecture ; il n’y en a pas dans un vrai token.)

| Partie        | Ce qu’elle contient                    | Sur un passeport                           |
|:--------------|:---------------------------------------|:-------------------------------------------|
| **En-tête**   | La façon dont le token est signé       | Le type de document                        |
| **Contenu**   | Les informations                       | La page avec le nom et les dates           |
| **Signature** | La preuve que rien n’a été changé      | L’hologramme et le tampon officiel         |

### 3.6.1. Le contenu : des affirmations

Une fois décodée, la partie du milieu est lisible :

```json
{
  "sub": "utilisateur-583",
  "name": "Léa",
  "role": "joueuse",
  "iat": 1798650000,
  "exp": 1798650900
}
```

Chaque ligne est une **affirmation** (*claim*). `sub` dit de qui l’on parle, `iat` quand le token a été créé, et `exp` quand il expire. Les deux grands nombres sont des dates, comptées en secondes depuis le 1er janvier 1970, une habitude des ordinateurs. Ici, 900 secondes les séparent : ce token vit **15 minutes**.

### 3.6.2. Encodé ne veut pas dire secret

:::danger
**Tout le monde peut lire le contenu d’un JWT ordinaire.** Il a l’air chiffré, mais il est seulement *encodé* : écrit avec un autre alphabet, nommé **Base64**, pour voyager facilement. C’est comme écrire en morse : cela paraît mystérieux, mais il suffit de connaître la table. On n’y met donc jamais un mot de passe ni une information secrète.
:::

| Opération    | But                                 | Peut-on revenir en arrière ?          |
|:-------------|:------------------------------------|:--------------------------------------|
| **Encoder**  | Changer d’alphabet pour transporter | Oui, tout le monde                    |
| **Chiffrer** | Cacher                              | Oui, avec la clé                      |
| **Hacher**   | Obtenir une empreinte               | Non                                   |
| **Signer**   | Prouver l’auteur et l’absence de modification | Ce n’est pas le but : on vérifie |

### 3.6.3. La signature : le sceau de cire

Si tout le monde peut lire le token, qu’est-ce qui empêche Léa de remplacer `"role": "joueuse"` par `"role": "administratrice"` ?

La **signature**. Autrefois, un roi fermait ses lettres avec un sceau de cire. On pouvait lire la lettre, mais si quelqu’un la modifiait, il devait refaire le sceau, et seul le roi possédait la bague.

Pour signer, le serveur prend l’en-tête, le contenu et sa **clé secrète**, et passe le tout dans une opération mathématique. Le résultat est la signature. Change une seule lettre du contenu, et la signature attendue devient complètement différente.

```mermaid
flowchart TD
    T["Token reçu"] --> C["Recalculer la signature avec la clé secrète"]
    C --> Q{"Identique à celle du token ?"}
    Q -- "Non" --> R["Refusé : le token a été modifié"]
    Q -- "Oui" --> E{"Encore valable ?"}
    E -- "Non" --> X["Refusé : le token a expiré"]
    E -- "Oui" --> O["Accepté"]
```

Léa peut donc modifier son token, mais elle ne peut pas fabriquer la signature qui va avec. Le serveur le rejette aussitôt.

:::info
Il existe deux manières de signer. Avec **une seule clé**, le même secret signe et vérifie : c’est simple, mais tous ceux qui vérifient pourraient aussi fabriquer de faux tokens. Avec **deux clés**, la clé privée signe et la clé publique vérifie. Un seul serveur sait créer des tokens, et tous les autres savent les contrôler. Tu retrouves l’idée des deux clés de HTTPS.
:::

## 3.7. Access token et refresh token

Il y a un dilemme. Un token qui vit longtemps est **pratique**, mais dangereux s’il est volé. Un token qui vit 15 minutes est **sûr**, mais personne ne veut retaper son mot de passe 4 fois par heure.

La solution consiste à en utiliser deux :

| | Access token | Refresh token |
|:--|:--|:--|
| En français | Jeton d’accès | Jeton de renouvellement |
| Durée de vie | Courte : souvent quelques minutes à une heure | Longue : des jours, voire des mois |
| Sert à | Demander des données | Obtenir un nouvel access token, et rien d’autre |
| Voyage | À chaque requête | Rarement |
| À l’hôtel | La carte de ta chambre, désactivée chaque soir | Ta réservation, à montrer à la réception pour avoir une nouvelle carte |

```mermaid
sequenceDiagram
    participant A as Application
    participant S as Serveur
    A->>S: Mes messages, avec l’access token
    S-->>A: 401, il a expiré
    A->>S: Voici mon refresh token
    Note over S: Vérifie qu’il n’a pas été annulé
    S-->>A: Voici un nouvel access token
    A->>S: Mes messages, avec le nouveau token
    S-->>A: Voici tes messages
```

Tout cela se passe en une fraction de seconde, sans que tu voies quoi que ce soit.

Beaucoup de services ajoutent une sécurité, la **rotation** : chaque refresh token ne sert qu’une fois, et son utilisation en donne un nouveau. Si un ancien réapparaît, c’est sans doute qu’il a été volé, et le serveur annule tout.

## 3.8. Token ou cookie, quelle différence

La question est un piège, car **ils ne jouent pas le même rôle** :

- le **token** est ce que l’on montre : le bracelet ;
- le **cookie** est une façon de le ranger et de le transporter : la poche.

On peut très bien mettre un token dans un cookie, et c’est même fréquent. Ce que l’on compare vraiment, ce sont deux organisations :

| | Session classique | Token autonome |
|:--|:--|:--|
| Où sont les informations ? | Sur le serveur, dans une liste | Dans le token |
| Ce que tient le navigateur | Un simple numéro | Un document signé |
| Déconnecter quelqu’un tout de suite | Facile | Plus compliqué |
| Avec beaucoup de serveurs | Ils doivent partager la liste | Chacun vérifie seul |

Aucune des deux n’est meilleure dans tous les cas. Un site classique se porte très bien avec des sessions.

## 3.9. Où ranger un token

| Endroit                       | Avantage                                        | Risque                                                     |
|:------------------------------|:------------------------------------------------|:-----------------------------------------------------------|
| **Cookie `HttpOnly`**         | Le JavaScript de la page ne peut pas le lire     | Envoyé tout seul : il faut `SameSite` contre le CSRF       |
| **`localStorage`**            | Très simple                                     | Tout JavaScript de la page peut le lire, même malveillant   |
| **En mémoire**                | Disparaît avec l’onglet                         | Perdu dès que l’on recharge la page                        |
| **Coffre du téléphone**       | Protégé par l’appareil                          | Réservé aux applications mobiles                           |

Le danger de la deuxième ligne s’appelle une faille **XSS** : un pirate réussit à glisser son propre programme dans la page d’un site, par exemple dans un commentaire mal contrôlé. Ce programme s’exécute chez tous les visiteurs, et peut voler ce qui traîne.

## 3.10. « Se connecter avec Google »

Tu as sûrement déjà vu ce bouton. Il repose sur des tokens et sur un système nommé **OAuth 2.0**, complété par **OpenID Connect** pour tout ce qui touche à l’identité.

Pense au voiturier d’un grand hôtel. Certaines voitures ont une clé spéciale pour lui : elle démarre la voiture, mais n’ouvre pas le coffre. Tu prêtes ta voiture sans donner ton trousseau.

```mermaid
sequenceDiagram
    participant T as Toi
    participant J as Site de jeux
    participant G as Google
    T->>J: Je me connecte avec Google
    J-->>T: Va voir Google
    T->>G: Mon mot de passe, et oui, j’accepte
    G-->>T: Un code temporaire à remettre au site
    T->>J: Voici le code
    J->>G: Échange ce code contre un token
    G-->>J: Voici un token limité au nom et à l’e-mail
    J-->>T: Bienvenue, Léa
```

Le point essentiel : **le site de jeux ne voit jamais ton mot de passe Google.** Il reçoit un token limité. Ces limites s’appellent des **scopes** : « peut lire le nom et l’e-mail », mais pas « peut lire les messages ».

:::tip
Avant d’accepter, lis la liste des droits demandés. Un jeu de cartes n’a aucune raison de vouloir lire tes contacts. Tu peux aussi retirer ces accès plus tard, dans les réglages de ton compte.
:::

## 3.11. Les autres tokens que tu peux croiser

| Token                              | À quoi il sert                                                                   |
|:-----------------------------------|:---------------------------------------------------------------------------------|
| **Clé d’API**                      | Identifier un *programme* qui utilise un service, plutôt qu’une personne         |
| **Jeton anti-CSRF**                | Prouver qu’un formulaire vient bien du site, et pas d’un autre                   |
| **Lien « mot de passe oublié »**   | Le long texte à la fin du lien est un token, valable une fois et peu de temps    |
| **Code à 6 chiffres**              | Un jeton à usage unique, qui prouve que tu as bien ton téléphone                 |

## 3.12. Protéger ses tokens

:::danger
**Qui a ton token est toi**, aux yeux du serveur, même sans connaître ton mot de passe. Beaucoup de comptes de jeux et de messageries sont volés ainsi : on demande à la victime de « copier un code » depuis les outils de son navigateur, ou d’installer un faux programme. Ce code est son token. Ne copie jamais une ligne de texte qu’un inconnu te demande d’aller chercher, et n’envoie jamais une capture d’écran où elle apparaît.
:::

Si tu penses qu’un token a été volé :

1. Choisis « Se déconnecter de tous les appareils », ce qui annule les tokens.
2. Change ton mot de passe.
3. Active la double vérification.
4. Préviens un adulte de confiance.

Les développeurs ont aussi leurs règles : toujours utiliser HTTPS, donner une durée de vie courte, limiter les droits au strict nécessaire, et ne jamais écrire un token dans un code publié sur Internet.

## 3.13. Ce qu’il faut retenir

- Un token est un **badge temporaire** remis après la connexion, pour ne plus envoyer le mot de passe.
- Il peut être **opaque** (un numéro à chercher dans une liste) ou **autonome** (un document signé, comme un JWT).
- Le contenu d’un JWT est **lisible par tous**, mais **impossible à modifier** sans casser la signature.
- L’**access token** vit peu de temps, le **refresh token** sert à en obtenir un nouveau.
- Un token volé donne accès au compte : il se protège comme une clé.

## 3.14. Le vocabulaire de la page

| Mot                  | En une phrase                                                         |
|:---------------------|:----------------------------------------------------------------------|
| **Token**            | Un texte qui prouve une identité ou un droit                          |
| **Authentification** | Vérifier qui tu es                                                    |
| **Autorisation**     | Vérifier ce que tu as le droit de faire                               |
| **Bearer**           | « Porteur » : celui qui tient le token est accepté                    |
| **JWT**              | Un token qui contient ses informations et une signature               |
| **Signature**        | La preuve qu’un texte n’a pas été modifié                             |
| **Expiration**       | Le moment où un token cesse d’être valable                            |
| **Scope**            | La liste de ce qu’un token autorise                                   |
| **OAuth 2.0**        | Un système pour prêter un accès limité sans donner son mot de passe   |

## 3.15. Quiz

1. Pourquoi ne pas envoyer le mot de passe à chaque requête ?
2. Quelle est la différence entre authentification et autorisation ?
3. Peut-on lire le contenu d’un JWT sans clé ?
4. Que se passe-t-il si Léa modifie son token pour devenir administratrice ?
5. À quoi sert le refresh token ?
6. Le token et le cookie sont-ils la même chose ?
7. Un inconnu te demande de copier un code depuis les outils de ton navigateur. Que fais-tu ?

### 3.15.1. Réponses

1. Parce qu’il faudrait le garder sur l’appareil, qu’il donne tous les droits et qu’il n’expire pas. Un token est limité et temporaire.
2. L’authentification dit qui tu es, l’autorisation dit ce que tu peux faire.
3. Oui. Il est encodé, pas chiffré.
4. La signature ne correspond plus, et le serveur refuse le token.
5. À obtenir un nouvel access token sans retaper le mot de passe.
6. Non. Le token est le badge, le cookie est une façon de le ranger et de l’envoyer.
7. Tu refuses. Ce code est sans doute ton token, et il lui ouvrirait ton compte.

Pour continuer, passe de l’autre côté de l’écran avec la section [Les serveurs](#/docs/serveurs-preambule).
