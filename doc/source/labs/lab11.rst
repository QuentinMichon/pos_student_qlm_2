.. _lab11:

=============================================================
Portage de la gestion des LEDs dans *SO3* sur *Raspbery Pi 4*
=============================================================

:Laboratoire: lab11 (04.12.2025)
:Enseignants: Prof. Daniel Rossier / Clément Dieperink

Objectif de laboratoire
=======================

L'objectif de ce laboratoire est de porter la gestion des LEDs du périphérique *vExt*
intégrée dans *SO3* sur la plate-forme *Raspberry Pi 4*. La méthodologie est identique à celle appliquée
dans le cadre du portage sous *Linux*

Le portage de la gestion des interruptions pour la gestion des *switches* se fera dans le prochain
laboratoire.

Adaptation du *device tree* pour la *RPi4* et environnement
===========================================================

Cette étape consite à mettre à jour le *DT* de la *RPi4* dans *SO3* afin d'intégrer le périphérique *vExt*.

Le travail se fait dans le worktree *RPi4* (``~/pos25-rpi4``, branche ``wt/rpi4``), comme au :ref:`lab05`.

#. Dans le worktree *virt32*, intégrer les modifications de ``so3/`` au jeu de patches et les commiter,
    puis les récupérer dans le worktree *RPi4* :

    .. code-block:: console

       ~/pos25-virt32$ dbuild.sh updiff.sh so3
       ~/pos25-virt32$ git commit ...
       ~/pos25-virt32$ cd ../pos25-rpi4
       ~/pos25-rpi4$ git merge wt/virt32

  * L'arbre ``so3/`` est propre à chaque worktree : le *driver vExt* écrit sur *virt32* n'arrive
      dans ``~/pos25-rpi4/so3/`` que par le jeu de patches (``build/meta-so3/``), appliqué au build.

#. Vérifier dans ``build/conf/local.conf`` que la plateforme active est bien *RPi4*
    (``IB_PLATFORM ?= "rpi4"``), ainsi que la configuration et l'ITS de *SO3* choisis pour cette
    plateforme dans la section *SO3* du même fichier :

    .. code-block:: text

       IB_CONFIG:so3:rpi4     ?= "rpi4_defconfig"
       IB_TARGET_ITS:so3:rpi4 ?= "rpi4_so3"

  * Il n'est pas nécessaire de lancer ``make rpi4_defconfig`` : le build régénère le ``.config``
      à partir du *defconfig* choisi par ``IB_CONFIG:so3:rpi4`` à chaque ``build.sh so3``.

#. Compiler *SO3* pour la *RPi4*, avec les applications et le *ramfs* :

    .. code-block:: console

       ~/pos25-rpi4$ dbuild.sh build.sh bsp-so3

  * Le *ramfs* de la *RPi4* (``rootfs.fat``) est créé automatiquement par la recette ``rootfs-so3``.
  * La première compilation est plus longue : elle récupère les sources de *SO3* dans ``so3/``
      et construit la *toolchain* de l'espace utilisateur *SO3* pour ce worktree.

#. Examiner le fichier ITS ``build/meta-bsp/recipes-bsp/so3/files/its/rpi4_so3.its`` utilisé par
    ``deploy.sh bsp-so3`` et vérifier que les adresses de chargement des différents composants sont :

  * ``0x04a0'0000`` pour le *DT*
  * ``0x04c0'0000`` pour le *ramfs*
  * ``0x0100'8000`` pour le noyau

#. Porter le noeud *vExt* du *DT* *RPi4* de *Linux* dans celui de *SO3* (``so3/so3/dts/rpi4.dts``)
#. Adapter le *driver* en tenant compte de ce nouveau noeud en ajoutant une fonction d'initialisation

  * Cette fois-ci, dans *SO3*, il est demandé d'avoir **deux fonctions d'initialisation différentes**
      entre les plateformes, contrairement à l'utilisation d'une propriété dans le *DT* comme sous *Linux*
  * Cela nécessite d'avoir une chaîne compatible différente au niveau des *DT*.
  * Le *defconfig* ``rpi4_defconfig`` active déjà ``CONFIG_VEXT``, ainsi que ``CONFIG_I2C``,
      ``CONFIG_I2C_BSC`` et ``CONFIG_RPI_SENSE`` nécessaires à la carte d'extension.

#. Effectuer le déploiement des composants sur la carte SD et valider l'appel de la fonction d'initialisation

    .. code-block:: console

       ~/pos25-rpi4$ dbuild.sh build.sh so3
       ~/pos25-rpi4$ dbuild.sh deploy.sh bsp-so3

  * Le déploiement écrit l'ITB *SO3* (``rpi4.itb``) et ``uEnv.txt`` sur la partition de boot de la
      carte SD désignée par ``IB_STORAGE_DEVICE:rpi4`` (voir :ref:`lab02`).
  * Pour revenir à *Linux* : ``dbuild.sh deploy.sh bsp-linux``.

