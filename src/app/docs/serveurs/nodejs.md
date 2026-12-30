---
title: 1. Node.js
sidebar_label: 1. Node.js
sidebar_position: 1
---

# Node.js

Pendant près de 15 ans, JavaScript a surtout vécu enfermé dans les navigateurs. En 2009, un développeur, Ryan Dahl, l’en a fait sortir. Le résultat s’appelle Node.js, et il fait aujourd’hui tourner une grande partie des sites et des outils que tu utilises.

Cette page explique à quoi il sert, pourquoi on le choisit, avec quoi il est fabriqué, et surtout **ce qui se passe à l’intérieur**, presque sans code.

## 1.1. Qu’est-ce que Node.js

> **Node.js** est un programme qui permet d’exécuter du JavaScript en dehors d’un navigateur, par exemple sur un serveur.

Imagine un poisson, JavaScript, qui ne sait vivre que dans un aquarium, le navigateur. Node.js est une combinaison de plongée à l’envers : grâce à elle, le poisson peut se promener sur la terre ferme.

### 1.1.1. Ce que Node.js n’est pas

| On dit parfois que Node.js est… | En réalité                                                                       |
|:--------------------------------|:---------------------------------------------------------------------------------|
| un langage                      | Non. Le langage est JavaScript. Node.js l’exécute                                |
| un site ou un serveur           | Non. Il permet d’en *fabriquer* un                                               |
| un framework                    | Non. Un framework est une boîte d’outils que l’on ajoute par-dessus, comme Express |

Le mot juste est **environnement d’exécution** (*runtime*) : l’endroit où un programme prend vie, avec tout ce dont il a besoin autour de lui.

### 1.1.2. Le même langage, deux mondes

JavaScript est le même dans les deux cas, mais ce qui l’entoure change complètement :

|                                  | Dans le navigateur                | Dans Node.js                          |
|:---------------------------------|:----------------------------------|:--------------------------------------|
| Peut modifier une page affichée  | Oui                               | Non, il n’y a pas de page             |
| Peut lire les fichiers du disque | Non, sauf si tu en choisis un     | Oui                                   |
| Peut attendre des visiteurs      | Non                               | Oui, c’est son métier préféré         |
| Peut parler à une base de données | Pas directement                  | Oui                                   |
| Enfermé dans un bac à sable      | Oui, par sécurité                 | Non, par défaut il a les droits de celui qui le lance |

:::warning
La dernière ligne est importante. Un site inconnu ne peut pas fouiller dans ton ordinateur, mais un programme Node.js inconnu le peut. On ne lance donc jamais un programme trouvé au hasard.
:::

## 1.2. À quoi sert Node.js

| Usage                         | Exemple                                                               |
|:------------------------------|:----------------------------------------------------------------------|
| **Répondre à des requêtes**   | Le programme qui renvoie la liste de tes messages                     |
| **Le temps réel**             | Une messagerie, un document modifié à plusieurs, un petit jeu en ligne |
| **Les outils de développement** | Le programme qui prépare un site avant sa mise en ligne             |
| **Les petites tâches automatiques** | Renommer 500 fichiers, envoyer un e-mail chaque matin           |
| **Les applications de bureau** | Avec un outil comme Electron, utilisé par Discord ou Visual Studio Code |

Ce site de documentation en est un bon exemple. Node.js ne tourne pas pendant que tu lis cette page, mais c’est lui qui a servi à la **construire** : il a rassemblé les textes, le CSS et le JavaScript en quelques fichiers légers.

## 1.3. Le problème que Node.js voulait résoudre

### 1.3.1. Un serveur passe son temps à attendre

Quand un serveur reçoit « donne-moi les messages de Léa », il fait ceci :

1. Lire la demande : presque instantané.
2. Interroger la base de données, puis **attendre**.
3. Préparer la réponse : presque instantané.

Pour se rendre compte, ralentissons le temps. Si une opération toute simple du processeur durait **1 seconde** :

