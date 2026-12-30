---
title: 2. Docker et Kubernetes
sidebar_label: 2. Docker et Kubernetes
sidebar_position: 2
---

# Docker et Kubernetes

On cite souvent ces deux noms ensemble, au point de les croire concurrents. En réalité, ils ne font pas le même travail :

- **Docker** met un programme dans une boîte.
- **Kubernetes** s’occupe de centaines de boîtes.

L’un fabrique et lance les conteneurs, l’autre dirige le port. Cette page explique les deux, puis leurs différences.

## 2.1. Le problème : « Chez moi, ça marche »

Léa écrit un programme sur son ordinateur. Il fonctionne parfaitement. Elle l’envoie à Tom, et chez Tom, rien ne marche.

Pourquoi ? Parce qu’un programme n’est jamais seul. Il a besoin de tout un décor :

| Ce dont il a besoin     | Chez Léa          | Chez Tom              |
|:------------------------|:------------------|:----------------------|
| Node.js                 | Version 24        | Version 18            |
| Une bibliothèque d’images | Installée       | Absente               |
| Un réglage              | Présent           | Oublié                |
| Le système              | macOS             | Windows               |

C’est comme donner la recette d’un gâteau à quelqu’un qui a un autre four, une autre farine et pas de moule. La recette est bonne, mais le résultat est raté.

L’idée géniale consiste à ne plus envoyer seulement la recette, mais **la cuisine entière**, déjà équipée.

## 2.2. L’histoire des conteneurs de bateau

Avant les années 1950, charger un bateau prenait des jours. Il y avait des sacs, des tonneaux, des caisses de toutes les tailles, déplacés à la main un par un.

Puis on a généralisé une grosse boîte en métal, **toujours aux mêmes dimensions** : le conteneur. Dedans, il peut y avoir des jouets ou des bananes, peu importe. Les grues, les bateaux, les trains et les camions savent tous transporter cette boîte. Le commerce mondial en a été transformé.

Docker a appliqué la même idée aux programmes. Le logo de Docker est d’ailleurs une baleine qui porte des conteneurs.

## 2.3. Docker

> **Docker** est un outil qui permet de ranger un programme avec tout ce dont il a besoin dans une boîte standard, le **conteneur**, puis de lancer cette boîte de la même façon sur n’importe quelle machine équipée.

Docker est né en 2013, dans une entreprise fondée par des Français. Il est écrit en **Go**, un langage créé chez Google.

### 2.3.1. L’image et le conteneur

Voici la distinction la plus importante :

| | Image | Conteneur |
|:--|:--|:--|
| C’est | Le modèle, figé | Un exemplaire en train de tourner |
| En cuisine | Le moule à gâteau | Le gâteau |
| Dans un jeu | Le jeu, dans sa boîte | La partie en cours |
| Peut-on le modifier ? | Non, on en fabrique une nouvelle | Oui, mais ses changements disparaissent avec lui |
| Combien ? | Une seule suffit | Autant que l’on veut à partir de la même image |

### 2.3.2. De la recette au conteneur

```mermaid
flowchart LR
    D["Dockerfile : la recette"] -- "construire" --> I["Image : le modèle"]
    I -- "publier" --> R["Registre : le magasin"]
    R -- "télécharger" --> M["Autre machine"]
    M -- "lancer" --> C["Conteneur : il tourne"]
```

1. On écrit une recette, le **Dockerfile**.
2. Docker suit la recette et fabrique une **image**.
3. On publie l’image dans un **registre**, un magasin d’images. Le plus connu s’appelle Docker Hub.
4. N’importe quelle machine peut la télécharger et la lancer.

La recette ressemble à ceci :

```dockerfile
FROM node:24
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "serveur.js"]
```

Même sans savoir programmer, tu peux la lire : « Pars d’une cuisine où Node.js 24 est déjà installé. Va dans le dossier `app`. Copies-y mon programme. Installe ses ingrédients. Au démarrage, lance `serveur.js`. »

### 2.3.3. Les couches : pourquoi c’est rapide

Une image est faite de **couches** empilées, comme un mille-feuille. Presque chaque ligne de la recette en ajoute une.

Si deux images commencent par la même base, elle n’est enregistrée **qu’une seule fois** sur la machine. Et si tu modifies seulement ton programme, Docker garde les couches du dessous et ne refait que ce qui se trouve au-dessus du changement.

