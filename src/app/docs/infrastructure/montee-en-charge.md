---
title: 1. Gérer un très grand nombre de requêtes
sidebar_label: 1. Gérer un très grand nombre de requêtes
sidebar_position: 1
---

# Gérer un très grand nombre de requêtes

Un matin, les places d’un concert très attendu sont mises en vente. À 10 h 00, 500 000 personnes cliquent en même temps. Certains sites s’écroulent, d’autres tiennent. La différence n’est pas de la chance : c’est de l’organisation.

Cette page explique comment un service supporte la foule, et comment on protège sa pièce la plus fragile : la **base de données**.

## 1.1. Le problème

### 1.1.1. La boulangerie du village

Une boulangerie a une vendeuse, qui sert un client par minute. Tant qu’il arrive un client par minute ou moins, tout va bien.

Un jour, il en arrive **deux** par minute. Chaque minute, la file s’allonge d’une personne. Au bout d’une heure, 60 personnes attendent. Au bout de deux heures, 120. La vendeuse travaille toujours aussi vite, mais la situation empire sans cesse.

C’est exactement ce qui arrive à un serveur. Tant qu’il va plus vite que les demandes, l’attente est presque nulle. Dès qu’il est dépassé, **l’attente explose**.

### 1.1.2. Mesurer la foule

| Mot          | Ce qu’il mesure                              | À la boulangerie                   |
|:-------------|:---------------------------------------------|:-----------------------------------|
| **Débit**    | Le nombre de requêtes traitées par seconde   | Le nombre de clients par minute    |
| **Latence**  | Le temps d’attente pour une requête          | Le temps entre l’entrée et le pain |
| **Charge**   | Le travail demandé à un moment donné         | Le monde dans la boutique          |
| **Pic**      | Un moment où la charge est très forte        | Le dimanche matin                  |

### 1.1.3. Pourquoi la base de données souffre la première

> Une **base de données** est un programme spécialisé qui conserve des informations, les range, et les retrouve quand on les demande.

Voici un service classique :

```mermaid
flowchart LR
    U["Visiteurs"] --> S["Serveur"]
    S --> B["Base de données"]
```

On peut facilement ajouter des serveurs, car ils sont interchangeables : ils ne retiennent rien. La base de données, elle, **contient la vérité** : qui a payé, combien de places il reste. En faire deux copies pose tout de suite une question difficile : que faire si elles ne disent pas la même chose ?

De plus, elle doit écrire sur un disque pour ne rien perdre en cas de panne de courant, et un disque est bien plus lent que la mémoire.

Tout le jeu consiste donc à **déranger la base de données le moins possible**, et à bien la questionner quand il le faut.

## 1.2. Grandir : deux directions

| | Vers le haut (*verticale*) | Sur les côtés (*horizontale*) |
|:--|:--|:--|
| L’idée | Une machine plus puissante | Plus de machines |
| À la boulangerie | Une vendeuse championne du monde | Dix vendeuses |
| Avantage | Très simple, rien à changer | Presque pas de limite, et une panne ne bloque pas tout |
| Limite | Il existe une machine maximale, et elle coûte très cher | Il faut répartir le travail |

On commence souvent par la première solution, parce qu’elle est simple. Un jour, elle ne suffit plus, et l’on ajoute des machines. Surgit alors la question : **qui décide où va chaque client ?**

## 1.3. Le répartiteur de charge

> Un **répartiteur de charge** (*load balancer*) reçoit toutes les requêtes et les distribue entre plusieurs serveurs.

C’est la personne à l’entrée d’un grand magasin qui dit : « Caisse 4, s’il vous plaît. Vous, caisse 7. »

```mermaid
flowchart TD
    U1["Visiteur 1"] --> L["Répartiteur de charge"]
    U2["Visiteur 2"] --> L
    U3["Visiteur 3"] --> L
    L --> S1["Serveur A"]
    L --> S2["Serveur B"]
    L --> S3["Serveur C"]
    S1 --> B["Base de données"]
    S2 --> B
    S3 --> B
```