| Opération                                   | Durée réelle, environ       | À l’échelle humaine |
|:--------------------------------------------|:----------------------------|:--------------------|
| Une opération du processeur                 | 0,3 milliardième de seconde | 1 seconde           |
| Lire dans la mémoire                        | 100 milliardièmes de seconde | 5 à 6 minutes      |
| Lire sur un disque SSD                      | 100 millionièmes de seconde | 4 jours             |
| Un aller-retour réseau vers un autre continent | 150 millièmes de seconde | 16 ans              |

Pour un processeur, attendre une réponse du réseau, c’est attendre des années. **Que faire pendant tout ce temps ?** Toute l’originalité de Node.js est dans sa réponse.

### 1.3.2. La méthode classique : un serveur par table

Imagine un restaurant où chaque client a son propre serveur. Il prend la commande, la porte en cuisine, puis **reste debout devant la cuisine** en attendant le plat, sans rien faire d’autre.

Avec 10 clients, c’est parfait. Avec 10 000 clients, il faut 10 000 serveurs, presque tous immobiles. Il faut tous les payer, et ils se gênent dans le couloir.

En informatique, ces serveurs s’appellent des **threads**.

> Un **thread** (*fil d’exécution*) est un travailleur à l’intérieur d’un programme. Il suit une liste d’instructions, une par une.

Chaque thread occupe de la mémoire, et le processeur perd du temps à passer de l’un à l’autre.

### 1.3.3. La méthode Node.js : un seul serveur, très organisé

Dans le restaurant Node.js, un seul serveur s’occupe de toute la salle, mais il **n’attend jamais** :

1. Il prend la commande de la table 1 et la donne à la cuisine.
2. Sans attendre, il prend celle de la table 2, puis de la table 3.
3. *Ding !* Le plat de la table 1 est prêt. Il l’apporte.
4. Il reprend les commandes là où il en était.

```mermaid
sequenceDiagram
    participant T1 as Table 1
    participant S as Serveur unique
    participant C as Cuisine
    participant T2 as Table 2
    T1->>S: Une pizza
    S->>C: Une pizza pour la 1
    T2->>S: Une salade
    S->>C: Une salade pour la 2
    C-->>S: La salade est prête
    S-->>T2: Voici la salade
    C-->>S: La pizza est prête
    S-->>T1: Voici la pizza
```

La salade est arrivée avant la pizza, alors qu’elle a été commandée après. Personne n’a bloqué personne.

On dit que ce fonctionnement est **non bloquant** et **asynchrone**.

| Mot            | Ce qu’il veut dire                                             |
|:---------------|:---------------------------------------------------------------|
| **Bloquant**   | Je ne fais rien tant que je n’ai pas la réponse                |
| **Non bloquant** | Je lance la demande et je passe à autre chose                |
| **Synchrone**  | Les choses se font l’une après l’autre, dans l’ordre           |
| **Asynchrone** | Le résultat arrivera plus tard, et on me préviendra            |

## 1.4. Pourquoi choisir Node.js

- **Un seul langage partout.** La même équipe écrit la partie visible et la partie serveur, et peut partager du code entre les deux.
- **Efficace avec beaucoup de visiteurs** qui demandent chacun de petites choses.
- **Une immense bibliothèque.** Avec **npm**, on trouve des millions de morceaux de programme prêts à l’emploi.
- **Rapide à démarrer**, donc agréable pour essayer une idée.
- **Gratuit et ouvert.** Tout le monde peut lire son code et proposer des améliorations.

### 1.4.1. Quand ce n’est pas le meilleur choix

Notre serveur unique a un point faible. Si une table lui demande de résoudre un problème de maths de 10 minutes, **toute la salle attend**. Node.js n’est donc pas idéal, à lui seul, pour les gros calculs : modifier des vidéos, simuler la météo, entraîner une intelligence artificielle. On préfère alors d’autres langages, ou l’on confie le calcul à quelqu’un d’autre (section 1.8).

## 1.5. Dans quels langages Node.js est-il écrit

C’est une question souvent posée, et la réponse surprend : **Node.js n’est pas écrit seulement en JavaScript.** Il est fait principalement de trois langages.