C’est comme changer la garniture d’un gâteau : inutile de recuire le biscuit.

### 2.3.4. Conteneur ou machine virtuelle

Avant Docker, on utilisait surtout des **machines virtuelles** pour isoler les programmes : un ordinateur complet, simulé à l’intérieur d’un autre.

```mermaid
flowchart TD
    subgraph VM["Machines virtuelles"]
        direction TB
        A1["Programme A"] --> G1["Système complet A"]
        A2["Programme B"] --> G2["Système complet B"]
        G1 --> H["Hyperviseur"]
        G2 --> H
        H --> HW1["Matériel"]
    end
    subgraph CT["Conteneurs"]
        direction TB
        B1["Conteneur A"] --> K["Noyau partagé"]
        B2["Conteneur B"] --> K
        K --> HW2["Matériel"]
    end
```

Une machine virtuelle est une **maison** : ses fondations, sa plomberie, son chauffage. Un conteneur est un **appartement** : chacun a sa porte fermée à clé, mais l’immeuble partage les fondations et l’eau.

| | Machine virtuelle | Conteneur |
|:--|:--|:--|
| Contient | Un système d’exploitation complet | Le programme et ses outils |
| Taille | Souvent plusieurs gigaoctets | Souvent quelques dizaines ou centaines de mégaoctets |
| Démarrage | Souvent des dizaines de secondes | Souvent moins d’une seconde |
| Isolation | Très forte | Bonne, mais le noyau est partagé |

> Le **noyau** (*kernel*) est la partie centrale du système d’exploitation, celle qui parle au matériel.

### 2.3.5. Comment Docker isole un programme

Il n’y a pas de magie : Docker utilise des outils qui existent déjà dans le noyau de **Linux**.

| Outil               | Ce qu’il fait                                              | Dans l’immeuble                                         |
|:--------------------|:-----------------------------------------------------------|:--------------------------------------------------------|
| **Namespaces**      | Limiter ce que le programme peut *voir*                    | Des murs : tu ne vois pas chez le voisin                |
| **cgroups**         | Limiter ce qu’il peut *consommer* : mémoire, processeur    | Un compteur : pas plus de 200 litres d’eau par jour     |
| **Système de fichiers en couches** | Lui donner ses propres fichiers, sans tout recopier | Un appartement déjà meublé             |

Le programme, à l’intérieur, *croit* être seul sur la machine. En réalité, un conteneur est un programme ordinaire, à qui l’on a mis des œillères et des limites.

:::info
Ces outils sont propres à Linux. Alors, comment Docker marche-t-il sur un Mac ou sous Windows ? Il lance discrètement une petite machine virtuelle Linux, et les conteneurs tournent dedans.
:::

### 2.3.6. Garder les données et communiquer

Un conteneur est **jetable**. S’il disparaît, tout ce qu’il a écrit à l’intérieur disparaît aussi. C’est voulu : on peut le remplacer sans réfléchir. Mais une base de données ne doit pas perdre ses informations !

- Un **volume** est un tiroir situé *à l’extérieur* du conteneur. Le conteneur peut brûler, le tiroir reste.
- Un **réseau** permet à plusieurs conteneurs de se parler.
- Un **port** est une porte que l’on ouvre vers l’extérieur, pour recevoir des visiteurs.

### 2.3.7. Docker Compose

Une vraie application a souvent besoin de plusieurs boîtes : le site, l’API, la base de données, le cache. **Docker Compose** permet de décrire tout l’ensemble dans un seul fichier, et de tout démarrer avec une seule commande. C’est parfait sur un ordinateur, ou pour un petit service sur **une** machine.

### 2.3.8. Les limites de Docker tout seul

Imagine maintenant un grand site : 300 conteneurs, sur 20 machines.

- Une machine prend feu à 3 h du matin. Qui relance ses conteneurs ailleurs ?
- Il y a 10 fois plus de visiteurs que d’habitude. Qui ajoute des conteneurs ?
- Une nouvelle version sort. Comment la remplacer sans couper le service ?
- Comment un conteneur retrouve-t-il les autres, s’ils changent de machine sans arrêt ?

Faire tout cela à la main est impossible. Il faut un chef d’orchestre.

## 2.4. Kubernetes

