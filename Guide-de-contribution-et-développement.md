# 1. Structure des dossiers contenus dans le répertoire de l'application

## 1.1 Code de l'application **streamlit**

L'outil de déploiement `streamlit` fonctionne en effectuant une boucle perpétuelle sur le fichier `app.py` qui défini les différents objets d'interface graphique affichés par l'application. `Streamlit` rend disponible la variable `st.session_state` qui contient l'état de l'application. Par conséquent, les fonctions devant modifier directement cette variable doivent être définies dans le fichier `app.py`. Afin d'améliorer la lisibilité de ce fichier pour le présent projet, les autres fonctions sont définies dans d'autres fichiers : 

`app_utils.py` : Ce fichier contient les fonctions qui soutiennent le fonctionnement de l'application en convertissant des objets ou en chargeant des fichiers textes contenant la documentation par exemple. Toutes les fonctions ne modifiant pas directement `st.session_state` devraient être placées dans ce fichier. 

`defined_analyses.py` : Ce fichier importe ou re-définit toutes les fonctions de l'outil d'analyse `guitarsounds` afin qu'elles puissent être appelées par l'application `streamlit`. Les analyses sont divisées en trois catégories : "son unique", "deux sons" et "sons multiples". Par conséquent, différentes analyses sont disponibles dans l'application selon le nombre de sons téléversés par l'utilisateur. Dans le fichier `defined_analyses.py`, pour chaque catégorie trois variables sont définies sous forme de dictionnaires: 

1. Le nom des analyses, soit le nom inscrit dans la liste des analyses dans l'application.

2. Les fonctions des analyses, soit les fonctions appelées par `streamlit` afin de générer les graphiques des analyses. Certaines analyses qui permettent à l'utilisateur de modifier des paramètres, tel que l'étendue des axes dans le graphique, sont définies dans `app.py`, car elle nécessitent de modifier la variable `st.sessions_state`. 

3. Le texte d'aide des analyses lu à partir d'un fichier texte (voir la section documentation)

4. L'image d'aide des analyses qui est incluse lorsque l'aide est montrée. 

**L'ajout d'une nouvelle analyse à l'application nécessite seulement de modifier ces quatre variables pour la catégorie (single, double, multiple) à laquelle la nouvelle analyse appartient.** La fonction doit prendre comme argument un objet `guitarsounds.Sound`, voir la documentation de [guitarsounds](https://olivecha.github.io/guitarsounds/guitarsounds/analysis.html). 

## 1.2 Fichiers de déploiement **streamlit**

- Le dossier `.devcontainer` est créé par `streamlit` et défini la procédure à suivre pour installer les dépendances nécessaires au fonctionnement de l'application. Celles-ci sont indiquées dans le fichier `packages.txt`. 

- Le dossier `.streamlit` contient la configuration du projet dans le fichier `config.toml`. La seule option utilisée est de montrer les messages d'erreur au complet lorsqu'il y a un problème avec l'application. 

- Le fichier `requirements.txt` contient la liste des packages python installés dans l'environnement de déploiement `streamlit` celle-ci diffère des packages à installer pour le développement local, car les serveurs streamlit rendent disponibles des machines virtuelles Linux qui ne contiennent presque aucun package.

## 1.3 Fichiers de documentation pour l'application. 

Chaque message d'aide et d'information montré dans l'application se trouve dans un fichier texte dans le dossier `documentation`. Il n'est donc pas nécessaire de modifier le code source de l'application pour modifier les messages se trouvant dans celle-ci. 

Le dossier `documentation` contient aussi un dossier `figures` ou se trouvent toutes les figures d'aide. 

Si une nouvelle analyse est ajoutée, il est souhaitable d'ajouter son message d'aide et la figure associée au dossier `documentation`. Ceux-ci pourront donc être lus dans le fichier `defined_analyses.py`.  

## 1.4 Dossier `guitarsounds`

