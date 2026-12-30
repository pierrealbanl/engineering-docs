---
title: 1. Les navigateurs web
sidebar_label: 1. Les navigateurs web
sidebar_position: 1
---

# Les navigateurs web

Chrome, Firefox, Safari, Edge : tu en utilises un tous les jours. Pourtant, un navigateur est l’un des programmes les plus compliqués de ton ordinateur. En moins d’une seconde, il retrouve une machine à l’autre bout du monde, lui parle, reçoit des milliers de lignes de texte et les transforme en une page colorée sur laquelle tu peux cliquer.

Cette page raconte tout ce voyage, étape par étape.

## 1.1. À quoi sert un navigateur

> Un **navigateur web** est un programme qui va chercher des pages sur des serveurs, comprend ce qu’elles contiennent, et les dessine sur ton écran.

Imagine que tu commandes un meuble en kit. Trois choses doivent se passer :

1. Quelqu’un va **chercher** le carton à l’entrepôt.
2. Quelqu’un **lit** la notice de montage.
3. Quelqu’un **monte** le meuble dans ta chambre.

Le navigateur fait les trois. Et le point le plus important est celui-ci : **un site internet n’arrive pas chez toi sous forme d’image.** Il arrive sous forme de notice, un texte qui dit « mets un grand titre ici, une photo là, un bouton bleu en dessous ». C’est ton navigateur qui construit la page, chez toi, à chaque visite.

C’est pour cette raison qu’un même site peut s’afficher différemment sur un téléphone et sur un ordinateur : la notice est la même, mais la pièce où l’on monte le meuble n’a pas la même taille.

### 1.1.1. Les trois langages d’une page

La notice est écrite dans trois langages, qui ont chacun leur travail :

| Langage        | Son travail                         | Si la page était une maison                    |
|:---------------|:------------------------------------|:-----------------------------------------------|
| **HTML**       | Le contenu et sa structure          | Les murs, les portes, les pièces               |
| **CSS**        | L’apparence                         | La peinture, les rideaux, la place des meubles |
| **JavaScript** | Le comportement                     | L’électricité : ce qui réagit quand on appuie  |

Une page peut exister avec du HTML seul. Elle sera moche, mais lisible. Le CSS la rend belle, et JavaScript la rend vivante : un menu qui s’ouvre, un message qui arrive sans recharger la page, un jeu.

:::tip
Tu peux regarder la notice de n’importe quel site. Sur un ordinateur, fais un clic droit sur une page, puis choisis « Inspecter ». Tu peux même y changer un titre : seule *ta* copie est modifiée, le vrai site ne bouge pas. Recharge la page et tout revient.
:::

## 1.2. Ce qu’il y a dans un navigateur

Un navigateur n’est pas un seul bloc. C’est une équipe, où chacun a son métier :

| Pièce                     | Son métier                                                                    |
|:--------------------------|:------------------------------------------------------------------------------|
| **L’interface**           | Ce qui entoure la page : barre d’adresse, onglets, bouton retour, favoris     |
| **Le chef d’orchestre**   | Il fait travailler les autres pièces ensemble                                 |
| **La partie réseau**      | Elle va chercher les fichiers sur Internet                                    |
| **Le moteur de rendu**    | Il lit le HTML et le CSS, puis dessine la page                                |
| **Le moteur JavaScript**  | Il exécute les programmes contenus dans la page                               |
| **Le stockage**           | Il garde des données sur ton appareil : cookies, historique, images déjà vues |

Les deux pièces les plus importantes sont les **moteurs**. Comme pour les voitures, deux modèles différents peuvent cacher le même moteur sous le capot. On y revient dans la section 1.8.

### 1.2.1. Pourquoi un onglet qui plante ne casse pas tout

Il y a longtemps, si un seul site plantait, tout le navigateur se fermait. Aujourd’hui, un navigateur est découpé en plusieurs **processus**.

> Un **processus** est un programme en train de tourner, avec sa propre mémoire, séparée de celle des autres.

Pense à un bateau dont la coque est divisée en compartiments étanches. Si l’un prend l’eau, on ferme la porte et le bateau continue de flotter. En général, le navigateur sépare les sites les uns des autres, ce qui apporte deux avantages :

