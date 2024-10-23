# Chronologie de développement du projet

## Été 2021 

- Développement de la première version du package python `guitarsounds` comprenant une interface graphique intégrée à Jupyter Notebook.

- Cette période de développement a fait sujet d'un rapport d'activité déposé en mai 2023. 

## Été 2022

- Ajout de nouvelles fonctionnalités au package `guitarsounds` après des tests utilisateurs.

- Création d'une ébauche d'application web afin d'effectuer une étude psychoacoustique sur l'attaque des sons de guitare.

- Écriture et publication d'un article scientifique dans le Journal of Open Source Software [1]. 

## Été 2023

- Intégration des outils d'analyse développés dans le package `guitarsounds` à la plateforme streamlit afin de rendre disponible une application web associée.

- Développement d'un outil de comparaison de sons enregistrés basé sur un classificateur à réseau de neurone pour automatiser le filtrage de sons téléversés par des utilisateurs à une banque de données de sons de guitare.

## Été 2024

- Mise en place des rétroactions obtenues après l'utilisation de l'application dans un contexte d'enseignement : Éliminer les conflits entre les sessions de multiples utilisateurs, rendre optionnelle et documenter la normalisation de sons multiples pour permettre différentes comparaisons, vulgariser les figures obtenues afin de les rendre plus accessible aux utilisateurs cibles. 

- Clarifier, documenter et nettoyer le code de l'application dans le but d'en rendre plus facile la maintenance à long terme. 

- Développement d'un outil d'enseignement interactif pour comprendre la transformée de Fourier d'un signal et la relation entre un son et son contenu fréquentiel. 

# Déclaration d'avancement scientifique

L'utilisation de méthodes d'analyse de données, plus particulièrement de traitement de signal, récemment apparues dans la littérature scientifique, par exemple que l'analyse de timbre [2], ou encore le développement d'analyses s'appliquant à des sons précis, tel que l'enveloppe logarithmique de sons de guitare [1], représente un obstacle considérable à l'étude scientifique de données obtenues expérimentalement. Le travail entrepris dans le présent projet a comme but principal de démocratiser l'analyse de données sonores obtenues dans des projets de recherche en lutherie. 

L'application web `guitarsounds` représente le point culminant du travail accompli durant quatre stages à l'institut de Lutherie Bruant. En effet, cette application rend disponible plusieurs analyses novatrices s'appliquant à des sons de guitare. Cela permet au corps enseignant et aux étudiants de l'institut de valider facilement des avancées technologiques avec des analyses quantitatives, ce qui représente un changement de paradigme considérable dans le domaine qualitatif et subjectif de la lutherie. En pratique, l'application fonctionne même sur les appareils mobiles, les luthiers peuvent donc enregistrer rapidement des instruments directement dans leur atelier et obtenir des résultats d'analyse adaptés à leur domaine en quelques secondes. L'application supporte aussi tous les formats audios, dont ceux non compressés, des sons peuvent donc être enregistrés sur un banc d'essai élaboré et téléversés aisément dans l'application. Les sons enregistrés et les résultats des analyses peuvent aussi être téléchargés afin de les conserver localement. Enfin, chaque fonctionnalité et analyse est documentée dans le détail, entre autres, afin de rendre l'application accessible aux étudiants de l'institut de lutherie. Cet ensemble de fonctionnalités représente une avancée considérable en termes de facilité d'utilisation comparativement aux environnements d'analyse de données conventionnels tel que l'interface Jupyter avec python et le langage de programmation MATLAB. 

Ensuite, le fait que l'application web soit "open source" et repose sur le package python `guitarsounds` qui l'est aussi la rend facilement extensible. Un utilisateur plus expérimenté peut définir une fonction qui effectue une nouvelle analyse en utilisant l'"API" de `guitarsounds`, qui est largement documenté, et l'ajouter à un fichier qui est à part du code principal de l'application (voir les instructions de contribution). Cette extensibilité et le soin qui a été mis sur le choix des dépendances du projet devrait assurer sa pérennité. Ceci est exacerbé par le fait que l'application est présentement utilisée comme outil de formation à l'institut de lutherie, ce qui contribue aussi à son amélioration continue, selon les besoins. 


# Références

[1] O. Chabot and L. Brillon, “guitarsounds: A Python package to visualize harmonic sounds for musical instrument design,” Journal of Open Source Software, vol. 8, no. 82, p. 4878, Feb. 2023, doi: [10.21105/joss.04878](https://doi.org/10.21105/joss.04878).

[2] Andy Pearce, Mark Plumbley, S. Saeid, T. Brookes, R. Mason, and W. Wang, “Release of timbral characterisation tools for semantically annotating non-musical content.pdf,” AudioCommons, AC-WP5-SURREY-D5.8, Jan. 2019. Accessed: Jan. 28, 2021. [Online].




