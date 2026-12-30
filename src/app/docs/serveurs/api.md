---
title: 2. Les API
sidebar_label: 2. Les API
sidebar_position: 2
---

# Les API

Ton application météo ne possède aucun satellite. Un site de voyages n’a pas d’avions, et pourtant il connaît tous les horaires. Comment font-ils ? Ils **demandent** à d’autres programmes, grâce à des API.

Cette page explique ce qu’est une API, puis suit une requête pas à pas, de ton doigt jusqu’à la base de données, et retour.

## 2.1. Qu’est-ce qu’une API

> Une **API** (*Application Programming Interface*) est la liste des demandes qu’un programme accepte de recevoir d’un autre programme, avec la façon de les formuler et la forme des réponses.

### 2.1.1. Le serveur du restaurant

Au restaurant, tu n’entres pas en cuisine. Tu regardes la **carte**, tu commandes au **serveur**, et il t’apporte le plat.

- Tu n’as pas besoin de savoir cuisiner.
- La cuisine peut changer de four sans te prévenir.
- Tu ne peux pas commander ce qui n’est pas sur la carte.
- Tu ne peux pas te servir toi-même dans le frigo.

L’API joue le rôle de la carte et du serveur. Elle se place **entre** celui qui demande et celui qui fait.

```mermaid
flowchart LR
    A["Application : le client"] -- "requête" --> B["API : la carte et le serveur"]
    B --> C["Programme : la cuisine"]
    C --> D["Base de données : le garde-manger"]
    D --> C
    C --> B
    B -- "réponse" --> A
```

### 2.1.2. Une interface, c’est quoi

Le mot important est **interface** : le point de contact entre deux choses. Une prise électrique en est une. Tu branches n’importe quel appareil sans savoir d’où vient le courant : barrage, éolienne ou centrale. Il suffit que la fiche ait la bonne forme.

Une page web est une interface pour les **humains** : des boutons, des couleurs. Une API est une interface pour les **programmes** : pas de couleurs, seulement des données bien rangées.

| | Site web | API |
|:--|:--|:--|
| S’adresse à | Des humains | Des programmes |
| Répond avec | Une page mise en forme | Des données brutes |
| Pour la météo | Un joli soleil et « 24 °C » | `"temperature": 24` |

### 2.1.3. Le mot API est plus large que le web