- **La solidité** : si un site plante, les autres onglets continuent.
- **La sécurité** : un site malveillant ne peut pas aller lire ce que contient l’onglet de ta messagerie.

De plus, chaque site est enfermé dans un **bac à sable** (*sandbox* en anglais). Comme un enfant qui joue dans un bac, il peut faire ce qu’il veut à l’intérieur, mais il ne peut pas en sortir pour fouiller dans tes photos ou tes documents.

Le prix à payer est la mémoire : beaucoup de compartiments, c’est beaucoup de murs à construire. Voilà pourquoi un navigateur avec 40 onglets ouverts ralentit parfois l’ordinateur.

## 1.3. Le grand voyage, vu de loin

Tu tapes `https://www.exemple.fr` et tu appuies sur Entrée. Voici tout ce qui se passe :

```mermaid
flowchart TD
    A["1. Lire l’adresse"] --> B["2. Trouver la machine : DNS"]
    B --> C["3. Se connecter à elle : TCP et TLS"]
    C --> D["4. Demander la page : HTTP"]
    D --> E["5. Recevoir le HTML"]
    E --> F["6. Comprendre : DOM et CSSOM"]
    F --> G["7. Calculer la place de chaque élément"]
    G --> H["8. Peindre et assembler"]
    H --> I["La page est à l’écran"]
```

Les étapes 1 à 5 servent à **récupérer** la page. Les étapes 6 à 8 servent à **l’interpréter et à l’afficher**. Prenons-les une par une.

## 1.4. Récupérer la page

### 1.4.1. Lire l’adresse

L’adresse d’une page s’appelle une **URL**. Elle ressemble à une adresse postale, et chaque morceau a un sens. Prenons `https://www.exemple.fr/animaux/chats?couleur=noir` :

| Morceau          | Nom                | Ce qu’il dit                                             |
|:-----------------|:-------------------|:---------------------------------------------------------|
| `https`          | Le protocole       | Dans quelle langue parler à la machine                   |
| `www.exemple.fr` | Le nom de domaine  | À quelle machine s’adresser                              |
| `/animaux/chats` | Le chemin          | Quelle page demander sur cette machine                   |
| `?couleur=noir`  | Les paramètres     | Des précisions, ici : seulement les chats noirs          |

Si tu tapes « recette de crêpes » au lieu d’une adresse, le navigateur remarque que ça n’y ressemble pas. Il envoie alors ces mots à ton moteur de recherche.

:::warning
**Navigateur et moteur de recherche sont deux choses différentes.** Chrome est un *navigateur* : le programme installé sur ton appareil. Google est un *moteur de recherche* : un site qui aide à trouver d’autres sites. La confusion est normale, car les deux viennent de la même entreprise. Tu peux très bien ouvrir Google dans Firefox.
:::

### 1.4.2. Trouver la machine grâce au DNS

Sur Internet, les machines ne se connaissent pas par leur nom, mais par un numéro : l’**adresse IP**, par exemple `203.0.113.42`. Personne n’a envie de retenir ça. On a donc inventé un annuaire.

> Le **DNS** (*Domain Name System*) est l’annuaire d’Internet. On lui donne un nom, il répond par un numéro.

C’est exactement ce que fait le carnet de contacts de ton téléphone : tu appuies sur « Mamie », et le téléphone compose le numéro.

Mais aucune machine ne pourrait tenir à elle seule un annuaire du monde entier. Le travail est donc partagé, et la question remonte de guichet en guichet :

```mermaid
sequenceDiagram
    participant N as Ton navigateur
    participant R as Résolveur DNS
    participant A as Serveur racine
    participant F as Serveur du .fr
    participant E as Serveur de exemple.fr
    N->>R: Où est www.exemple.fr ?
    R->>A: Qui s’occupe des .fr ?
    A-->>R: Demande à ce serveur
    R->>F: Qui s’occupe de exemple.fr ?
    F-->>R: Demande à celui-là
    R->>E: Où est www.exemple.fr ?
    E-->>R: 203.0.113.42
    R-->>N: 203.0.113.42
```

Le **résolveur** est souvent fourni par ton opérateur internet. C’est lui qui fait toutes les démarches à ta place.