| Langage        | Ce qu’il fait dans Node.js                                                      | Pourquoi celui-ci                                       |
|:---------------|:--------------------------------------------------------------------------------|:--------------------------------------------------------|
| **C++**        | Le moteur V8, et la colle entre JavaScript et la machine                        | Très rapide, tout en permettant d’organiser de gros programmes |
| **C**          | La bibliothèque libuv, qui parle au système, et le chiffrement                  | Très proche de la machine, disponible partout           |
| **JavaScript** | La partie que les développeurs utilisent, comme lire un fichier ou créer un serveur | Agréable à lire et à modifier                       |

Pourquoi ne pas tout écrire en JavaScript ? Parce que le processeur ne le comprend pas. Il ne connaît que son **langage machine**, des suites de 0 et de 1. Il faut bien que quelqu’un, tout en bas, fasse la traduction. C et C++ sont transformés *à l’avance* en langage machine : ils peuvent donc jouer ce rôle.

C’est comme une maison. Tu vis dans les pièces, décorées en JavaScript. Mais les fondations et la charpente, que l’on ne voit pas, sont en C et en C++.

## 1.6. Les pièces du moteur

```mermaid
flowchart TD
    A["Ton programme, en JavaScript"] --> B["Bibliothèque de Node.js, en JavaScript"]
    B --> C["Liaisons, en C++"]
    C --> V["V8 : exécute le JavaScript"]
    C --> L["libuv : attend et prévient"]
    C --> O["Autres outils : chiffrement, compression, DNS"]
    V --> S["Système d’exploitation"]
    L --> S
    O --> S
    S --> M["Matériel : processeur, mémoire, disque, réseau"]
```

| Pièce                | Son rôle                                              | Au restaurant                                    |
|:---------------------|:------------------------------------------------------|:-------------------------------------------------|
| **Ton programme**    | Ce que tu veux faire                                  | Le menu choisi par le patron                     |
| **La bibliothèque**  | Des fonctions prêtes à l’emploi                       | Les recettes de base                             |
| **Les liaisons**     | Traduire entre JavaScript et C++                      | L’interprète entre la salle et une cuisine étrangère |
| **V8**               | Comprendre et exécuter le JavaScript                  | Le cerveau du serveur                            |
| **libuv**            | Gérer l’attente, les fichiers, le réseau              | La cuisine et sa sonnette                        |
| **OpenSSL**          | Chiffrer, pour HTTPS par exemple                      | Le coffre-fort                                   |

V8 est le moteur JavaScript de Google Chrome. Ryan Dahl l’a pris tel quel. C’est pour cela que Chrome et Node.js comprennent exactement le même JavaScript.

## 1.7. Le fonctionnement bas niveau

« Bas niveau » veut dire « proche de la machine ». Descendons l’escalier, marche par marche.

### 1.7.1. Comment V8 comprend ton texte

Un programme JavaScript est un simple texte. V8 le transforme en plusieurs étapes :

```mermaid
flowchart TD
    A["Texte"] --> B["Mots séparés"]
    B --> C["Arbre du programme"]
    C --> D["Bytecode : instructions simplifiées"]
    D --> E["Exécution immédiate"]
    E --> F{"Morceau utilisé très souvent ?"}
    F -- "Oui" --> G["Traduction en langage machine, très rapide"]
    F -- "Non" --> E
```

1. **Découper.** V8 sépare le texte en mots, comme tu sépares ceux d’une phrase.
2. **Comprendre la structure.** Il construit un arbre, qui dit « ceci est une addition, entre ceci et cela ». C’est l’analyse grammaticale de l’école.
3. **Simplifier.** L’arbre devient du **bytecode**, une liste d’instructions très courtes. Ce n’est pas encore du langage machine, mais on s’en rapproche.
4. **Exécuter tout de suite.** Une pièce nommée *Ignition* lit ce bytecode et l’applique.
5. **Observer.** V8 compte ce qui revient souvent.
6. **Accélérer.** Les morceaux très utilisés sont traduits en vrai langage machine, par des compilateurs de plus en plus exigeants. Le plus puissant s’appelle *TurboFan*.

Cette méthode a un nom : la compilation **JIT**, pour *Just In Time*, « juste à temps ».

