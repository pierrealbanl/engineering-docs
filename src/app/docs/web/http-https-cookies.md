---
title: 2. HTTP, HTTPS et les cookies
sidebar_label: 2. HTTP, HTTPS et les cookies
sidebar_position: 2
---

# HTTP, HTTPS et les cookies

Un navigateur et un serveur sont deux machines qui ne se connaissent pas, fabriquées par des gens différents, parfois à 10 000 kilomètres l’une de l’autre. Pourtant, elles se comprennent parfaitement. Cette page explique comment elles se parlent (HTTP), comment elles se parlent en secret (HTTPS), et comment elles se souviennent l’une de l’autre (les cookies).

## 2.1. Qu’est-ce qu’un protocole

> Un **protocole** est un ensemble de règles que deux machines acceptent de suivre pour se comprendre.

Tu utilises des protocoles tous les jours. Quand tu téléphones :

1. Tu composes le numéro.
2. L’autre décroche et dit « Allô ? ».
3. Tu te présentes, puis tu parles.
4. Chacun parle à son tour.
5. Vous dites « au revoir » et vous raccrochez.

Personne ne raccroche avant de dire « Allô ». Personne ne commence par « au revoir ». Ces règles ne sont écrites nulle part, mais tout le monde les suit. Entre machines, il faut tout écrire, car une machine ne devine rien.

## 2.2. HTTP, la langue du web

> **HTTP** (*HyperText Transfer Protocol*) est le protocole qu’utilisent les navigateurs et les serveurs pour échanger des pages, des images et des données.

Sa règle de base tient en une phrase : **le client demande, le serveur répond.** Toujours dans ce sens. Le serveur ne parle jamais le premier.

```mermaid
sequenceDiagram
    participant C as Navigateur
    participant S as Serveur
    C->>S: Requête : donne-moi la page des chats
    S-->>C: Réponse : 200, la voici
    C->>S: Requête : donne-moi la photo du chat
    S-->>C: Réponse : 200, la voici
```

### 2.2.1. À quoi ressemble une requête

Une requête est comme une lettre. Voici ce qui est vraiment envoyé, un peu simplifié :

```http
GET /animaux/chats HTTP/1.1
Host: www.exemple.fr
Accept-Language: fr
User-Agent: Firefox
```

| Partie                | Ce qu’elle dit                                                       |
|:----------------------|:---------------------------------------------------------------------|
| `GET`                 | La **méthode** : ce que l’on veut faire, ici « donne-moi »           |
| `/animaux/chats`      | Le **chemin** : la page demandée                                     |
| `Host`                | À quel site on s’adresse, car une machine peut en héberger plusieurs |
| `Accept-Language`     | « Je préfère le français »                                           |
| `User-Agent`          | « Je suis Firefox »                                                  |

Les trois dernières lignes sont des **en-têtes** : des informations écrites sur l’enveloppe, qui aident à traiter la lettre. Certaines requêtes ont aussi un **corps**, c’est-à-dire un contenu. Quand tu envoies un message ou une photo, il se trouve dans le corps.

### 2.2.2. Les méthodes, les verbes de HTTP

| Méthode  | Elle veut dire                 | Exemple                         |
|:---------|:-------------------------------|:--------------------------------|
| `GET`    | Donne-moi                      | Lire un article                 |
| `POST`   | Voici quelque chose de nouveau | Publier un commentaire          |
| `PUT`    | Remplace entièrement           | Réécrire une fiche complète     |
| `PATCH`  | Change juste un détail         | Corriger une faute dans son nom |
| `DELETE` | Supprime                       | Effacer une photo               |

Une règle importante : `GET` ne doit **rien modifier**. Regarder une vitrine ne change pas le magasin. Grâce à cette promesse, le navigateur peut refaire un `GET` sans danger. Pour un `POST`, il hésite, et il a raison : renvoyer deux fois « Passe ma commande » pourrait la passer deux fois.

### 2.2.3. À quoi ressemble une réponse

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 5120