Heureusement, ce trajet n’est pas refait à chaque fois. Le navigateur, l’ordinateur et le résolveur **notent la réponse** pendant un certain temps. Cette idée, garder une réponse sous la main pour ne pas la redemander, s’appelle un **cache**. Tu vas la croiser partout, car c’est l’une des plus utiles de l’informatique.

### 1.4.3. Se connecter à la machine

Le navigateur connaît maintenant le numéro. Il « appelle » la machine, et les deux se mettent d’accord avant de parler :

1. **« Allô, tu m’entends ? »** C’est le travail de **TCP**, une règle qui garantit que rien ne se perd en route. Les données voyagent en petits morceaux numérotés, les **paquets**. S’il en manque un, il est renvoyé.
2. **« Parlons en code secret. »** C’est le travail de **TLS**, qui rend la conversation illisible pour les curieux. C’est lui, le « s » de `https`.

La page suivante, [HTTP, HTTPS et les cookies](#/docs/web-http-https-cookies), explique tout cela en détail. On y parle aussi de HTTP/3, une version plus récente qui remplace TCP par un système plus rapide.

:::info
Pourquoi découper en paquets ? Imagine déménager une maison entière dans un seul camion géant : s’il tombe en panne, tout est bloqué. Avec 50 petites camionnettes numérotées, chacune peut prendre une route différente, et si l’une se perd, on ne renvoie que celle-là.
:::

### 1.4.4. Demander la page et recevoir la réponse

Le navigateur envoie enfin sa demande, la **requête** : « Donne-moi la page `/animaux/chats`, s’il te plaît. » Le serveur renvoie une **réponse** : un code qui dit si tout s’est bien passé (le fameux `404` signifie « introuvable »), puis le texte HTML.

Ce premier fichier n’est que le début. En le lisant, le navigateur découvre qu’il faut aussi un fichier CSS, 12 images, 3 fichiers JavaScript et une police d’écriture. **Chacun fait l’objet d’une nouvelle requête.** Afficher une seule page en demande souvent plusieurs dizaines.

Pour aller plus vite, le navigateur a deux astuces :

- **L’éclaireur.** Pendant qu’une partie du navigateur lit tranquillement la page, une autre court devant et repère les fichiers dont on aura besoin, pour les demander tout de suite.
- **Le cache.** Le logo du site n’a pas changé depuis hier ? Il est déjà sur ton disque, inutile de le redemander. C’est pour cela qu’un site s’ouvre plus vite la deuxième fois.

## 1.5. Interpréter la page

Le navigateur possède maintenant un long texte. Un texte n’est pas une page : il faut le comprendre.

### 1.5.1. Le HTML devient un arbre : le DOM

Voici un tout petit morceau de HTML :

```html
<body>
  <h1>Mes animaux</h1>
  <ul>
    <li>Un chat</li>
    <li>Un poisson</li>
  </ul>
</body>
```

Les mots entre `<` et `>` s’appellent des **balises**. Elles fonctionnent comme des boîtes : `<ul>` ouvre une boîte, `</ul>` la referme, et ce qui est entre les deux est à l’intérieur.

Des boîtes dans des boîtes, cela se dessine comme un arbre généalogique :

```mermaid
flowchart TD
    B["body"] --> H["h1 : Mes animaux"]
    B --> U["ul"]
    U --> L1["li : Un chat"]
    U --> L2["li : Un poisson"]
```

> Le **DOM** (*Document Object Model*) est l’arbre que le navigateur construit en mémoire à partir du HTML.

Pourquoi un arbre ? Parce qu’il est facile d’y retrouver quelque chose. « Le deuxième enfant de la liste » a un sens précis dans un arbre. Dans un long texte, il faudrait tout relire.

Le navigateur est aussi très tolérant. Si l’auteur a oublié de fermer une boîte, il devine ce qu’il voulait dire et continue. Il ne refuse presque jamais d’afficher une page.

### 1.5.2. Le CSS devient lui aussi un arbre : le CSSOM

Pendant ce temps, le navigateur lit les règles d’apparence :

```css
h1 { color: blue; }
li { font-size: 18px; }
```

En français : « les grands titres sont bleus, les éléments de liste font 18 pixels de haut ». Le navigateur range ces règles dans une deuxième structure, le **CSSOM**.

Parfois, deux règles se contredisent : l’une dit bleu, l’autre dit rouge. Le navigateur applique alors un règlement précis, la **cascade** : en simplifiant, la règle la plus précise gagne, et à égalité, la dernière écrite l’emporte.

### 1.5.3. JavaScript peut tout modifier

Quand le navigateur rencontre du JavaScript, il le confie au moteur JavaScript. Ce programme peut **modifier l’arbre** : ajouter une branche, en couper une, changer une couleur. C’est ainsi qu’un nouveau commentaire apparaît sans que la page se recharge.

Cela pose un problème. Si un programme peut modifier l’arbre, il est risqué de continuer à le construire en même temps. Par défaut, quand le navigateur rencontre un fichier JavaScript, il **s’arrête**, attend le fichier, l’exécute, puis reprend. Les développeurs peuvent lui dire « continue sans m’attendre », et ils ont tout intérêt à le faire.

:::info
Comment un ordinateur comprend-il JavaScript ? Il le **traduit**. Le moteur transforme le texte en une version simplifiée qu’il exécute aussitôt. Puis il observe : si un morceau est utilisé des milliers de fois, il prend le temps d’en fabriquer une version très rapide. Comme un cuisinier qui lit la recette la première fois, puis finit par la connaître par cœur. La page sur [Node.js](#/docs/serveurs-nodejs) détaille ce mécanisme.
:::

## 1.6. Afficher la page

Le navigateur sait *ce qu’il* faut montrer et *à quoi* cela ressemble. Il reste à le dessiner.

### 1.6.1. L’arbre de rendu : ne garder que le visible

Le navigateur réunit le DOM et le CSSOM en un seul arbre, qui ne contient que **ce qui sera visible**. Un menu caché, par exemple, n’y est pas.

### 1.6.2. La mise en page : où va chaque chose

Vient ensuite la **mise en page** (*layout*). Le navigateur sort sa règle et calcule la position et la taille de chaque boîte : « le titre commence à 20 pixels du bord, il mesure 600 pixels de large, donc la liste commence 80 pixels plus bas… »

> Un **pixel** est un minuscule point de couleur. Ton écran est une mosaïque de plusieurs millions de pixels.

Tout est lié : si le titre passe sur deux lignes, tout ce qui se trouve en dessous descend. C’est pourquoi redimensionner la fenêtre oblige le navigateur à refaire beaucoup de calculs.

### 1.6.3. La peinture : remplir les couleurs

Le navigateur transforme ensuite les boîtes en ordres de dessin : « remplis ce rectangle en gris, écris ce mot en bleu, pose cette photo ici ». L’ordre compte, comme en peinture : le fond d’abord, le texte ensuite, sinon le fond recouvrirait le texte.

### 1.6.4. L’assemblage : empiler les calques

Certaines parties sont dessinées sur des **calques** séparés, comme des feuilles transparentes posées les unes sur les autres. La **composition** empile ces feuilles pour former l’image finale, souvent avec l’aide de la carte graphique.

L’intérêt est énorme pour les animations. Pour faire glisser un menu, inutile de tout repeindre : on déplace simplement sa feuille transparente.

```mermaid
flowchart LR
    D["DOM"] --> R["Arbre de rendu"]
    C["CSSOM"] --> R
    R --> L["Mise en page"]
    L --> P["Peinture"]
    P --> A["Assemblage"]
    A --> E["Écran"]
```

### 1.6.5. Et on recommence, 60 fois par seconde

Une page n’est pas une photo, c’est un dessin animé. Quand tu fais défiler ou qu’un bouton s’anime, le navigateur doit fabriquer une nouvelle image. Beaucoup d’écrans en affichent 60 par seconde, ce qui laisse environ **16 millisecondes** par image. Cligner des yeux prend plus de 100 millisecondes.

Si le navigateur n’a pas fini à temps, il saute une image, et tu vois une saccade. Un site « qui rame » est très souvent un site dont le JavaScript monopolise le navigateur, au point qu’il n’a plus le temps de dessiner.

## 1.7. Ce que le navigateur fait pour te protéger

Un navigateur passe sa journée à exécuter des programmes écrits par des inconnus. Il doit donc être méfiant :

- **Le bac à sable**, déjà vu, empêche une page de toucher à tes fichiers.
- **La règle de la même origine** empêche un site de lire les données d’un autre. Le site A ne peut pas regarder ce que contient ta boîte mail ouverte à côté.
- **Les permissions** : un site doit te demander avant d’utiliser ta caméra, ton micro ou ta position.
- **Les listes noires** : si une adresse est connue pour être dangereuse, une grande page d’avertissement s’affiche.
- **Les mises à jour** : des failles sont découvertes tout le temps, et corrigées tout le temps. Un navigateur à jour est l’une des meilleures protections qui existent.

:::danger
Ces protections n’arrêtent pas tout. Aucun navigateur ne peut t’empêcher d’écrire toi-même ton mot de passe sur un faux site. Avant de saisir une information secrète, relis le nom de domaine lettre par lettre : `exemple.fr` n’est pas `exernple.fr`.
:::

### 1.7.1. Le mode navigation privée

Son nom est trompeur. La navigation privée fait une chose : quand tu fermes la fenêtre, le navigateur **oublie** l’historique et les cookies sur *ton appareil*.

Elle ne te rend pas invisible. Le site que tu visites, ton opérateur internet et le réseau de ton école peuvent toujours voir des choses. C’est une ardoise qu’on efface, pas une cape d’invisibilité.

## 1.8. Les différences entre les navigateurs

### 1.8.1. Trois grandes familles de moteurs

Il existe des dizaines de navigateurs, mais presque tous utilisent l’une de ces trois familles de moteurs :

| Navigateur                        | Moteur de rendu | Moteur JavaScript | Développé surtout par |
|:----------------------------------|:----------------|:------------------|:----------------------|
| **Chrome**                        | Blink           | V8                | Google                |
| **Edge**, **Opera**, **Brave**    | Blink           | V8                | Microsoft, Opera, Brave, sur la base de Google |
| **Firefox**                       | Gecko           | SpiderMonkey      | Mozilla               |
| **Safari**                        | WebKit          | JavaScriptCore    | Apple                 |

Chrome, Edge, Opera et Brave partagent la même base, un projet appelé **Chromium**. Son code est public : chacun peut le prendre et construire son propre navigateur autour. C’est comme plusieurs marques de voitures qui achèteraient le même moteur, puis dessineraient chacune leur carrosserie.

Ces moteurs ont même des liens de famille : Blink, celui de Google, est né en 2013 d’une copie de WebKit, celui d’Apple, qui descendait lui-même d’un projet libre plus ancien nommé KHTML.

:::info
**Sur iPhone, c’est particulier.** Pendant longtemps, Apple a obligé tous les navigateurs de l’iPhone à utiliser WebKit : Chrome sur iPhone était donc un Safari avec un autre habillage. Des lois récentes, notamment dans l’Union européenne, obligent Apple à autoriser d’autres moteurs dans certains pays, mais WebKit reste de loin le plus répandu sur iPhone.
:::

### 1.8.2. Ce qui les distingue vraiment

Si les moteurs se ressemblent, pourquoi choisir ? Parce que le reste change :

| Navigateur  | Ce qui le caractérise                                                                                  | Le revers                                                                 |
|:------------|:-------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------|
| **Chrome**  | Le plus utilisé au monde, très bien relié aux services Google, énormément d’extensions                 | Créé par une entreprise qui vit surtout de la publicité                   |
| **Firefox** | Soutenu par une fondation à but non lucratif, bloque beaucoup de pistages par défaut, moteur indépendant | Moins utilisé, donc parfois moins testé par les créateurs de sites       |
| **Safari**  | Économe en batterie sur les appareils Apple, protège bien contre le pistage                            | Réservé aux appareils Apple                                               |
| **Edge**    | Installé avec Windows, bien relié aux outils Microsoft                                                 | Propose beaucoup de services Microsoft, ce qui ne plaît pas à tous        |
| **Brave**   | Bloque publicités et pisteurs par défaut                                                               | Moins connu, avec des options qui ne servent pas à tout le monde          |

Il n’y a pas de « meilleur » navigateur, seulement celui qui convient à ce que tu cherches.

### 1.8.3. Pourquoi un site peut changer d’un navigateur à l’autre

Tous les navigateurs suivent les mêmes règles, les **standards du web**, écrits par des groupes où siègent les grandes entreprises et des experts indépendants. L’organisation la plus connue s’appelle le **W3C**.

Mais une règle, il faut encore la programmer. Donne la même recette à trois cuisiniers : les trois gâteaux se ressembleront, sans être identiques. L’un aura mis à jour sa recette plus vite, l’autre aura une petite erreur. Les développeurs testent donc leurs sites dans plusieurs navigateurs.

### 1.8.4. Pourquoi plusieurs moteurs, c’est important

Si un seul moteur existait, une seule entreprise déciderait de ce que le web a le droit de faire. C’est presque arrivé au début des années 2000 : Internet Explorer était utilisé par plus de 9 personnes sur 10, et il a très peu évolué pendant des années. C’est la concurrence de Firefox, puis de Chrome, qui a relancé les progrès.

## 1.9. Une petite histoire des navigateurs

| Année | Événement                                                                                    |
|:------|:---------------------------------------------------------------------------------------------|
| 1990  | Tim Berners-Lee crée le premier navigateur, au CERN, près de Genève                          |
| 1993  | Mosaic rend populaire l’affichage des images au milieu du texte                              |
| 1994  | Netscape Navigator conquiert le grand public                                                 |
| 1995  | Microsoft lance Internet Explorer. JavaScript naît la même année, conçu en une dizaine de jours |
| 2003  | Apple lance Safari                                                                           |
| 2004  | Firefox 1.0 sort, issu de l’héritage de Netscape                                             |
| 2008  | Google lance Chrome, avec un moteur JavaScript très rapide : V8                              |
| 2022  | Microsoft arrête Internet Explorer, remplacé par Edge                                        |

## 1.10. Ce qu’il faut retenir

- Un site arrive sous forme de **notice**, et c’est ton navigateur qui **construit** la page.
- Le HTML donne la structure, le CSS l’apparence, JavaScript le comportement.
- Pour récupérer une page : adresse, DNS, connexion, requête, réponse.
- Pour l’afficher : arbres, mise en page, peinture, assemblage.
- Chrome, Edge, Opera et Brave partagent le même moteur. Firefox et Safari ont chacun le leur.

## 1.11. Le vocabulaire de la page

| Mot             | En une phrase                                                              |
|:----------------|:---------------------------------------------------------------------------|
| **URL**         | L’adresse complète d’une page                                              |
| **DNS**         | L’annuaire qui transforme un nom en numéro                                 |
| **Adresse IP**  | Le numéro d’une machine sur le réseau                                      |
| **Paquet**      | Un petit morceau de données qui voyage sur le réseau                       |
| **Cache**       | Une copie gardée sous la main pour aller plus vite                         |
| **DOM**         | L’arbre construit à partir du HTML                                         |
| **CSSOM**       | La structure construite à partir du CSS                                    |
| **Moteur**      | La pièce du navigateur qui dessine, ou celle qui exécute JavaScript        |
| **Bac à sable** | La zone fermée dans laquelle une page est obligée de rester                |

## 1.12. Quiz

1. Un site arrive-t-il sur ton ordinateur sous forme d’image ?
2. À quoi sert le DNS ?
3. Quelle est la différence entre Chrome et Google ?
4. Pourquoi un site s’ouvre-t-il plus vite la deuxième fois ?
5. Edge et Chrome ont-ils des moteurs différents ?
6. La navigation privée te cache-t-elle des sites que tu visites ?

### 1.12.1. Réponses

1. Non. Il arrive sous forme de texte (HTML, CSS, JavaScript) et d’images séparées, et le navigateur construit la page.
2. À transformer un nom, comme `exemple.fr`, en adresse IP, le numéro de la machine.
3. Chrome est un navigateur, un programme installé sur ton appareil. Google est un moteur de recherche, un site.
4. Parce qu’une partie des fichiers est déjà dans le cache, sur ton appareil.
5. Non. Les deux utilisent Blink et V8, car ils sont construits sur Chromium.
6. Non. Elle efface seulement les traces laissées sur ton appareil quand tu fermes la fenêtre.

Page suivante : [HTTP, HTTPS et les cookies](#/docs/web-http-https-cookies).