Le visiteur ne voit qu’une seule adresse. Il ne sait pas qu’il y a 3 serveurs derrière, ou 3 000.

### 1.3.1. Comment choisit-il

| Méthode                       | La règle                                          | Quand elle convient                               |
|:------------------------------|:--------------------------------------------------|:--------------------------------------------------|
| **Chacun son tour** (*round robin*) | A, B, C, A, B, C…                           | Demandes et serveurs qui se ressemblent           |
| **Pondérée**                  | A reçoit deux fois plus, car il est plus puissant | Serveurs différents                               |
| **Le moins occupé** (*least connections*) | Celui qui a le moins de connexions en cours | Certaines demandes durent longtemps       |
| **Selon le visiteur**         | Le même visiteur va toujours au même serveur      | Le serveur garde quelque chose sur lui            |

« Chacun son tour » semble juste, mais imagine qu’un client sur trois ait un chariot énorme et tombe toujours sur la caisse C. Dans ce cas, « le moins occupé » est bien meilleur.

### 1.3.2. Vérifier la santé des serveurs

Toutes les quelques secondes, le répartiteur demande à chaque serveur : « Ça va ? » C’est le **contrôle de santé** (*health check*).

Si le serveur B ne répond plus, le répartiteur arrête de lui envoyer du monde. Les visiteurs suivants vont chez A et C, sans rien remarquer. Quand B va mieux, il reprend sa place.

C’est un avantage immense : on ne gagne pas seulement en *vitesse*, mais aussi en **solidité**. On peut même mettre à jour les serveurs un par un, en plein jour, sans rien fermer.

### 1.3.3. Le piège de la mémoire

Léa remplit son panier sur le serveur A. Sa requête suivante arrive chez B, qui ne connaît pas son panier. Il a disparu !

Deux solutions existent :

- **Toujours renvoyer Léa chez A.** C’est simple, mais si A tombe en panne, le panier est perdu.
- **Ne rien garder dans les serveurs**, et ranger le panier dans un endroit commun à tous. C’est la meilleure solution.