<h1>Les chats</h1>
```

La réponse commence par un **code** (`200`), puis vient son enveloppe (« c’est du HTML, il pèse 5 120 octets »), une ligne vide, et enfin le contenu.

### 2.2.4. Les codes de réponse

Le premier chiffre suffit pour comprendre :

| Famille | Elle veut dire                | Exemples                                                              |
|:--------|:------------------------------|:----------------------------------------------------------------------|
| `1xx`   | Attends, je continue          | Rare, tu ne les verras presque jamais                                 |
| `2xx`   | Tout va bien                  | `200` : voici, `201` : c’est créé                                     |
| `3xx`   | C’est ailleurs                | `301` : déménagé pour toujours, `304` : ta copie est encore bonne     |
| `4xx`   | **Tu** t’es trompé            | `404` : introuvable, `403` : interdit, `429` : tu demandes trop vite  |
| `5xx`   | **Je** me suis trompé         | `500` : j’ai planté, `503` : je suis débordé                          |

Le code `304` est malin. Le navigateur demande : « J’ai déjà ce logo, il a changé ? » Le serveur répond : « Non, garde le tien. » Rien n’est renvoyé, tout le monde gagne du temps.

:::tip
Il existe un code `418`, « Je suis une théière ». C’était un poisson d’avril de 1998, et des développeurs le conservent avec affection.
:::

### 2.2.5. HTTP n’a pas de mémoire

Voici la particularité la plus importante de toute cette page : **HTTP oublie tout.** Chaque requête est traitée comme si le serveur te voyait pour la première fois.

Imagine un vendeur qui perd la mémoire dès que tu tournes la tête. Tu lui dis « je voudrais ce ballon », il te le montre. Tu dis « je le prends », et il répond « bonjour, prendre quoi ? ».

On dit que HTTP est **sans état** (*stateless*). Cela semble idiot, mais c’est voulu : un serveur qui ne retient rien est simple, et n’importe quel autre serveur peut prendre sa place. En revanche, il faut une solution pour les paniers et les connexions. Cette solution, ce sont les cookies, dans la section 2.5.

### 2.2.6. Les versions de HTTP

| Version      | Année | L’idée                                                                                   |
|:-------------|:------|:-----------------------------------------------------------------------------------------|
| **HTTP/1.1** | 1997  | Une seule caisse par file : chaque client attend que le précédent ait fini                |
| **HTTP/2**   | 2015  | Une seule route, mais beaucoup de colis y circulent en même temps                        |
| **HTTP/3**   | 2022  | Même idée, sur une route où un colis perdu ne bloque plus les autres                     |

HTTP/3 n’utilise plus TCP, mais un système plus récent, **QUIC**. Avec TCP, si un paquet se perd, *tout* attend qu’il revienne. Avec QUIC, seul le fichier concerné attend. La différence se sent surtout avec un mauvais réseau, dans un train par exemple.

La bonne nouvelle : le sens des messages reste le même. `GET`, `200` et `404` veulent dire la même chose dans toutes les versions. Ton navigateur et le serveur choisissent la meilleure version que les deux connaissent.

## 2.3. Le problème de HTTP : tout le monde peut lire

Avec HTTP seul, les messages voyagent en clair. C’est une **carte postale** : le facteur, le centre de tri et le voisin qui la trouve peuvent la lire.

Or, entre toi et un site, tes données traversent beaucoup de machines : la box de la maison, l’opérateur, des dizaines de relais. Dans un café, elles passent aussi par le Wi-Fi du café. Trois dangers existent :

| Danger               | Ce qui peut arriver                                                          |
|:---------------------|:-----------------------------------------------------------------------------|
| **On t’écoute**      | Quelqu’un lit ton mot de passe au passage                                    |
| **On modifie**       | Quelqu’un change le contenu en route, par exemple un numéro de compte        |
| **On se fait passer pour un autre** | Tu crois parler à ta banque, mais c’est un imposteur          |

## 2.4. HTTPS, la version protégée

> **HTTPS**, c’est HTTP à l’intérieur d’un tunnel protégé. Le « S » veut dire *Secure*, sécurisé.

Les messages ne changent pas : toujours des `GET` et des `200`. Seulement, ils voyagent dans une enveloppe que personne ne peut ouvrir. Le tunnel est construit par un protocole nommé **TLS**. Tu verras aussi le nom **SSL** : c’est son ancêtre, abandonné, mais beaucoup de gens disent encore SSL par habitude.

HTTPS répond aux trois dangers :

| Danger         | Protection           | Comment                                                 |
|:---------------|:---------------------|:--------------------------------------------------------|
| On t’écoute    | **Confidentialité**  | Le message est chiffré                                  |
| On modifie     | **Intégrité**        | Toute modification se remarque, et le message est rejeté |
| Un imposteur   | **Authentification** | Le site prouve son nom avec un certificat               |

### 2.4.1. Le chiffrement avec une seule clé

**Chiffrer**, c’est transformer un message pour qu’il soit illisible sans la clé. Un exemple très ancien consiste à décaler chaque lettre de 3 rangs dans l’alphabet : `CHAT` devient `FKDW`. Qui connaît la règle « recule de 3 » peut tout relire.

C’est du chiffrement **symétrique** : la même clé ferme et ouvre. Les vrais systèmes, comme **AES**, sont immensément plus solides, et très rapides. Il reste un gros souci : comment donner la clé à l’autre, si quelqu’un écoute ?

### 2.4.2. Le chiffrement avec deux clés

La solution, trouvée dans les années 1970, est très élégante. Chacun possède **deux** clés qui vont ensemble :

- une **clé publique**, que l’on donne à tout le monde ;
- une **clé privée**, que l’on ne montre jamais.

Imagine que tu distribues des cadenas ouverts à tous tes amis, en gardant la seule clé qui les ouvre. N’importe qui peut mettre une lettre dans une boîte et fermer ton cadenas. Une fois fermé, même la personne qui l’a fermé ne peut plus l’ouvrir. Toi seul le peux.

C’est du chiffrement **asymétrique**. Il est génial, mais lent. HTTPS combine donc les deux : la méthode à deux clés sert au début, pour se mettre d’accord sur une clé secrète commune, puis la méthode rapide à une seule clé protège toute la conversation.

### 2.4.3. Se mettre d’accord en public sur un secret

Comment deux personnes peuvent-elles fabriquer un secret commun pendant qu’on les écoute ? Avec de la peinture :

1. Alice et Bob choisissent ensemble une couleur, le **jaune**. Tout le monde les entend.
2. Chacun choisit une couleur **secrète** et la mélange au jaune.
3. Ils échangent leurs mélanges. L’espion les voit passer.
4. Chacun ajoute sa couleur secrète au mélange reçu.
5. Les deux obtiennent **exactement la même couleur finale**.

L’espion a vu le jaune et les deux mélanges, mais il ne sait pas « démélanger » la peinture. En informatique, les couleurs sont de très grands nombres, et le mélange est un calcul facile à faire mais pratiquement impossible à défaire. Cette méthode s’appelle l’échange de **Diffie-Hellman**.

### 2.4.4. La poignée de main TLS

Tout cela se passe au début de la connexion, en quelques dizaines de millisecondes :

```mermaid
sequenceDiagram
    participant C as Navigateur
    participant S as Serveur
    C->>S: Bonjour, voici les codes que je connais et mon mélange
    S-->>C: Bonjour, utilisons celui-ci, voici mon mélange
    S-->>C: Voici mon certificat et ma signature
    Note over C: Vérifie le certificat
    Note over C,S: Les deux ont fabriqué la même clé secrète
    C->>S: Requête HTTP, chiffrée
    S-->>C: Réponse HTTP, chiffrée