Pense à un musicien. La première fois, il déchiffre la partition lentement. S’il rejoue le même passage 100 fois, il finit par l’apprendre par cœur et le joue très vite. Il n’apprend pas tout par cœur, car cela prendrait trop de temps : seulement ce qui revient souvent.

### 1.7.2. Le pari de V8

Pour aller vite, V8 fait des **paris**. S’il voit une addition recevoir 10 000 fois des nombres, il parie que ce sera toujours le cas et fabrique une version rapide, *spéciale nombres*. Si un jour arrive un mot à la place d’un nombre, le pari est perdu : V8 jette la version rapide et revient à la version lente, mais sûre. Cela s’appelle la **désoptimisation**.

### 1.7.3. La mémoire : la pile et le tas

Un programme range ses affaires à deux endroits :

| Endroit       | En anglais | Ce qu’on y met                              | Image                                              |
|:--------------|:-----------|:--------------------------------------------|:---------------------------------------------------|
| **La pile**   | *stack*    | Ce que l’on est en train de faire           | Une pile d’assiettes : on prend toujours celle du dessus |
| **Le tas**    | *heap*     | Les données plus grosses ou plus durables   | Un grand grenier                                   |

La pile fonctionne simplement : quand le programme commence une tâche, il pose une assiette. Si cette tâche en appelle une autre, il en pose une deuxième par-dessus. Une tâche terminée est retirée. Si l’on empile sans jamais s’arrêter, tout s’écroule : c’est le célèbre *stack overflow*, le débordement de pile.

### 1.7.4. Le ramasse-miettes

Le grenier se remplit. Qui le vide ? En C, c’est au développeur de le faire, et l’oublier est une erreur classique. En JavaScript, V8 s’en charge avec un **ramasse-miettes** (*garbage collector*).

Il part de ce que le programme utilise encore, et suit tous les liens. Ce qu’il n’arrive pas à atteindre ne sert plus à personne : il le jette.

Il a aussi remarqué une chose : **la plupart des objets meurent jeunes.** Beaucoup de données servent un instant, puis plus jamais. Il sépare donc le grenier en deux : une petite zone pour les objets récents, nettoyée très souvent et très vite, et une grande zone pour ceux qui ont survécu, nettoyée plus rarement.

Pendant une partie du ménage, le programme fait une petite pause. V8 fait le maximum en arrière-plan pour que tu ne la remarques pas.

### 1.7.5. libuv : celui qui attend à ta place

V8 sait calculer, mais il ne sait **ni lire un fichier, ni parler au réseau**. C’est le travail de **libuv**, une bibliothèque écrite en C, créée pour Node.js.

libuv utilise deux méthodes, selon le type de travail.

**Pour le réseau, il demande au système de le prévenir.** Le système d’exploitation sait surveiller des milliers de connexions à la fois. libuv lui dit : « Voici 10 000 connexions, réveille-moi quand il se passe quelque chose sur l’une d’elles. » Pendant ce temps, il ne consomme presque rien. Chaque système a son mécanisme :

| Système     | Nom du mécanisme |
|:------------|:-----------------|
| **Linux**   | epoll            |
| **macOS**   | kqueue           |
| **Windows** | IOCP             |

libuv cache ces différences. Grâce à lui, le même programme fonctionne sur les trois.

**Pour les fichiers et certains calculs, il a des assistants.** Ces opérations ne se surveillent pas aussi facilement. libuv garde donc une petite équipe de threads, le **thread pool**, composée de **4** travailleurs par défaut. Ils lisent les fichiers, compressent des données, calculent des empreintes de mots de passe, et cherchent certains noms dans le DNS.

:::info
« Node.js n’a qu’un seul thread » est donc une phrase à moitié vraie. **Ton JavaScript** s’exécute sur un seul thread, le principal. Mais autour de lui, d’autres travaillent : les 4 assistants de libuv, et ceux de V8, pour le ménage et la compilation. Le serveur est seul en salle, mais il y a du monde en cuisine.
:::

### 1.7.6. La boucle d’événements, le cœur de Node.js

Comment le serveur unique sait-il quoi faire ensuite ? Il fait des rondes, toujours dans le même ordre, et regarde s’il y a du travail à chaque arrêt. C’est la **boucle d’événements** (*event loop*).

