.. _lab10:

================================================
Mise en place du *driver vExt* dans *SO3/virt32*
================================================

:Laboratoire: lab10 (27.11.2026)
:Enseignants: Prof. Daniel Rossier / Luc Reveyron

Objectif de laboratoire
=======================

Ce laboratoire poursuit le portage du *driver vExt* et son application ``vextctl`` avec l'intégration
de la gestion des *switches*. Il permet de se familiariser avec la gestion des interruptions dans *SO3* qui
permet l'implémentation d'un traitement immédiat ainsi qu'un traitement différé sous forme d'un *thread*.

Dans le cadre de ce laboratoire, le portage sera effectué dans l'environnement émulé *virt32*.

Portage de la gestion des *switches* dans le *driver vExt* de *SO3*
===================================================================

Cette étape consiste à porter les éléments du *driver vExt* développé sous *Linux* concernant la
gestion des *switches* (*input*). Il s'agit notamment de mettre en place le traitement de l'interruption
en provenance du périphérique *vExt*.

* S'assurer que le fichier ``build.conf`` spécifie la bonne plate-forme.

#. Adapter la fonction d'initialisation de telle manière à enregistrer une nouvelle structure
    ``devclass`` dédiée au *switch* et compléter la structure privée.
#. Implémenter un traitement immédiat selon le code du *driver* sous *Linux* ainsi qu'un
    traitement différé. Pour l'instant, le traitement différé ne fera qu'afficher un simple message.

  * La gestion des entrées s'effectuera à l'aide d'une nouvelle entrée dans ``/dev``.
  * Dans *SO3*, l'enregistrement du traitement différé et immédiat s'effectue à l'aide de la fonction
      ``irq_bind()``.

#. Rajouter les propriétés nécessaires à la gestion de l'interruption dans le *device tree*.

  * Indiquer dans le *device tree* que le GIC est le contrôleur parent du périphérique *vExt*.

#. Compiler, déployer et valider que l'appui sur un *switch* exécute le traitement immédiat correctement.

Adaptation du *device tree* pour les *offsets* des LEDs et *switch*
===================================================================

On souhaite compléter le *device tree* afin de rajouter **trois noeuds fils** au noeud du périphérique
*vExt* : un noeud fils pour stocker l'*offset* du registre des LEDs, un pour celui des *switches*
et le dernier pour celui du contrôleur d'IRQ. La propriété ``reg`` sera utilisé pour le stockage de l'*offset*.

#. Adapter le device tree afin de décrire les trois noeuds fils ``led``, ``switch`` et ``irqctrl`` en utilisant la propriété ``reg``.

  * Considérer une cellule pour l'adresse et aucune cellule pour la taille.

#. Adapter la fonction d'initialisation afin de gérer l'accès à ces trois propriétés.
#. Adapter le reste du *driver* pour enlever toutes les utilisations en dur des *offsets*.

Interactions *user/kernel* pour la gestion des *switches*
=========================================================

La récupération du numéro du *switch* appuyé s'effectuera avec l'appel système ``read()`` avec
une suspension du *thread* jusqu'à l'appui d'un *switch*. Cette étape met en place le code du *driver*
gérant le *callback* correspondant.

La fonction devra transmettre à l'application un événement de type ``struct input_event``. Cette
structure est identique à celle de *Linux* et se trouve ``usr/lib/linux/input.h``.

#. Rajouter une variable de complétion avec son initialisation.
#. Implémenter la fonction *callback* ``read()`` qui sera invoquée depuis l'application et qui
    attend l'appui sur un *switch* à l'aide de la variable de complétion. La fonction transmettra
    l'événement de type ``struct input_event`` correspondant.
#. Compléter le traitement différé afin que celui-ci libère l'attente de la fonction *callback*
    implémentée précédemment.
#. Valider la compilation.

Portage du code d'application pour la gestion des *switches*
============================================================

L'objectif de cette étape est de reprendre l'application ``simon`` développée sous *Linux*.

#. Créer l'entrée dans ``/dev/`` associé à la structure ``devclass`` du *driver*.
#. Copier et adapter l'application ``simon``.
#. Ajouter l'application dans les ``CMakeLists.txt`` pour la compiler.
#. Valider le bon fonctionnement.

Rendu du laboratoire
====================

Pour rendre les laboratoires, il faut s'assurer que tout est commit et push sur GitLab.
Attention à ne commit que les modifications utiles et concernant le laboratoire !
Par exemple, il n'est pas nécessaire de commit les fichiers résultant de compilation
(programme, module, ...). Ne pas hésiter à ajouter des règles dans les ``.gitignore`` si besoin.

Ensuite, il faut aller sur la page GitLab de votre repo. Puis, sur le menu à gauche aller dans ``Code > Merge Requests``
et cliquer sur ``New merge request``. En français, ``merge request`` est traduit pas ``requête de fusion``.

Sélectionnez la branche ``lab10`` comme source et la branche ``dev`` comme cible.
Revérifiez les changements effectués et continuez.

Finalement, mettez ``Rendu lab10`` comme titre et ajouter ``CDieperink`` comme *Reviewer* (*Relecteur* en français)
et finalisez en appuyant sur le bouton pour créer la *merge request*.