```

### 2.4.5. Le certificat, la carte d’identité du site

Un tunnel secret ne sert à rien si l’on est en train de parler à un voleur. Il faut savoir *qui* se trouve à l’autre bout.

> Un **certificat** est un document numérique qui dit : « cette clé publique appartient bien au site `exemple.fr` ». Il est signé par une **autorité de certification**.

Le fonctionnement est celui d’une carte d’identité. Pourquoi y croit-on ? Parce qu’elle est délivrée par l’État, et difficile à imiter. Ici, le rôle de l’État est joué par des autorités de certification, et la liste de celles en qui l’on a confiance est déjà enregistrée dans ton navigateur ou ton appareil.

Le navigateur vérifie trois choses : le certificat est-il signé par une autorité connue ? Le nom correspond-il au site visité ? Est-il encore valable, car il a une date de fin ? Si une réponse est non, il affiche un grand avertissement.

### 2.4.6. Ce que HTTPS ne fait pas

:::danger
**HTTPS ne veut pas dire « site honnête ».** Il garantit que personne n’écoute entre toi et le site, et que le site possède bien le nom affiché. Un escroc peut obtenir gratuitement un vrai certificat pour `ma-banque-securite.exemple`. Tu lui parleras alors en toute confidentialité… mais tu parleras à un escroc. Regarde toujours le **nom** du site.
:::

HTTPS ne cache pas non plus *tout*. Ton opérateur ne voit ni les pages que tu lis ni ce que tu écris, mais il peut généralement savoir à quel site tu te connectes. L’enveloppe est fermée, mais l’adresse est écrite dessus.

### 2.4.7. HTTP et HTTPS côte à côte

|                              | HTTP                       | HTTPS                             |
|:-----------------------------|:---------------------------|:----------------------------------|
| Image                        | Carte postale              | Lettre dans un coffre             |
| Peut-on lire au passage ?    | Oui                        | Non                               |
| Peut-on modifier au passage ? | Oui, sans que tu le voies | Non, cela se remarque             |
| Le site prouve-t-il son nom ? | Non                       | Oui, avec un certificat           |
| Port habituel                | 80                         | 443                               |
| Dans le navigateur           | Affiché « Non sécurisé »   | Normal                            |

Un **port** est comme un numéro de porte dans un immeuble. L’adresse IP mène à la bonne machine, le port mène au bon programme sur cette machine.

Aujourd’hui, presque tout le web utilise HTTPS. Les certificats sont gratuits grâce à des organisations comme **Let’s Encrypt**, et le chiffrement ne ralentit presque plus rien.

## 2.5. Les cookies, la mémoire du web

Rappelle-toi le vendeur qui oublie tout. Voici l’astuce : à ta première visite, il te donne un **ticket numéroté** et écrit dans son cahier « n° 583 : veut un ballon ». À chaque fois que tu reviens, tu montres ton ticket. Il ne se souvient toujours pas de toi, mais il retrouve la page 583.

> Un **cookie** est un petit texte qu’un site demande à ton navigateur de garder, et que ton navigateur lui renvoie à chaque nouvelle requête.

Un cookie n’est **pas un programme**. Il ne peut pas s’exécuter, ni contenir de virus. C’est une étiquette de quelques milliers de caractères au maximum, avec un nom et une valeur.

### 2.5.1. Le voyage d’un cookie

```mermaid
sequenceDiagram
    participant C as Navigateur
    participant S as Serveur
    C->>S: Voici mon identifiant et mon mot de passe
    S-->>C: 200, garde ce cookie : session=583
    Note over C: Range le cookie
    C->>S: Montre-moi mon panier, cookie : session=583
    Note over S: 583, c’est Léa
    S-->>C: 200, voici ton panier, Léa
