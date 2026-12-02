# Linux

![image linux](https://www.api.acmewebtechnology.com/wp-content/uploads/2025/08/Linux.png "Un bien beau logo !")

## Introduction
Linux (parfois nommé GNU/Linux) est un ensemble de système d'exploitation (OS) open source de type Unix, basé sur le noyau Linux créé en 1991 par **Linus Torvalds**. De nombreuses distributions Linux ont depuis vu le jour et constituent un important vecteur de popularisation du mouvement du logiciel libre.

Si, à l'origine, Linux a été développé pour les ordinateurs compatibles PC et accompagné des logiciels GNU, il n'a jamais équipé plus d'une très faible (environ 3,17 %) part des ordinateurs personnels. Mais le noyau Linux, accompagné ou non des logiciels GNU, est largement utilisé sur les serveurs, téléphones mobiles, systèmes embarqués et les superordinateurs.

À l'origine, le terme Linux ne désignait que le noyau de système d'exploitation Linux qu'on appelle le **Kernel Linux**. Puis, par métonymie, l'usage du terme Linux s'est répandu pour décrire tant le noyau Linux que le système d'exploitation au sens large, qui contenait plus de logiciels issus du projet GNU que du projet Linux. Le nom GNU/Linux a été initié par Debian à la demande de **Richard Stallman**, pour créditer à la fois les développeurs de GNU (les logiciels système) et de Linux (le noyau). Cependant, ce terme plus long n'a jamais supplanté Linux qui reste le plus répandu.

Depuis les années 2000, le noyau Linux est aussi très largement utilisé sans être accompagné de logiciels GNU. C'est notamment le cas d'Android, des images de conteneurs d'application qui utilisent une distribution minimaliste comme Alpine Linux, et des systèmes embarqués avec des commandes système simplifiées fournies par BusyBox.

## Qu'est ce que GNU ?

GNU (Gnu is Not Unix)
Linux est uniquement le noyau d'un système d'exploitation, tandis que GNU est un ensemble de logiciels, d'outils et de bibliothèques qui forment la majeure partie du système autour de ce noyau. Ensemble, ils constituent un système d'exploitation complet appelé GNU/Linux. 

|Linux|GNU|
|---|---|
|Kernel et par simplicité l'OS|ensemble des logiciels de l'OS|

Linux c'est la somme entre GNU et Linux (GNU/Linux)

## Qu'est ce que le Kernel Linux ?

Le Kernel ou noyau est le cœur du système, c'est lui qui s'occupe de fournir aux logiciels une interface de programmation pour utiliser le matériel. Le noyau porte ce nom, car à l'instar d'une graine dans sa coque, il existe au sein du système d'exploitation et contrôle toutes les fonctions principales du matériel, qu'il s'agisse d'un téléphone, d'un ordinateur portable, d'un serveur ou de tout autre type d'ordinateur. Le noyau Linux est un logiciel partiellement libre développé essentiellement en langage C par des milliers de bénévoles et salariés collaborant sur Internet.

Ses caractéristiques principales sont d'être multitâche et multi-utilisateur. Il respecte les normes POSIX ce qui en fait un digne héritier des systèmes UNIX.

Fonctions du noyau Linux
Le noyau Linux remplit quatre fonctions :

* **Gestionnaire de la mémoire** : suivi des contenus stockés, de leur emplacement et de l'espace mémoire utilisé
* **Gestionnaire des processus** : identification des processus susceptibles de solliciter le processeur, à quel moment et pour quelle durée
* **Pilote des périphériques** : médiateur/interprète entre le matériel et les processus
* **Gestionnaire des appels système et de la sécurité** : réception des demandes de service envoyées par les processus
S'il est mis en œuvre correctement, le noyau demeure invisible pour l'utilisateur et fonctionne de manière autonome dans ce qu'on appelle l'espace noyau. Il y alloue la mémoire et garde une trace de l'emplacement de stockage de chaque élément. Ce que l'utilisateur voit, notamment les navigateurs web et les fichiers, correspond à l'espace utilisateur. Ces applications interagissent avec le noyau par l'intermédiaire de l'interface des appels système.

Le principe est le suivant : le noyau est comparable à l'assistant personnel dévoué d'un grand dirigeant (le matériel). L'assistant est chargé de transmettre les messages et les demandes (les processus) émanant des salariés et du public (les utilisateurs) au dirigeant, de garder une trace des éléments enregistrés et de leur emplacement (la mémoire) ainsi que d'identifier les personnes autorisées à rencontrer le dirigeant, à quel moment et pour quelle durée.

## Qu'est ce que les normes POSIX ?

POSIX spécifie, dans dix-sept documents[3] différents, les interfaces utilisateurs et les interfaces logicielles, la ligne de commande standard et l'interface de script qu'est le Bourne shell[4]. Les autres commandes, services et utilitaires comprennent awk, echo, ed, et des centaines d'autres. Les services d'entrées/sorties de base (fichiers, terminaux, réseau) doivent être présents ; le système doit supporter certains attributs spécifiques pour les fichiers. POSIX définit aussi une interface de programmation standard, et celle-ci est prise en charge par la plupart des systèmes d'exploitation récents.

## Qu'est ce qu'Unix ?

**UNIX** est une famille de systèmes d'exploitation ouverts, multitâches et multi-utilisateurs. Unix est dérivé de l'Unix d'origine créé par AT&T, le développement de ce dernier ayant commencé dans les années 1970 au centre de recherche de Bell Labs mené par Kenneth Thompson. Il est composé d'un noyau (qui assure la gestion de la mémoire, des entrées et sorties de bas niveau, l'enchaînement des tâches), d'un interpréteur ou superviseur (le shell), et de nombreux petits utilitaires, accomplissant chacun une action spécifique, commutables entre eux (mécanisme de « redirection ») et appelés depuis la ligne de commande.
Linux ne contient aucun code provenant de UNIX, il en est juste inspiré, et complètement réécrit.