> **Kubernetes** est un système qui dirige des conteneurs répartis sur plusieurs machines : il les lance, les surveille, les remplace, et adapte leur nombre.

Son nom vient du grec et signifie « timonier », celui qui tient la barre d’un navire. On l’abrège **K8s**, car il y a 8 lettres entre le K et le s.

Il a été créé par Google, publié en 2014, et il est lui aussi écrit en **Go**. Google faisait déjà tourner ses services dans des conteneurs depuis des années, avec un système interne nommé Borg. Kubernetes reprend ces leçons, et il appartient désormais à une fondation, la CNCF.

### 2.4.1. L’idée centrale : dire ce que l’on veut

Il existe deux façons de donner des ordres :

| Façon             | Exemple                                                          |
|:------------------|:-----------------------------------------------------------------|
| **Impérative**    | « Allume le radiateur. Attends 10 minutes. Éteins-le. Rallume-le… » |
| **Déclarative**   | « Je veux 20 degrés »                                            |

Avec un thermostat, tu donnes le **résultat voulu**, et il se débrouille : il mesure, compare, corrige, et recommence sans fin.

Kubernetes est un thermostat pour conteneurs. Tu dis : « Je veux 3 copies de ce programme. » Il regarde combien il y en a. Seulement 2 ? Il en lance une. 4 ? Il en arrête une.

```mermaid
flowchart LR
    A["Ce que tu veux : 3 copies"] --> B["Comparer"]
    C["Ce qui existe : 2 copies"] --> B
    B --> D["Agir : en lancer une"]
    D --> C
```

Cette ronde sans fin s’appelle la **boucle de réconciliation**. C’est l’idée la plus importante de Kubernetes, et tout le reste en découle.

### 2.4.2. Le cluster, un port et ses quais

> Un **cluster** est un groupe de machines dirigées ensemble comme si elles n’en formaient qu’une. Chaque machine s’appelle un **nœud** (*node*).

Il y a deux rôles : ceux qui **décident**, et ceux qui **travaillent**.

```mermaid
flowchart TD
    U["Toi"] --> API["Serveur d’API"]
    subgraph CP["Plan de contrôle : la capitainerie"]
        API --- E["etcd : le registre"]
        API --- S["Planificateur"]
        API --- M["Contrôleurs"]
    end
    API --> N1
    API --> N2
    subgraph N1["Nœud 1 : un quai"]
        K1["kubelet"] --> P1["Pod A"]
        K1 --> P2["Pod B"]
    end
    subgraph N2["Nœud 2 : un quai"]
        K2["kubelet"] --> P3["Pod A"]
        K2 --> P4["Pod C"]
    end
```

**La capitainerie, ou plan de contrôle (*control plane*) :**