```

Le serveur donne le cookie une seule fois, avec un en-tête nommé `Set-Cookie`. Ensuite, le navigateur le renvoie **tout seul**, à chaque requête vers ce site, sans que personne n’ait rien à faire.

### 2.5.2. À quoi servent les cookies

| Usage                | Exemple                                             | Le site marche-t-il sans ? |
|:---------------------|:----------------------------------------------------|:---------------------------|
| **Rester connecté**  | Ne pas retaper son mot de passe à chaque page       | Non                        |
| **Garder un panier** | Retrouver ses articles                              | Non                        |
| **Se souvenir d’un choix** | Langue, mode sombre                           | Oui, en moins pratique     |
| **Mesurer**          | Compter les visiteurs                               | Oui                        |
| **Faire de la publicité** | Suivre ce que tu regardes d’un site à l’autre  | Oui                        |

### 2.5.3. La durée de vie d’un cookie

- Un **cookie de session** n’a pas de date de fin. Il est prévu pour disparaître quand tu fermes le navigateur, même si certains navigateurs le conservent quand ils rouvrent tes onglets.
- Un **cookie persistant** porte une date d’expiration. C’est lui qui te garde connecté après un redémarrage.

### 2.5.4. Les protections d’un cookie

Le cookie de connexion est précieux : **qui possède le ticket 583 est Léa**, aux yeux du serveur. Si on te le vole, le voleur n’a même pas besoin de ton mot de passe. Le site peut donc ajouter des consignes :

| Consigne   | Ce qu’elle dit au navigateur                                       | Ce qu’elle évite                                      |
|:-----------|:-------------------------------------------------------------------|:------------------------------------------------------|
| `Secure`   | « Ne l’envoie qu’en HTTPS »                                        | Qu’il soit lu au passage                              |
| `HttpOnly` | « Ne le montre pas au JavaScript de la page »                      | Qu’un programme malveillant glissé dans la page le vole |
| `SameSite` | « Ne l’envoie pas quand la demande vient d’un autre site »         | Qu’un autre site agisse en ton nom                    |
| `Domain`, `Path` | « Il n’est valable que pour cette partie du site »           | Qu’il soit envoyé là où il n’a rien à faire           |
| `Max-Age`  | « Jette-le après ce délai »                                        | Qu’il reste valable pour toujours                     |

:::info
Le danger que `SameSite` limite porte un nom : **CSRF**. Imagine que tu sois connecté à ta banque. Tu ouvres un autre site, piégé, qui demande en douce à ton navigateur d’envoyer « fais un virement » à la banque. Comme le navigateur joint les cookies tout seul, la banque pourrait croire que la demande vient de toi.
:::

### 2.5.5. Les cookies tiers et le pistage

Un cookie est **interne** (*first-party*) quand il vient du site affiché dans la barre d’adresse. Il est **tiers** (*third-party*) quand il vient d’un autre.

Comment un autre site peut-il s’inviter ? Une page contient souvent des morceaux venus d’ailleurs : une vidéo, un bouton de partage, une publicité. Chacun est demandé à *son* propre serveur, qui peut alors déposer un cookie.

Suis bien ce scénario :

1. Tu visites un site de chaussures. Il contient une publicité de l’entreprise PubCorp, qui te donne le ticket `visiteur=77`.
2. Tu visites un site de recettes. Il contient aussi une publicité de PubCorp. Ton navigateur renvoie `visiteur=77`.
3. PubCorp sait maintenant que la même personne aime les chaussures et les recettes.

Répète cela sur des milliers de sites, et PubCorp obtient un portrait assez précis, même sans connaître ton nom. C’est pour cela qu’une paire de chaussures te « suit » d’un site à l’autre.

Les navigateurs ont réagi différemment : Safari bloque les cookies tiers par défaut, et Firefox les enferme site par site, pour qu’ils ne puissent plus faire le lien. Google avait annoncé leur disparition dans Chrome, puis y a renoncé en 2025 : c’est donc à l’utilisateur de régler ses préférences.

### 2.5.6. Pourquoi tous ces bandeaux

En Europe, la loi dit qu’un site doit **demander ton accord** avant de déposer des cookies qui ne sont pas indispensables, comme ceux de la publicité. Les cookies strictement nécessaires, comme celui du panier, n’ont pas besoin d’accord. En France, c’est la **CNIL** qui veille au respect de ces règles.

Tu as le droit de refuser, et refuser doit être **aussi simple** qu’accepter. Le site doit continuer à fonctionner pour l’essentiel.

### 2.5.7. Supprimer ses cookies

Tu peux effacer les cookies dans les réglages du navigateur. Résultat : tous les vendeurs oublient tes tickets. Tu seras déconnecté de partout et certaines préférences disparaîtront, mais rien ne sera cassé. Ton compte et tes données se trouvent sur le serveur, pas dans le cookie.

### 2.5.8. Les cousins du cookie

Le navigateur propose d’autres tiroirs pour ranger des données :

| Tiroir             | Taille              | Envoyé tout seul au serveur ? | Pour quoi faire                    |
|:-------------------|:--------------------|:------------------------------|:-----------------------------------|
| **Cookie**         | Environ 4 Ko        | Oui                           | Reconnaître un visiteur            |
| **localStorage**   | Environ 5 Mo        | Non                           | Retenir une préférence             |
| **sessionStorage** | Environ 5 Mo        | Non                           | Retenir le temps d’un onglet       |
| **IndexedDB**      | Beaucoup plus       | Non                           | Faire marcher un site hors connexion |

## 2.6. Tout mettre ensemble

Tu te connectes à un site de jeux. Voici l’histoire complète :

1. Ton navigateur trouve la machine grâce au DNS.
2. Il ouvre un tunnel **TLS** et vérifie le certificat.
3. Il envoie une requête **HTTP** `POST` avec ton identifiant et ton mot de passe, chiffrée par le tunnel.
4. Le serveur vérifie, répond `200` et donne un **cookie**.
5. Tu cliques sur « Mes scores ». Le navigateur envoie un `GET`, et joint le cookie tout seul.
6. Le serveur lit le cookie, te reconnaît et renvoie *tes* scores.

## 2.7. Ce qu’il faut retenir

- **HTTP** est une langue : le client demande, le serveur répond, avec un code qui résume le résultat.
- HTTP **oublie tout** entre deux requêtes.
- **HTTPS** est HTTP dans un tunnel : on ne peut ni lire, ni modifier, ni se faire passer pour le site.
- HTTPS ne garantit **pas** que le site est honnête.
- Un **cookie** est un ticket gardé par ton navigateur, qui permet au site de te reconnaître.
- Les cookies tiers permettent de te suivre d’un site à l’autre, et tu peux les refuser.

## 2.8. Le vocabulaire de la page

| Mot              | En une phrase                                                     |
|:-----------------|:------------------------------------------------------------------|
| **Protocole**    | Des règles communes pour se comprendre                            |
| **Requête**      | Le message du client                                              |
| **Réponse**      | Le message du serveur                                             |
| **En-tête**      | Une information écrite sur l’enveloppe du message                 |
| **Chiffrer**     | Rendre illisible sans la clé                                      |
| **TLS**          | Le protocole qui construit le tunnel de HTTPS                     |
| **Certificat**   | La carte d’identité d’un site                                     |
| **Cookie**       | Un petit texte que le navigateur garde et renvoie au site         |
| **Session**      | Le temps pendant lequel un site te reconnaît                      |

## 2.9. Quiz

1. Qui parle en premier, le client ou le serveur ?
2. Que veut dire un code qui commence par 5 ?
3. Pourquoi HTTP a-t-il besoin des cookies ?
4. Un site en HTTPS est-il forcément honnête ?
5. Pourquoi HTTPS utilise-t-il deux sortes de chiffrement ?
6. Un cookie peut-il contenir un virus ?
7. Que risques-tu si l’on te vole ton cookie de connexion ?

### 2.9.1. Réponses

1. Le client, toujours. Le serveur ne fait que répondre.
2. Que le serveur a eu un problème. Un code qui commence par 4 signale plutôt un problème dans la demande.
3. Parce qu’il ne retient rien d’une requête à l’autre. Le cookie permet de reconnaître le visiteur.
4. Non. HTTPS protège le trajet et prouve le nom du site, pas les intentions de son propriétaire.
5. Celui à deux clés permet de se mettre d’accord sur un secret, mais il est lent. Celui à une clé est rapide, et protège le reste.
6. Non, c’est un simple texte, qui ne s’exécute pas.
7. Le voleur peut se faire passer pour toi sur ce site, sans connaître ton mot de passe.

Page suivante : [Les tokens](#/docs/web-tokens).