Mise en place d'*initcall* de type *postinit* dans *SO3*
========================================================

Au démarrage du système sur *RPi4*, la matrice de LEDs reste allumées. L'extinction de celles-ci nécessite l'envoi
d'une requête au bus I\ :sup:`2`\ C et de ce fait, les interruptions doivent être activées.
C'est pourquoi, une fonction de post-initialisation est requise.

#. Editer le script de linkage ``so3/so3/arch/arm32/so3.lds`` et rajouter une section dédiée aux fonctions
    de type *postinit* en suivant la convention de nommage appropriée.

  #. La nouvelle section peut être placée après la section des *initcalls* de type *postcore*

#. Compléter le fichier ``so3/so3/include/initcall.h`` avec une macro ``REGISTER_POSTINIT``, similaire à ``REGISTER_PRE_IRQ_INIT``,
    permettant l'insertion d'un pointeur de fonction dans la section d'*initcall* mise en place
    (Attention à la déclaration du type précédent la définition).
#. Editer le code du *driver vExt* afin d'enregistrer une fonction de type *postinit* qui éteindra la matrice de LEDs.

  * Il existe une fonction ``rpisense_matrix_off()`` dans la librairie *rpisense* (voir ``include/device/arch/rpisense.h``).

#. Compiler et examiner la présence de la section mise en place à l'aide de la commande suivante :

    .. code-block:: console

       ~/pos25-rpi4$ dbuild.sh build.sh so3
       ~/pos25-rpi4$ dbuild.sh arm-none-eabi-readelf -S -W so3/so3/so3

  * Sans l'option ``-W``, cette commande n'affiche que les premiers caractères du nom des sections.

#. Compléter la fonction ``post_init()`` dans le fichier ``so3/so3/kernel/main.c`` afin de parcourir
    et d'exécuter les fonctions de la section d'*initcall* dédiée aux fonctions de type *post_init*

  * S'inspirer de la fonction existante ``pre_irq_init()``.

#. Valider le fonctionnement sur la plateforme *RPi4* en constatant que les LEDs s'éteignent au démarrage.

    .. code-block:: console

       ~/pos25-rpi4$ dbuild.sh build.sh so3
       ~/pos25-rpi4$ dbuild.sh deploy.sh bsp-so3

#. Dans le fichier ``lab11.md``, expliquer le mécanisme mis en place dans cette étape.
    Comment est-ce que SO3 récupère les fonctions à exécuter lors du ``post_init`` ?
    Où sont situées ces informations dans le binaire ?

Portage de la gestion des LEDs sur *RPi4*
=========================================

Le *driver vExt* sera complété avec la gestion des LEDs. La fonction d'initialisation devra gérer la
structure privée et la fonction *callback* d'écriture sera adaptée de manière similaire à ce qui a été
fait sous *Linux*.

#. Compléter le code du *driver* avec la gestion des LEDs.

  * L'API ``rpisense`` ressemble à celle de *Linux*

#. Déployer sur la *RPi4* et tester le fonctionnement avec l'application ``vextctl``.

    .. code-block:: console

       ~/pos25-rpi4$ dbuild.sh build.sh so3
       ~/pos25-rpi4$ dbuild.sh build.sh usr-so3
       ~/pos25-rpi4$ dbuild.sh deploy.sh bsp-so3

  * ``vextctl`` est copiée dans le *ramfs*, lui-même embarqué dans l'ITB : l'ITB doit donc être
      régénérée et redéployée après chaque modification de l'application.

Rendu du laboratoire
====================

Pour rendre les laboratoires, il faut s'assurer que tout est commit et push sur GitLab.
Attention à ne commit que les modifications utiles et concernant le laboratoire !

Les modifications faites dans ``so3/`` ne sont pas suivies par git : avant de commiter, les intégrer
au jeu de patches (sous ``build/meta-so3/``), qui est commité à leur place.

.. code-block:: console

   ~/pos25-rpi4$ dbuild.sh updiff.sh so3
   ~/pos25-rpi4$ git push origin wt/rpi4

* Ne pas commiter ``build/conf/local.conf`` : la sélection de la plateforme (et
  ``IB_STORAGE_DEVICE``) est propre à chaque worktree.
* Une modification commune aux deux plateformes (*driver*, application) se reporte d'une branche
  à l'autre avec ``git merge`` ou ``git cherry-pick`` (les branches sont visibles depuis tous les
  worktrees).