| Pièce               | Son métier                                                                |
|:--------------------|:--------------------------------------------------------------------------|
| **Serveur d’API**   | Le guichet unique. Toutes les demandes passent par lui, et c’est bien une [API](#/docs/serveurs-api) |
| **etcd**            | Le grand registre, qui retient ce que tu veux et ce qui existe            |
| **Planificateur**   | Il choisit sur quel quai poser chaque nouvelle boîte, selon la place libre |
| **Contrôleurs**     | Les surveillants : chacun compare ce qui est voulu et ce qui existe, puis corrige |

**Les quais, ou nœuds de travail :**

| Pièce                       | Son métier                                                           |
|:----------------------------|:---------------------------------------------------------------------|
| **kubelet**                 | Le chef de quai : il reçoit les ordres et vérifie que ses boîtes tournent |
| **Moteur de conteneurs**    | Celui qui lance vraiment les conteneurs, par exemple **containerd**  |
| **kube-proxy**              | L’aiguilleur : il aide les messages à trouver la bonne boîte         |

### 2.4.3. Les objets que l’on manipule

| Objet                  | Ce que c’est                                                               | Au port                                     |
|:-----------------------|:---------------------------------------------------------------------------|:--------------------------------------------|
| **Pod**                | La plus petite unité : un conteneur, ou quelques-uns très liés             | Une palette, avec une ou plusieurs boîtes   |
| **Deployment**         | « Je veux 3 copies de ce pod, dans cette version »                         | L’ordre de mission                          |
| **Service**            | Une adresse fixe pour joindre un groupe de pods                            | Le standard téléphonique                    |
| **Ingress** ou **Gateway** | La porte d’entrée depuis Internet                                      | Le portail du port                          |
| **ConfigMap**          | Les réglages                                                               | Le tableau des consignes                    |
| **Secret**             | Les mots de passe et les clés                                              | L’armoire fermée                            |
| **Volume persistant**  | Un espace de stockage qui survit aux pods                                  | L’entrepôt                                  |

Pourquoi un *Service* ? Parce que les pods naissent et meurent sans arrêt, et changent d’adresse à chaque fois. Le Service est un numéro de téléphone qui ne change jamais, et qui transmet à un pod en bonne santé. C’est un petit [répartiteur de charge](#/docs/infrastructure-montee-en-charge).

:::warning
Un *Secret* de Kubernetes n’est pas chiffré par défaut dans le registre : il est seulement encodé, comme le contenu d’un [JWT](#/docs/web-tokens). Une équipe sérieuse active le chiffrement et limite les personnes qui peuvent le lire.
:::

### 2.4.4. Ce que Kubernetes sait faire

**Se réparer.** Un pod plante ? Il est relancé. Une machine entière disparaît ? Ses pods sont recréés ailleurs. Souvent, personne n’a besoin de se lever.

**S’adapter à la foule.** « Entre 3 et 30 copies, selon l’activité du processeur. » Il en ajoute à midi, et en retire à minuit.

**Mettre à jour sans coupure.** Il remplace les pods un par un :

```mermaid
flowchart TD
    A["3 pods en version 1"] --> B["Lancer 1 pod en version 2"]
    B --> C{"Est-il en bonne santé ?"}
    C -- "Oui" --> D["Arrêter 1 pod en version 1"]
    D --> E{"Reste-t-il des versions 1 ?"}
    E -- "Oui" --> B
    E -- "Non" --> F["Mise à jour terminée"]
    C -- "Non" --> G["Pause : les anciens continuent de servir"]
```

Si la nouvelle version a un problème, on demande un retour en arrière (*rollback*).

**Bien remplir les machines.** Comme au jeu Tetris, le planificateur place les pods là où il reste de la mémoire et du processeur.

### 2.4.5. Une nuit dans la vie d’un cluster

1. **2 h 14.** Le nœud 2 tombe en panne. Son kubelet ne donne plus de nouvelles.
2. **2 h 15.** Le plan de contrôle le déclare absent. Le Service n’envoie plus personne vers ses pods.
3. **Quelques minutes plus tard.** Après un délai de prudence, au cas où ce ne serait qu’une coupure passagère, les contrôleurs constatent : « Il faut 3 copies, il n’en reste que 2. »
4. Le planificateur choisit le nœud 1, qui a de la place.
5. Le kubelet du nœud 1 lance le pod manquant.
6. **8 h 30.** L’équipe arrive, lit l’alerte et remplace la machine. Aucun visiteur ne s’en est aperçu.

### 2.4.6. Quand Kubernetes est une mauvaise idée

Kubernetes est puissant, mais **compliqué**. Il faut l’apprendre, le surveiller et le mettre à jour, et les machines coûtent de l’argent.

Pour un blog, un projet d’école ou une petite entreprise, c’est comme louer un port de commerce pour ranger 3 cartons. Une seule machine avec Docker Compose, ou un hébergeur qui s’occupe de tout, suffit largement.

Il devient intéressant quand on a beaucoup de services, plusieurs machines, des besoins qui varient, et une équipe pour s’en occuper.

## 2.5. Docker et Kubernetes : les différences

| | Docker | Kubernetes |
|:--|:--|:--|
| **Question à laquelle il répond** | Comment emballer et lancer un programme ? | Comment en diriger des centaines ? |
| **Travaille sur** | Une machine | Un groupe de machines |
| **Unité de base** | Le conteneur | Le pod |
| **Fabrique des images ?** | Oui | Non |
| **Si un programme plante** | Peut le relancer, sur la même machine | Le relance, ailleurs si nécessaire |
| **Si la machine tombe en panne** | Tout s’arrête | Les pods sont recréés sur d’autres machines |
| **Adapter le nombre de copies** | À la main | Automatiquement, si on le configure |
| **Difficulté** | Accessible en quelques jours | Demande des semaines ou des mois |
| **Image** | Le conteneur et la grue | Tout le port et sa capitainerie |

### 2.5.1. Ils travaillent ensemble

```mermaid
flowchart LR
    A["Développeur"] -- "Docker construit" --> B["Image"]
    B --> C["Registre"]
    C -- "Kubernetes télécharge" --> D["Cluster"]
    D --> E["Des dizaines de pods"]
```

On ne choisit donc pas « Docker *ou* Kubernetes ». On utilise Docker seul, ou bien Docker pour fabriquer les images **et** Kubernetes pour les faire tourner.

:::info
Tu liras peut-être que « Kubernetes a abandonné Docker ». C’est vrai et trompeur. Depuis 2022, Kubernetes ne passe plus par Docker pour *lancer* les conteneurs, mais utilise plus directement un moteur comme containerd, qui se trouve aussi à l’intérieur de Docker. Les images *fabriquées* avec Docker fonctionnent toujours, car elles suivent un format commun, nommé **OCI**. Comme les conteneurs de bateau : c’est le format de la boîte qui compte, pas la marque de la grue.
:::

### 2.5.2. Lequel choisir

| Ta situation                                        | Un bon choix                       |
|:----------------------------------------------------|:-----------------------------------|
| J’apprends, ou je travaille sur mon ordinateur      | Docker                             |
| Mon application a 4 morceaux, sur une machine       | Docker Compose                     |
| Je veux publier un petit site sans m’en occuper     | Un hébergeur qui gère tout         |
| J’ai des dizaines de services et beaucoup de visiteurs | Docker et Kubernetes            |

## 2.6. Ce qu’il faut retenir

- Docker résout « chez moi, ça marche » en emballant le programme **avec son décor**.
- Une **image** est le modèle, un **conteneur** est un exemplaire qui tourne.
- Un conteneur partage le **noyau** de la machine, ce qui le rend plus léger qu’une machine virtuelle.
- Un conteneur est **jetable** : les données importantes vont dans un volume.
- Kubernetes compare sans cesse **ce que tu veux** et **ce qui existe**, puis corrige.
- Docker et Kubernetes ne sont pas concurrents : l’un emballe, l’autre dirige.

## 2.7. Le vocabulaire de la page

| Mot                          | En une phrase                                                     |
|:-----------------------------|:------------------------------------------------------------------|
| **Conteneur**                | Un programme isolé, avec tout ce qu’il lui faut                   |
| **Image**                    | Le modèle figé à partir duquel on lance des conteneurs            |
| **Dockerfile**               | La recette d’une image                                            |
| **Registre**                 | Le magasin où l’on publie les images                              |
| **Volume**                   | Un stockage qui survit au conteneur                               |
| **Machine virtuelle**        | Un ordinateur complet simulé dans un autre                        |
| **Noyau**                    | Le cœur du système d’exploitation                                 |
| **Orchestrateur**            | Un programme qui dirige beaucoup de conteneurs                    |
| **Cluster**                  | Un groupe de machines dirigées ensemble                           |
| **Nœud**                     | Une machine du cluster                                            |
| **Pod**                      | La plus petite unité de Kubernetes                                |
| **Boucle de réconciliation** | Comparer le voulu et l’existant, corriger, recommencer            |

## 2.8. Quiz

1. Quelle est la différence entre une image et un conteneur ?
2. Pourquoi un conteneur démarre-t-il plus vite qu’une machine virtuelle ?
3. Que deviennent les données écrites dans un conteneur supprimé ?
4. Pourquoi compare-t-on Kubernetes à un thermostat ?
5. À quoi sert un *Service* dans Kubernetes ?
6. Faut-il choisir entre Docker et Kubernetes ?
7. Un ami veut Kubernetes pour son blog. Que lui conseilles-tu ?

### 2.8.1. Réponses

1. L’image est le modèle, comme un moule. Le conteneur est un exemplaire en marche, comme le gâteau.
2. Parce qu’il utilise le noyau déjà démarré de la machine, au lieu de lancer un système complet.
3. Elles sont perdues, sauf si elles ont été écrites dans un volume.
4. Parce qu’on lui donne le résultat voulu, et qu’il mesure et corrige en permanence pour l’obtenir.
5. À donner une adresse fixe à des pods qui changent tout le temps.
6. Non. Docker fabrique les images, Kubernetes dirige les conteneurs. Ils se complètent.
7. De commencer plus simplement : un hébergeur ou une seule machine avec Docker.