Le dossier `guitarsounds` contient une version modifiée et minimale du package [`guitarsounds`](https://github.com/olivecha/guitarsounds). Il serait possible d'ajouter des analyses au projet en ajoutant directement des méthodes à cette version du package `guitarsounds`. 

## 1.5 Exemple de sons

Le dossier `Example_sounds` contient des fichiers sonores pouvant être utilisés afin de tester l'application: 

- Le fichier `Wood_A5.mp3` permet de tester la conversion du format encodé `mp3`

- Le fichier `Wood_D4.wav` est un fichier `.wav` 32 bit qui est le plus simple à lire.

- Les fichiers `ongle.wav` et `peau.wav` sont des fichiers `.wav` 24 bit et requièrent le bon fonctionnement du package de conversion. Ces deux fichiers sont la même note et peuvent être utilisés pour valider les analyses comparant deux sons. 

## 1.6 Fichiers GitHub

Les fichiers `LISENCE`, `README.md` et `.gitignore` servent à configurer le répertoire pour l'application GitHub. La licence détermine ce qui peut être fait avec le projet, et apparait sur la page du répertoire. Le "readme" défini ce qui est écrit sur la page principale du projet. Le fichier `.gitignore` détermine quels fichiers et dossiers sont ignorés par l'application `git`. Il est important de le mettre à jour selon son environnement de travail afin que les fichiers temporaires et les fichiers de configuration locale ne se retrouvent pas sur le répertoire GitHub. 

# 2. Fonctionnement de l'application et développement

Au plus haut niveau dans le fichier `app.py`, l'application est divisée en quatre onglets:

1. L'onglet "Ajouter des sons" gère le transfert et l'enregistrement de sons par l'utilisateur. 

Il est possible d'enregistrer un son directement à partir de l'application. **Cette fonctionnalité peut possiblement être une source de bug pour l'application, car elle utilise un "widget" externe à `streamlit`**. L'interface d'enregistrement provient de [audiorecorder](https://github.com/theevann/streamlit-audiorecorder), un projet qui n'est pas directement maintenu par `streamlit`. Par conséquent, si les auteurs de ce projet cessent de le maintenir, il est possible que la fonctionnalité d'enregistrement devienne défectueuse. L'enregistrement est une fonctionnalité assez courante pour une application web, il est donc possible que `streamlit` l'ajoutent éventuellement comme fonctionnalité de base. 

Les utilisateurs peuvent aussi téléverser des sons avec un widget de téléchargement provenant de la librairie `streamlit`. Le téléchargement et l'enregistrement reposent sur le package python `pydub` pour gérer les différents formats de sons et la conversion vers le format "mono". C'est un package bien établi qui devrait être maintenu dans le futur. `pydub` utilise l'outil `ffmpeg` afin de décoder les formats compressés, comme les `.mp3`. **Il est donc nécessaire d'installer `ffmpeg` et de rendre l'exécutable disponible dans l'environnement de développement, dans le but de pouvoir travailler avec des formats autres que `.wav`**.

Une fois des sons dans l'application, ils sont montrés dans une liste où l'utilisateur peut leur donner des noms, les supprimer ou les télécharger, ce qui peut être utile dans le cas de sons enregistrés. 

2. L'onglet "Analyser/Comparer des sons" contient toutes les analyses pouvant être faites sur les sons téléversés

Les analyses montrées dépendent du nombre de sons téléversés (1, 2, >2). Lorsqu'une analyse est cliquée, la fonction définie dans `defined_analyses.py` est appelée sur l'objet `guitarsounds.Sound` ou `guitarsounds.SoundPack` dans le cas des sons multiples. Les analyses des signaux sonores reposent sur les librairies robustes de `numpy` et `scipy`. Puisque l'application utilise sa propre version de `guitarsounds`, des éventuelles mises à jour n'auront pas d'influence sur le bon fonctionnement. 

Les figures produites par les analyses sont tracées avec le package `matplotlib`. Afin de montrer les images dans l'application sans les sauvegarder sur le disque dur dans le serveur (cela cause des conflits entre les différentes sessions pour des utilisateurs multiples), les images sont stockées sous forme de fichiers temporaires en mémoire et lues avec le package de traitement d'image `pillow`. Il est raisonnable de s'attendre que ces packages seront bien maintenus dans le futur. 

Finalement, il est possible de générer un rapport en format "Word" à partir des figures des analyses produites. Cela se fait avec le package `python-docx` qui permet de créer des documents Word à travers python. Ce package est bien maintenu et l'application en utilise seulement des fonctionnalités rudimentaires. 

3-4. Les onglets "Aide" et "À propos" affichent des messages provenant de fichiers textes dans le dossier `documentation`.