```mermaid
flowchart TD
    A["Minuteurs arrivés à échéance"] --> B["Suites de certaines opérations système"]
    B --> C["Attente et réception : réseau, fichiers"]
    C --> D["Tâches à faire juste après"]
    D --> E["Fermetures de connexions"]
    E --> F{"Reste-t-il du travail en cours ?"}
    F -- "Oui" --> A
    F -- "Non" --> G["Le programme s’arrête"]
```

| Arrêt           | Ce qu’il s’y passe                                                              |
|:----------------|:--------------------------------------------------------------------------------|
| **Minuteurs**   | « Fais ceci dans 5 secondes » : les 5 secondes sont-elles passées ?             |
| **Suites**      | Quelques messages du système laissés de côté au tour précédent                  |
| **Attente**     | L’arrêt principal : de nouvelles demandes ? des réponses arrivées ? S’il n’y a rien d’autre à faire, Node.js **s’endort ici** jusqu’à la prochaine sonnerie |
| **Juste après** | Les tâches que l’on a demandé de faire immédiatement après cet arrêt            |
| **Fermetures**  | Ranger ce qui vient de se terminer                                              |

Entre deux tâches, Node.js vide aussi une petite file **prioritaire**, celle des **promesses**.

> Une **promesse** est un objet qui représente un résultat à venir. Comme le bipeur que l’on te donne dans certains restaurants : ce n’est pas encore ton plat, mais la promesse qu’il va arriver. Il finira par sonner, soit pour dire « c’est prêt », soit pour dire « désolé, il n’y en a plus ».

### 1.7.7. L’histoire complète d’une requête

Léa demande ses messages à un serveur Node.js. Suivons sa demande jusqu’au matériel :

1. Les données arrivent sur la **carte réseau** de la machine.
2. Le **système d’exploitation** les range et prévient : il y a du nouveau sur cette connexion.
3. **libuv**, endormi à l’arrêt « attente », se réveille.
4. Les **liaisons C++** transforment l’événement en quelque chose que JavaScript comprend.
5. **V8** exécute ton JavaScript : « va chercher les messages de Léa ».
6. La question part vers la base de données, et la fonction **se termine aussitôt**. Le thread principal est libre.
7. Pendant que la base travaille, Node.js s’occupe de Tom, d’Inès et de 300 autres personnes.
8. La réponse de la base arrive : retour à l’étape 1, avec ces nouvelles données.
9. V8 exécute la *suite* de ton programme, et la réponse part vers Léa.

Pour Léa, tout a duré 50 millisecondes. Le thread principal, lui, n’a travaillé pour elle qu’environ 1 milliseconde.

## 1.8. La règle d’or : ne pas bloquer la boucle

Si une tâche occupe le thread principal pendant 5 secondes, **tous** les visiteurs attendent 5 secondes, même ceux qui demandaient une chose minuscule.

Il existe plusieurs solutions :

| Solution               | L’idée                                                         | Au restaurant                             |
|:-----------------------|:---------------------------------------------------------------|:------------------------------------------|
| **Découper**           | Faire un petit bout, laisser passer les autres, continuer      | Résoudre le problème de maths entre deux tables |
| **Worker threads**     | Confier le calcul à un autre thread                            | Embaucher un mathématicien                |
| **Plusieurs processus** | Lancer Node.js plusieurs fois, souvent une fois par cœur de processeur | Ouvrir plusieurs salles          |
| **Un autre programme** | Envoyer le travail à un service spécialisé                     | Sous-traiter                              |

> Un **cœur** est une partie du processeur capable de travailler seule. Un processeur à 8 cœurs peut vraiment faire 8 choses à la fois.