Une API n’est pas toujours sur Internet. Quand une application prend une photo, elle utilise l’API de l’appareil photo de ton téléphone. Dans cette page, on parle des **API web**, celles que l’on appelle à travers le réseau, avec [HTTP](#/docs/web-http-https-cookies).

## 2.2. À quoi servent les API

| Raison                              | Exemple                                                                      |
|:------------------------------------|:-----------------------------------------------------------------------------|
| **Réutiliser**                      | Afficher une carte sans redessiner toute la planète                          |
| **Partager un même cerveau**        | Le site, l’application iPhone et l’application Android utilisent la même API  |
| **Protéger**                        | Personne ne touche directement à la base de données                          |
| **Séparer le travail**              | Une équipe fait l’écran, une autre le serveur, en respectant la même carte   |
| **Changer sans tout casser**        | Remplacer la base de données sans modifier l’application                     |

Quand tu achètes quelque chose en ligne, plusieurs API travaillent : une pour le paiement, une pour calculer la livraison, une pour envoyer l’e-mail de confirmation, une pour suivre le colis.

## 2.3. À quoi ressemble une demande

### 2.3.1. L’adresse : un endpoint

Chaque plat de la carte a son adresse, que l’on appelle un **endpoint** (*point d’accès*). Avec la méthode HTTP, elle forme une petite phrase :

| Demande                | En français                          |
|:-----------------------|:-------------------------------------|
| `GET /livres`          | Donne-moi la liste des livres        |
| `GET /livres/42`       | Donne-moi le livre n° 42             |
| `POST /livres`         | Ajoute ce nouveau livre              |
| `PATCH /livres/42`     | Modifie un détail du livre n° 42     |
| `DELETE /livres/42`    | Supprime le livre n° 42              |

Remarque la logique : l’adresse est un **nom** (quoi ?) et la méthode est un **verbe** (que faire ?). Quand on connaît `/livres`, on devine tout de suite comment fonctionne `/auteurs`.

### 2.3.2. Les précisions

On peut ajouter des paramètres après un `?` : `GET /livres?genre=aventure&page=2`. En français : « les livres d’aventure, deuxième page ».

Pourquoi des pages ? S’il y a un million de livres, tout envoyer d’un coup serait très long. Comme dans un catalogue, on en montre 20 à la fois. C’est la **pagination**.

### 2.3.3. Le format : JSON

Deux programmes écrits dans des langages différents doivent échanger des données que chacun comprend. Le format le plus courant est **JSON** :

```json
{
  "id": 42,
  "titre": "L’Île au trésor",
  "auteur": "Robert Louis Stevenson",
  "disponible": true,
  "genres": ["aventure", "pirates"]
}
```

C’est une fiche à remplir : à gauche le nom de la case, à droite sa valeur. Les accolades `{ }` entourent une fiche, les crochets `[ ]` entourent une liste. Un humain peut le lire, et une machine aussi.

### 2.3.4. La réponse et son code

L’API répond avec un code HTTP et, souvent, du JSON :

| Code  | Ce que dit l’API                                  | Au restaurant                          |
|:------|:--------------------------------------------------|:---------------------------------------|
| `200` | Voici ce que tu as demandé                        | « Votre plat »                         |
| `201` | C’est créé                                        | « C’est noté »                         |
| `400` | Je ne comprends pas ta demande                    | « Une pizza… sans rien ? »             |
| `401` | Je ne sais pas qui tu es                          | « Avez-vous une réservation ? »        |
| `403` | Tu n’as pas le droit                              | « Cette salle est privée »             |
| `404` | Cela n’existe pas                                 | « Nous n’avons pas ce plat »           |
| `429` | Tu demandes trop vite                             | « Un instant, vous avez déjà commandé 50 plats » |
| `500` | J’ai eu un problème                               | « Le four est en panne »               |

## 2.4. Le voyage complet d’une requête

Voici la partie la plus importante de la page. Léa ouvre une application de bibliothèque et appuie sur « Emprunter » pour *L’Île au trésor*. Suivons sa demande.

```mermaid
sequenceDiagram
    participant L as Léa
    participant A as Application
    participant P as API
    participant M as Programme métier
    participant B as Base de données
    L->>A: Appuie sur Emprunter
    A->>P: POST /emprunts, avec son token
    Note over P: Qui es-tu ? La demande est-elle bien écrite ?
    P->>M: Léa veut le livre 42
    M->>B: Le livre 42 est-il libre ?
    B-->>M: Oui
    Note over M: Léa a-t-elle droit à un livre de plus ?
    M->>B: Note l’emprunt
    B-->>M: C’est enregistré
    M-->>P: Accepté, retour le 14
    P-->>A: 201, avec les détails en JSON
    A-->>L: Bonne lecture !
```

### 2.4.1. Étape 1 : l’application prépare la demande

L’appui sur le bouton déclenche un petit programme. Il rassemble la méthode (`POST`), l’adresse (`/emprunts`), le [token](#/docs/web-tokens) de Léa, et le corps : `{ "livre": 42 }`.

Il affiche aussi une petite roue qui tourne. Il ne sait pas encore si cela va marcher, et il prévient Léa d’attendre.

### 2.4.2. Étape 2 : la demande traverse le réseau

Le nom devient un numéro grâce au DNS, un tunnel HTTPS protège l’échange, et la demande est découpée en paquets. Ils sautent de machine en machine jusqu’au serveur. Si le serveur est loin, c’est souvent cette étape qui prend le plus de temps.

### 2.4.3. Étape 3 : l’accueil

Avant la cuisine, il y a l’accueil. Dans les grands services, il porte un nom : la **passerelle d’API** (*API gateway*). On y contrôle :

- **L’identité** : le token est-il authentique et encore valable ?
- **Le rythme** : cette personne n’envoie-t-elle pas 1 000 demandes par seconde ?
- **La direction** : quel programme doit s’occuper de cette demande ?

Si quelque chose ne va pas, la demande s’arrête ici. Inutile de déranger la cuisine.

### 2.4.4. Étape 4 : la validation

L’API vérifie ensuite que la demande a un sens. Le numéro du livre est-il bien un nombre ? Manque-t-il quelque chose ?

> **Règle d’or des serveurs : ne jamais faire confiance à ce qui vient de l’extérieur.**

L’application a peut-être déjà vérifié, mais un pirate peut très bien envoyer une demande à l’API *sans passer par l’application*. Le serveur vérifie donc toujours lui-même.

### 2.4.5. Étape 5 : les règles

C’est ici que se trouve l’intelligence du service, que l’on appelle la **logique métier**. Pour une bibliothèque : le livre est-il libre ? Léa a-t-elle déjà 5 livres ? A-t-elle un retard ? Ce sont les règles que la bibliothécaire appliquerait elle-même.

### 2.4.6. Étape 6 : la base de données

Le programme demande à la base de vérifier et d’enregistrer. Que se passe-t-il si Léa et Tom empruntent le même livre à la même milliseconde ? La base de données sait gérer ce cas avec une **transaction** : un groupe d’actions qui réussissent toutes ensemble, ou pas du tout. L’un des deux obtient le livre, l’autre reçoit un refus poli. Jamais les deux.

### 2.4.7. Étape 7 : le retour

La réponse refait le chemin en sens inverse : code `201`, et un JSON avec la date de retour. L’application la lit, arrête la petite roue et affiche « Bonne lecture ! ».

### 2.4.8. Combien de temps tout cela prend-il

| Étape                                | Durée possible     |
|:-------------------------------------|:-------------------|
| Voyage aller                         | 20 ms              |
| Accueil et validation                | 2 ms               |
| Règles et base de données            | 15 ms              |
| Voyage retour                        | 20 ms              |
| Affichage                            | 10 ms              |
| **Total**                            | **67 ms**          |

Ces chiffres sont un exemple, et changent beaucoup d’un service à l’autre. Le total est ce que l’on appelle la **latence** : le temps entre la demande et la réponse. En dessous de 100 ms environ, l’être humain a l’impression que c’est immédiat.

## 2.5. Quand ça se passe mal

Sur un réseau, tout peut tomber en panne. Une bonne application le prévoit.

### 2.5.1. La réponse n’arrive jamais

On n’attend pas éternellement. Après un délai, le **timeout**, l’application abandonne et prévient l’utilisateur.

### 2.5.2. Réessayer, mais intelligemment

Si le serveur est débordé et que 10 000 applications réessaient toutes en même temps, elles l’achèvent. On attend donc de plus en plus longtemps : 1 seconde, puis 2, puis 4, avec un peu de hasard pour ne pas toutes revenir ensemble. C’est comme rappeler quelqu’un dont la ligne est occupée.

### 2.5.3. Le piège de la double commande

Léa paie un livre. Le paiement réussit, mais la réponse se perd en route. L’application croit que cela a échoué et réessaie. Léa va-t-elle payer deux fois ?

Pour l’éviter, l’application joint un **numéro unique** à la demande. Si l’API reçoit deux fois le même numéro, elle sait que c’est la même commande et ne la refait pas.

> Une opération est **idempotente** quand la faire plusieurs fois donne le même résultat que la faire une seule fois.

Appuyer sur le bouton « étage 3 » de l’ascenseur est idempotent : appuyer 5 fois ne mène pas à l’étage 15. Ajouter du sel dans la soupe ne l’est pas.

## 2.6. Les grandes familles d’API

Il existe plusieurs façons d’organiser le restaurant :

| Style         | L’idée                                                    | Au restaurant                                        | Souvent utilisé pour                    |
|:--------------|:----------------------------------------------------------|:-----------------------------------------------------|:----------------------------------------|
| **REST**      | Une adresse par chose, avec les verbes HTTP                | Une carte avec des plats fixes                       | La majorité des API publiques           |
| **GraphQL**   | Une seule adresse, on décrit exactement ce que l’on veut  | « Composez votre assiette »                          | Les écrans qui mélangent beaucoup de données |
| **gRPC**      | Des messages très compacts, entre serveurs                | Le langage codé et rapide des cuisiniers entre eux   | Les échanges internes, très nombreux    |
| **WebSocket** | Une ligne qui reste ouverte dans les deux sens            | Un talkie-walkie entre la table et la cuisine        | Messageries, jeux, cours en direct      |
| **Webhook**   | C’est le serveur qui t’appelle quand il y a du nouveau    | « Laissez votre numéro, on vous rappelle »           | Prévenir qu’un paiement a réussi        |

### 2.6.1. Pourquoi GraphQL existe

Avec REST, tu demandes le livre 42 et tu reçois *toute* sa fiche, même si tu ne voulais que le titre. C’est trop. Et si tu veux aussi la photo de l’auteur, il faut une deuxième demande. Ce n’est pas assez. GraphQL permet de dire « je veux le titre, et la photo de l’auteur, rien d’autre », en une seule fois. En échange, il est plus compliqué à mettre en place côté serveur.

### 2.6.2. Pourquoi les WebSockets existent

Avec HTTP classique, le serveur ne parle jamais le premier. Pour une messagerie, l’application devrait demander « du nouveau ? » toutes les secondes, comme un enfant en voiture qui répète « on arrive quand ? ». Avec un WebSocket, la ligne reste ouverte et le serveur annonce lui-même « nouveau message ! ».

## 2.7. Protéger une API

| Protection              | Contre quoi                                                                  |
|:------------------------|:-----------------------------------------------------------------------------|
| **HTTPS**               | Ceux qui écoutent en route                                                   |
| **Token ou clé d’API**  | Ceux qui n’ont pas le droit d’entrer                                         |
| **Vérification des droits** | Léa, bien connectée, qui essaierait de lire les emprunts de Tom          |
| **Validation**          | Les demandes piégées ou mal écrites                                          |
| **Limite de rythme**    | Ceux qui envoient trop de demandes, par erreur ou pour faire tomber le service |

La troisième ligne est souvent oubliée. Si Léa voit ses emprunts à l’adresse `/utilisateurs/583/emprunts`, que se passe-t-il si elle remplace 583 par 584 ? Une API bien faite répond `403` ou `404`. Une API mal faite montre les emprunts de quelqu’un d’autre.

:::info
**CORS** est un mot que tous les développeurs web rencontrent. Un navigateur empêche normalement une page du site A de lire les réponses d’une API du site B. Avec CORS, le site B peut dire « j’autorise le site A ». C’est une protection du *navigateur* : elle protège les visiteurs, mais ne remplace pas la vérification des droits par l’API.
:::

## 2.8. La documentation et les versions

Une carte de restaurant sans explications ne sert à rien. Une API publie donc une **documentation** : la liste des endpoints, ce qu’ils attendent, ce qu’ils renvoient, et les erreurs possibles.

Et si l’on veut changer la carte ? Des milliers d’applications dépendent peut-être de l’ancienne. Renommer `titre` en `nom` les casserait toutes. On crée donc une nouvelle **version**, souvent visible dans l’adresse : `/v1/livres` continue de marcher, pendant que `/v2/livres` propose la nouveauté.

Une API est une **promesse**. Une fois que d’autres comptent dessus, on ne la change pas sans prévenir.

## 2.9. Essayer pour de vrai

Tu utilises des API sans le voir, mais tu peux les observer :

1. Sur un ordinateur, ouvre un site, puis fais un clic droit et choisis « Inspecter ».
2. Ouvre l’onglet « Réseau » (*Network*).
3. Recharge la page : chaque ligne est une requête.
4. Clique sur l’une d’elles pour voir sa méthode, son code et sa réponse.

:::warning
Regarde, mais ne copie rien et n’envoie jamais de capture de cette fenêtre à quelqu’un : elle peut contenir tes tokens.
:::

## 2.10. Ce qu’il faut retenir

- Une API est la **carte et le serveur** d’un restaurant : elle dit ce que l’on peut demander, et transporte les commandes.
- Une demande contient une **méthode**, une **adresse**, des **en-têtes**, et parfois un **corps**.
- La réponse contient un **code** et souvent du **JSON**.
- Côté serveur : accueil, validation, règles, base de données, puis retour.
- Un serveur ne fait **jamais confiance** à ce qu’il reçoit.
- Le réseau peut tomber en panne à tout moment, et une bonne application le prévoit.

## 2.11. Le vocabulaire de la page

| Mot                | En une phrase                                                      |
|:-------------------|:-------------------------------------------------------------------|
| **API**            | Les demandes qu’un programme accepte d’un autre                    |
| **Endpoint**       | Une adresse de l’API                                               |
| **JSON**           | Un format de texte pour échanger des données                       |
| **Pagination**     | Donner les résultats par petites pages                             |
| **Logique métier** | Les règles propres au service                                      |
| **Transaction**    | Un groupe d’actions qui réussissent toutes, ou aucune              |
| **Latence**        | Le temps entre la demande et la réponse                            |
| **Timeout**        | Le délai après lequel on arrête d’attendre                         |
| **Idempotent**     | Que l’on peut répéter sans changer le résultat                     |
| **Webhook**        | Un appel envoyé par le serveur quand un événement se produit       |

## 2.12. Quiz

1. Au restaurant, qu’est-ce qui joue le rôle de l’API ?
2. Quelle est la différence entre un site web et une API ?
3. Que fait la demande `DELETE /livres/42` ?
4. Pourquoi le serveur vérifie-t-il une demande que l’application a déjà vérifiée ?
5. Que se passe-t-il si deux personnes empruntent le même livre au même instant ?
6. Pourquoi une messagerie utilise-t-elle plutôt un WebSocket ?
7. Appuyer 5 fois sur le bouton de l’ascenseur est-il idempotent ?

### 2.12.1. Réponses

1. La carte et le serveur en salle : ce que l’on peut demander, et celui qui transporte.
2. Un site s’adresse à des humains et renvoie une page. Une API s’adresse à des programmes et renvoie des données.
3. Elle supprime le livre n° 42, si l’on en a le droit.
4. Parce que quelqu’un peut appeler l’API sans passer par l’application.
5. La transaction garantit que l’une des deux l’obtient, et que l’autre reçoit un refus.
6. Parce que la ligne reste ouverte et que le serveur peut annoncer lui-même les nouveaux messages.
7. Oui. Le résultat est le même qu’en appuyant une seule fois.

Et si des millions de Léa appuient sur le bouton en même temps ? C’est le sujet de la page [Gérer un très grand nombre de requêtes](#/docs/infrastructure-montee-en-charge).