On retrouve l’idée de [HTTP, qui oublie tout](#/docs/web-http-https-cookies) : des serveurs **sans mémoire** sont interchangeables, donc faciles à multiplier.

### 1.3.4. Et si le répartiteur tombe en panne

Bonne question ! S’il est seul, tout s’arrête avec lui. On parle de **point de défaillance unique**. On en installe donc au moins deux : si le premier disparaît, le second prend le relais.

:::info
Un répartiteur peut travailler à deux niveaux. Au niveau du réseau (**couche 4**), il regarde seulement l’adresse sur l’enveloppe : c’est très rapide. Au niveau de HTTP (**couche 7**), il lit la demande et peut décider « les images vont ici, les paiements vont là ». C’est plus intelligent, mais cela demande plus de travail.
:::

## 1.4. Le cache

Nos 10 serveurs travaillent bien, mais ils posent tous leurs questions à **la même base de données**. On a déplacé l’embouteillage. Il faut maintenant poser moins de questions.

> Un **cache** est une copie temporaire d’une réponse, gardée dans un endroit rapide d’accès, pour ne pas la recalculer ou la redemander.

### 1.4.1. La bibliothécaire maligne

Une bibliothécaire doit descendre à la cave pour chercher chaque livre : 5 minutes. Un matin, 30 élèves demandent le même livre. Si elle descend 30 fois, cela fait 2 heures et demie.

Elle le garde donc sur son bureau. Première demande : 5 minutes. Les 29 suivantes : 2 secondes chacune.

Le bureau est le cache. La cave est la base de données.

### 1.4.2. Comment cela se passe

```mermaid
flowchart TD
    A["Requête : la fiche du livre 42"] --> B{"Déjà dans le cache ?"}
    B -- "Oui : hit" --> C["Répondre tout de suite"]
    B -- "Non : miss" --> D["Demander à la base de données"]
    D --> E["Garder une copie dans le cache"]
    E --> C
```

| Mot              | Ce qu’il veut dire                              |
|:-----------------|:------------------------------------------------|
| **Hit**          | La réponse était dans le cache                  |
| **Miss**         | Elle n’y était pas, il faut aller la chercher   |
| **Taux de hit**  | La part des demandes servies par le cache       |

Prenons 10 000 demandes par seconde. Avec un taux de hit de 95 %, la base n’en reçoit plus que **500**. Elle travaille 20 fois moins, sans que l’on ait changé la base.

### 1.4.3. Les différents étages de cache

Une réponse peut être gardée à plusieurs endroits, du plus proche au plus lointain :

| Étage                    | Où il se trouve                                     | Ce qu’il garde bien                       |
|:-------------------------|:----------------------------------------------------|:------------------------------------------|
| **Navigateur**           | Sur ton appareil                                    | Images, styles, logo                      |
| **CDN**                  | Sur des machines réparties dans le monde            | Images, vidéos, pages identiques pour tous |
| **Cache partagé**        | À côté des serveurs, en mémoire. **Redis** est l’outil le plus connu | Résultats souvent demandés, sessions |
| **Base de données**      | Dans sa propre mémoire                              | Les données consultées récemment          |

> Un **CDN** (*Content Delivery Network*) est un réseau de machines placées un peu partout dans le monde, qui gardent des copies des fichiers près des visiteurs.

Au lieu d’importer chaque baguette de Paris, on ouvre des dépôts de pain dans chaque ville. Un visiteur de Tokyo reçoit l’image depuis Tokyo.

Pourquoi un cache comme Redis est-il si rapide ? Parce qu’il garde tout en **mémoire vive**, et non sur un disque. En contrepartie, cette mémoire est plus chère et plus petite. On n’y met donc que ce qui sert souvent.

### 1.4.4. Le grand problème : la copie périmée

La bibliothécaire a gardé un livre sur son bureau. Pendant ce temps, une nouvelle édition arrive à la cave. Elle distribue toujours l’ancienne.

C’est le défaut de tout cache : **il peut mentir**. Plusieurs stratégies existent :

| Stratégie                     | Comment                                                | Le revers                                      |
|:------------------------------|:-------------------------------------------------------|:-----------------------------------------------|
| **Une date limite** (*TTL*)   | « Cette copie est valable 60 secondes »                | La réponse peut être vieille de 60 secondes    |
| **Effacer au changement**     | Dès que la donnée change, on jette la copie            | Il ne faut oublier aucun endroit               |
| **Écrire aux deux endroits**  | On met à jour la base *et* le cache                    | Plus lent, et délicat si l’une des deux échoue |

:::info
Une phrase est très connue des développeurs : « Il n’y a que deux choses difficiles en informatique : invalider un cache et nommer les choses. » *Invalider*, c’est décider qu’une copie n’est plus bonne.
:::

Le bon réglage dépend de la question. Le nombre de vues d’une vidéo peut avoir une minute de retard, cela ne gêne personne. Le solde d’un compte en banque, au moment de payer, ne le peut pas.

### 1.4.5. Quand le bureau est plein

La place est limitée. Pour ajouter un livre, il faut en retirer un, mais lequel ? La règle la plus courante s’appelle **LRU** (*Least Recently Used*) : on retire celui qui n’a pas servi **depuis le plus longtemps**. C’est ce que tu fais avec les vêtements au fond de l’armoire.

### 1.4.6. La ruée

La fiche d’un artiste célèbre est dans le cache. Elle expire à 10 h 00 min 00 s. À cet instant, 5 000 personnes la demandent. Aucune ne la trouve, et les 5 000 questions partent *ensemble* vers la base de données, qui s’effondre. Ce phénomène s’appelle la **ruée vers le cache** (*cache stampede*).

Les solutions sont simples à comprendre :

- **Un seul y va.** Le premier part chercher la réponse, les autres attendent son retour.
- **Renouveler avant la fin.** On prépare la nouvelle copie avant que l’ancienne n’expire.
- **Décaler les dates.** On ajoute un peu de hasard, pour que toutes les copies n’expirent pas ensemble.

## 1.5. Mieux interroger la base de données

Le cache évite des questions. Mais celles qui restent doivent être bien posées.

### 1.5.1. Les index

Cherche le mot « volcan » dans un livre de 1 000 pages. Sans aide, tu lis tout. Avec l’**index** à la fin du livre, tu trouves « volcan : page 412 » en quelques secondes.

Une base de données fait pareil. Sans index, elle parcourt toutes les lignes, une par une. Avec un index, bien rangé, elle élimine à chaque étape une grande partie des possibilités :

| Nombre de lignes | Sans index, au pire | Avec un index, environ |
|-----------------:|--------------------:|-----------------------:|
|            1 000 |     1 000 lectures |            10 étapes |
|        1 000 000 | 1 000 000 lectures |            20 étapes |
|    1 000 000 000 | 1 milliard de lectures |        30 étapes |

(Ces étapes correspondent à une recherche qui coupe le problème en deux à chaque fois. Les vraies bases font encore mieux.)

Alors, pourquoi ne pas tout indexer ? Parce qu’un index doit être **mis à jour à chaque écriture**, et qu’il prend de la place. Un livre avec 40 index différents serait très long à corriger. On n’indexe que ce que l’on cherche souvent.

**C’est presque toujours la première chose à vérifier.** Une question sans index peut devenir mille fois plus rapide grâce à un seul ajout.

### 1.5.2. Le piège des mille petites questions

Tu veux 100 livres avec le nom de leurs auteurs. Un programme mal écrit demande :

1. « Donne-moi les 100 livres. »
2. « Qui a écrit le livre 1 ? »
3. « Qui a écrit le livre 2 ? »
4. … et ainsi de suite, 100 fois.

Cela fait **101 questions**. C’est comme aller 101 fois au supermarché, en rapportant un seul article à chaque voyage. Une bonne demande dit : « Donne-moi les 100 livres *avec leurs auteurs* », en une fois. Ce problème très courant s’appelle le **N+1**.

### 1.5.3. Ne demander que le nécessaire

Demander 1 million de lignes pour en afficher 20 est un gâchis. On utilise la **pagination**, vue dans la page sur [les API](#/docs/serveurs-api), et l’on ne demande que les colonnes utiles.

### 1.5.4. Partager les lignes téléphoniques

Ouvrir une connexion à la base prend du temps, et la base n’en accepte qu’un nombre limité. Au lieu d’en ouvrir une pour chaque question, on en garde quelques-unes ouvertes, que l’on se prête : c’est le **pool de connexions**.

Pense aux chaussures d’un bowling. On ne fabrique pas une paire par client : on emprunte, on joue, on rend.

## 1.6. Agrandir la base de données

Quand tout cela ne suffit plus, on s’attaque à la base elle-même.

### 1.6.1. Des copies pour lire : la réplication

Sur beaucoup de services, on **lit** bien plus que l’on n’**écrit**. Pour une vidéo publiée une fois, il y a des millions de vues. On crée donc des copies :

```mermaid
flowchart TD
    S["Serveurs"] -- "écritures" --> P["Base principale"]
    P -- "recopie" --> R1["Copie 1"]
    P -- "recopie" --> R2["Copie 2"]
    S -- "lectures" --> R1
    S -- "lectures" --> R2
```

- La base **principale** reçoit toutes les modifications.
- Les **copies** répondent aux lectures.
- Si la principale tombe en panne, une copie peut prendre sa place.

Il y a un défaut : recopier prend un petit instant. Tu publies un commentaire, tu recharges la page… et il n’y est pas ! Tu as lu une copie qui ne l’avait pas encore reçu. C’est le **retard de réplication**. Une solution : pendant quelques secondes, on montre à l’auteur ce que dit la base principale.

### 1.6.2. Découper les données : le sharding

Les copies n’aident pas pour les **écritures**, qui passent toutes par la base principale. Si elle est débordée, il faut **découper**.

Une encyclopédie trop grosse pour un seul volume est séparée : A à F, G à M, et ainsi de suite. Chaque volume est un **shard** (*fragment*). Les utilisateurs 1 à 1 million sont dans la première base, les suivants dans la deuxième.

C’est puissant, mais cela complique tout :

- Une question qui concerne tout le monde doit interroger toutes les bases.
- Si l’on découpe mal, une base reçoit tout le travail et les autres dorment.
- Changer le découpage plus tard est long et délicat.

On le fait donc **en dernier**, quand rien d’autre ne suffit.

## 1.7. Lisser les pics

### 1.7.1. La file d’attente

Tout n’a pas besoin d’être fait *tout de suite*. Quand tu commandes un livre, la commande doit être enregistrée immédiatement, mais l’e-mail de confirmation peut partir 10 secondes plus tard.

On dépose donc ces tâches dans une **file d’attente** (*queue*), et des programmes les traitent à leur rythme :

```mermaid
flowchart LR
    A["Serveur"] -- "dépose une tâche" --> Q["File d’attente"]
    Q --> W1["Travailleur 1"]
    Q --> W2["Travailleur 2"]
```

C’est la rangée de tickets en cuisine. Même si 50 commandes arrivent d’un coup, le cuisinier ne panique pas : il prend le ticket suivant. Le pic devient une file, et rien n’est perdu.

### 1.7.2. Limiter le rythme

Pour éviter qu’un seul visiteur, ou un robot, prenne toute la place, on fixe une limite : « 100 demandes par minute et par personne ». Au-delà, l’API répond `429`, « trop de demandes ». C’est le ***rate limiting***.

### 1.7.3. Ajuster le nombre de serveurs

Un magasin ouvre plus de caisses le samedi. Avec la **mise à l’échelle automatique** (*autoscaling*), le nombre de serveurs augmente quand la charge monte et diminue la nuit. On ne paie que ce qu’il faut. [Kubernetes](#/docs/infrastructure-docker-kubernetes) sait très bien le faire.

### 1.7.4. Savoir dire non proprement

Quand tout est saturé, mieux vaut bien servir 90 % des gens que mal servir tout le monde. On peut :

- faire patienter dans une **salle d’attente** virtuelle, comme pour les concerts ;
- **désactiver** ce qui est secondaire, par exemple les recommandations, pour sauver le paiement ;
- **arrêter d’appeler** un service en panne pendant un moment, au lieu d’attendre sa réponse à chaque fois. On appelle cela un **disjoncteur**, comme celui de ton tableau électrique.

## 1.8. L’architecture complète

Voici tout ce que l’on a vu, réuni :

```mermaid
flowchart TD
    U["Visiteurs"] -- "images, vidéos" --> C["CDN"]
    U -- "tout le reste" --> L["Répartiteurs de charge"]
    L --> S["Serveurs 1, 2, 3…"]
    S -- "1. d’abord ici" --> R["Cache partagé : Redis"]
    S -- "2. sinon, lire ici" --> Q["Copies de lecture"]
    S -- "écrire ici" --> P["Base principale"]
    P -- "recopie" --> Q
    S -- "à faire plus tard" --> F["File d’attente"]
    F --> W["Travailleurs"]
```

Chaque étage arrête une partie de la foule. Suivons **100 000 requêtes** arrivées dans la même seconde, avec des chiffres choisis pour l’exemple :

| Étage                          | Combien il en arrête | Combien continuent |
|:-------------------------------|---------------------:|-------------------:|
| CDN : images, styles, vidéos   |               80 000 |             20 000 |
| Cache partagé                  |               18 000 |              2 000 |
| Copies de lecture              |                1 800 |                200 |
| Base principale : écritures    |                  200 |                  0 |

La base principale, si fragile, ne reçoit que **200** requêtes sur 100 000. Voilà comment un site tient debout.

## 1.9. Dans quel ordre s’y prendre

:::tip
La première règle est de **mesurer avant de changer**. Sans mesure, on répare souvent ce qui n’était pas cassé. Un médecin prend la température avant de donner un médicament.
:::

1. **Mesurer** : quelle question est lente, et pourquoi ?
2. **Corriger les questions** : index manquants, N+1, trop de données.
3. **Ajouter du cache** pour ce qui est lu souvent et change peu.
4. **Prendre une machine plus puissante**, si c’est simple.
5. **Multiplier les serveurs** derrière un répartiteur.
6. **Ajouter des copies** de la base pour la lecture.
7. **Découper la base**, seulement si l’on n’a plus le choix.

Chaque étape ajoute de la complexité. Un petit site avec quelques centaines de visiteurs n’a besoin que des deux premières. Construire une autoroute à 8 voies pour 3 vélos est une erreur, elle aussi.

## 1.10. Ce qu’il faut retenir

- Un serveur dépassé ne ralentit pas un peu : **l’attente explose**.
- Le **répartiteur de charge** distribue les requêtes et écarte les serveurs en panne.
- Des serveurs **sans mémoire** se multiplient facilement.
- Le **cache** évite de reposer la même question, mais sa copie peut être périmée.
- Un **index** transforme une recherche très longue en quelques étapes.
- On agrandit la base avec des **copies** pour lire, puis, en dernier, en la **découpant**.
- On **mesure** toujours avant d’agir.

## 1.11. Le vocabulaire de la page

| Mot                          | En une phrase                                                   |
|:-----------------------------|:----------------------------------------------------------------|
| **Répartiteur de charge**    | Distribue les requêtes entre plusieurs serveurs                 |
| **Contrôle de santé**        | La question « ça va ? » posée régulièrement à un serveur        |
| **Cache**                    | Une copie temporaire dans un endroit rapide                     |
| **TTL**                      | La durée de validité d’une copie                                |
| **CDN**                      | Des copies de fichiers réparties dans le monde                  |
| **Index**                    | Une table qui permet de trouver une donnée sans tout lire       |
| **Réplication**              | Recopier la base sur d’autres machines                          |
| **Sharding**                 | Découper les données entre plusieurs bases                      |
| **File d’attente**           | Des tâches traitées plus tard, à un rythme régulier             |
| **Point de défaillance unique** | Une pièce dont la panne arrête tout                          |

## 1.12. Quiz

1. Pourquoi est-il plus facile de multiplier les serveurs que la base de données ?
2. Que fait le répartiteur quand un serveur ne répond plus ?
3. Quel est le principal défaut d’un cache ?
4. Avec un taux de hit de 90 %, combien de demandes sur 1 000 arrivent à la base ?
5. Pourquoi ne met-on pas un index partout ?
6. Tu publies un commentaire et il n’apparaît pas tout de suite. Quelle peut être la raison ?
7. Que faut-il faire avant toute amélioration ?

### 1.12.1. Réponses

1. Parce que les serveurs ne retiennent rien et sont interchangeables, alors que la base contient la vérité, qui doit rester la même partout.
2. Il arrête de lui envoyer des requêtes et les donne aux autres, jusqu’à ce qu’il aille mieux.
3. Sa copie peut être périmée.
4. Environ 100, car les 900 autres sont servies par le cache.
5. Parce que chaque index doit être mis à jour à chaque écriture, et prend de la place.
6. Tu as peut-être lu une copie de la base qui n’avait pas encore reçu le commentaire, ou une page gardée en cache.
7. Mesurer, pour savoir ce qui est vraiment lent.

Page suivante : [Docker et Kubernetes](#/docs/infrastructure-docker-kubernetes).