Lancer Node.js plusieurs fois pose une nouvelle question : qui répartit les visiteurs entre toutes ces copies ? C’est le rôle du répartiteur de charge, dans la page sur [la montée en charge](#/docs/infrastructure-montee-en-charge).

## 1.9. npm, la grande bibliothèque

> **npm** est à la fois un outil, installé avec Node.js, et un immense catalogue en ligne de morceaux de programmes, les **paquets**.

Au lieu de fabriquer ta propre roue, tu en prends une dans le catalogue. Un fichier nommé `package.json` contient la liste de courses du projet : quels paquets, et dans quelle version. Une commande lit la liste et range tout dans un dossier, `node_modules`.

Ce dossier est célèbre pour sa taille, car un paquet a lui-même besoin d’autres paquets, qui en ont besoin d’autres encore.

:::warning
Utiliser un paquet, c’est faire confiance à celui qui l’a écrit, et à tous ceux dont il dépend. Des pirates ont déjà réussi à glisser du code malveillant dans des paquets connus. Les développeurs prudents en ajoutent peu, vérifient leur origine et surveillent les alertes de sécurité.
:::

## 1.10. Les versions et les concurrents

Node.js évolue en permanence. Certaines versions sont dites **LTS** (*Long Term Support*) : elles reçoivent des corrections pendant longtemps. Ce sont elles que l’on choisit pour un vrai service, car la stabilité y compte plus que la nouveauté.

Il a aussi des concurrents :

| Environnement | Sa particularité                                                                                 |
|:--------------|:-------------------------------------------------------------------------------------------------|
| **Node.js**   | Le plus ancien et le plus utilisé, avec le plus grand nombre d’outils                            |
| **Deno**      | Créé par le même Ryan Dahl, pour corriger ce qu’il regrettait dans Node.js. Il demande la permission avant d’accéder aux fichiers ou au réseau |
| **Bun**       | Plus récent, centré sur la vitesse. Il utilise le moteur JavaScript de Safari au lieu de V8      |

## 1.11. Ce qu’il faut retenir

- Node.js **exécute JavaScript hors du navigateur**. Ce n’est ni un langage ni un framework.
- Il est écrit surtout en **C++**, en **C** et en **JavaScript**.
- **V8** comprend et accélère le JavaScript. **libuv** s’occupe des fichiers, du réseau et de l’attente.
- Un seul thread exécute ton JavaScript, mais il **n’attend jamais** : la **boucle d’événements** le prévient quand une réponse arrive.
- Il brille avec beaucoup de petites demandes, moins avec les gros calculs.

## 1.12. Le vocabulaire de la page

| Mot                        | En une phrase                                                       |
|:---------------------------|:--------------------------------------------------------------------|
| **Environnement d’exécution** | L’endroit où un programme prend vie                              |
| **V8**                     | Le moteur JavaScript de Chrome et de Node.js                        |
| **libuv**                  | La bibliothèque en C qui gère l’attente, les fichiers et le réseau  |
| **Thread**                 | Un travailleur à l’intérieur d’un programme                         |
| **Processus**              | Un programme en train de tourner, avec sa mémoire                   |
| **Asynchrone**             | Le résultat arrive plus tard, sans bloquer                          |
| **Boucle d’événements**    | La ronde qui cherche le prochain travail à faire                    |
| **Bytecode**               | Des instructions simplifiées, entre le texte et le langage machine  |
| **JIT**                    | Traduire en langage machine pendant l’exécution                     |
| **Ramasse-miettes**        | Ce qui libère la mémoire devenue inutile                            |
| **npm**                    | L’outil et le catalogue de paquets                                  |

## 1.13. Quiz

1. Node.js est-il un langage ?
2. Dans quels langages est-il principalement écrit ?
3. Que fait V8, et que fait libuv ?
4. Pourquoi un seul thread peut-il s’occuper de milliers de visiteurs ?
5. Que se passe-t-il si un gros calcul occupe le thread principal ?
6. Pourquoi V8 ne traduit-il pas tout en langage machine dès le début ?

### 1.13.1. Réponses

1. Non. Le langage est JavaScript, Node.js est ce qui l’exécute.
2. En C++, en C et en JavaScript.
3. V8 comprend et exécute le JavaScript. libuv gère les fichiers, le réseau et l’attente.
4. Parce qu’une requête passe l’essentiel de son temps à attendre, et que Node.js s’occupe des autres pendant ce temps.
5. Tout le monde attend, car lui seul exécute ton JavaScript.
6. Parce que la traduction prend du temps. Elle n’est rentable que pour ce qui sert souvent.

Page suivante : [Les API](#/docs/serveurs-api).
