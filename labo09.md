# Laboratoire 09 — Mise en place du driver vExt dans SO3/virt32

## 9.3 — Parsing du device tree et remplissage de `dev_t`

### Vue d'ensemble

L'initialisation des périphériques est lancée par `devices_init()` (`devices/device.c`).
Quelques sous-systèmes sont initialisés « en dur », sans passer par le DT (`irq_init()`,
`serial_init()`, `timer_dev_init()`, éventuellement `ramdev_init()`). Tous les autres
drivers sont initialisés par `parse_dtb(__fdt_addr)`, où `__fdt_addr` est l'adresse du
DTB en mémoire, transmise par U-Boot au démarrage.

```
devices_init()
 ├─ irq_init(), serial_init(), timer_dev_init()
 └─ parse_dtb(__fdt_addr)
     ├─ 1. indexation des drivers enregistrés (core / postcore) dans une hashmap
     ├─ 2. parcours du DT nœud par nœud (get_dev_info) -> remplissage d'un dev_t
     ├─ 3. filtrage : status == "ok" et compatible connu
     └─ 4. appel de init(dev, dev->offset_dts), niveau core puis postcore
```

### 1. Indexation des drivers

Un driver s'enregistre avec la macro `REGISTER_DRIVER_CORE(compat, init)` ou
`REGISTER_DRIVER_POSTCORE(compat, init)` (`include/device/driver.h`). La macro place une
structure `driver_initcall_t { compatible, init }` dans une *linker list*, une section
dédiée du binaire, propre à chaque niveau (`core` ou `postcore`). Comme SO3 n'a pas de
modules chargeables, tous les drivers sont liés statiquement.

`parse_dtb()` récupère le début et le nombre d'entrées de chaque liste
(`ll_entry_start` / `ll_entry_count`). Il insère ensuite chaque driver dans une
**hashmap** dont la clé est la chaîne `compatible` et la valeur une
`struct driver_match { init, level }`. On obtient ainsi une recherche en O(1) par nœud :
le parsing complet est en O(N + M) au lieu de O(N × M) avec deux boucles imbriquées.

Les drivers `postcore` sont insérés avant les drivers `core`. Comme `hashmap_put()`
écrase une clé déjà présente, un compatible défini aux deux niveaux est finalement
associé au driver `core`, qui garde la priorité.

### 2. Parcours du DT et remplissage de `dev_t`

`parse_dtb()` appelle `get_dev_info(fdt_addr, offset, "*", dev)` (`devices/fdt.c`) en
boucle. Le joker `"*"` fait avancer au nœud suivant (`fdt_next_node()`), quel que soit
son compatible. La fonction retourne l'offset du nœud trouvé, ou `-1` à la fin de
l'arbre.

Pour chaque nœud, `get_dev_info()` :

1. remet la structure à zéro avec `init_dev_info()` (`memset`, `status = STATUS_UNKNOWN`,
   `offset_dts = -1`, `parent = NULL`) ;
2. remplit les champs suivants de `dev_t` :

| Champ             | Contenu                                                                 |
|-------------------|-------------------------------------------------------------------------|
| `offset_dts`      | offset du nœud dans le blob DTB (référence pour relire ses propriétés) |
| `fdt`             | adresse du DTB                                                         |
| `compatible`      | propriété `compatible` (`fdt_getprop`)                                 |
| `nodename`        | nom du nœud (`fdt_get_name`), par exemple `vext@08804000`              |
| `parent`          | nœud parent, déduit de la profondeur (`depth`) dans l'arbre            |
| `status`          | `STATUS_INIT_PENDING`                                                  |
| `driver_data`     | laissé à `NULL` ; rempli plus tard par le driver (`dev_set_drvdata`)   |

Remarques :

- **La propriété `reg` n'est pas parsée dans `dev_t`.** La structure ne contient ni
  adresse physique ni taille. C'est le driver qui, dans sa fonction d'initialisation,
  relit lui-même son nœud à partir de `fdt_offset` (identique à `dev->offset_dts`) pour
  obtenir `reg`, puis mappe la zone d'I/O.
- **Le `status` lu dans le DT est écrasé.** `get_dev_info()` lit bien `"ok"` /
  `"disabled"`, mais la ligne suivante remet toujours
  `status = STATUS_INIT_PENDING`. Le filtrage réel est donc fait dans `parse_dtb()` par
  `fdt_device_is_available()`.
- La profondeur des sous-nœuds est limitée (`MAX_SUBNODE`) : au-delà, le noyau panique
  avec `BUG()`.

### 3. Filtrage et association au driver

Pour chaque nœud retourné, `parse_dtb()` :

1. vérifie la disponibilité avec `fdt_device_is_available()`, qui relit la propriété
   `status`. Seul `"ok"` est accepté : un nœud `"disabled"` **ou sans propriété
   `status`** est ignoré ;
2. cherche `dev->compatible` dans la hashmap. Si aucun driver ne correspond, le nœud est
   ignoré ;
3. sinon, ajoute le `dev_t` à la liste `pending[level]` correspondant au niveau du driver
   et alloue un nouveau `dev_t` pour le nœud suivant.

Un seul buffer de travail sert à examiner tous les nœuds. Il n'est conservé que lorsqu'un
driver correspond, et le dernier buffer inutilisé est libéré à la fin du parcours.

### 4. Appel de la fonction d'initialisation (équivalent de `probe`)

Les listes `pending` sont ensuite parcourues niveau par niveau (`CORE` puis `POSTCORE`),
dans l'ordre du DT à l'intérieur d'un même niveau :

```c
ret = match->init(dev, dev->offset_dts);
BUG_ON(ret);
dev->status = STATUS_INITIALIZED;
```

Le driver reçoit donc :

- `dev` : le `dev_t` rempli comme décrit plus haut ;
- `fdt_offset` : l'offset de son nœud, qui lui permet de lire ses propriétés propres
  (`reg`, `interrupts`, sous-nœuds…).

La fonction d'initialisation doit retourner `0` : toute autre valeur déclenche
`BUG_ON(ret)` et le noyau panique au démarrage. Une fois initialisé, le `dev_t` est
déplacé dans la liste globale `devices`, où il peut être retrouvé avec
`find_device(compat)`.

### Lien avec les entrées de `/dev`

Dans sa fonction d'initialisation, le driver appelle
`devclass_register(dev, &devclass)`, qui ajoute sa `struct devclass` (classe, plage
d'identifiants `id_start..id_end`, type VFS, `file_operations`) à la liste
`registered_dev`.

À l'ouverture d'un fichier comme `/dev/vext_led3`, `devclass_by_filename()` sépare le
nom de classe (`vext_led`) du numéro (`3`). Il cherche ensuite le devclass dont la classe
correspond et dont la plage contient ce numéro, puis renvoie ses `fops`. Dans les
callbacks, `devclass_fd_to_id(fd)` permet de retrouver le numéro. Un seul devclass avec
`id_start = 0` et `id_end = 4` suffit donc à exposer `/dev/vext_led0` à
`/dev/vext_led4`.

### Application au driver vExt

Le nœud ajouté dans `so3/so3/dts/virt32.dts` :

```dts
vext@08804000 {
	#address-cells = <1>;
	#size-cells = <0>;

	compatible = "virt32,vext";
	reg = <0x08804000 0x1000>;

	status = "ok";
};
```

- `reg` : la racine de `virt32.dts` déclare `#address-cells = <1>` et
  `#size-cells = <1>`. `reg` contient donc un mot pour l'adresse physique de base
  (`0x08804000`, adresse de `VIRT_VEXT` dans le patch QEMU) et un mot pour la taille
  de la zone (`0x1000`, soit 4 Ko). Sur `virt64.dts`, la racine utilise deux mots par
  adresse et par taille : `<0x0 0x08804000 0x0 0x1000>`.
- `compatible` : il doit être identique à la chaîne passée à `REGISTER_DRIVER_*` dans
  `vext.c`, sans quoi le nœud est ignoré lors du matching.
- `status = "ok"` est indispensable pour passer `fdt_device_is_available()`.
- `#address-cells` / `#size-cells` du nœud `vext` décrivent le format de ses futurs
  sous-nœuds (LEDs, switchs), qui seront ajoutés au lab10.

## 9.3 — Fichier ITS `virt32_so3.its`

> Le fichier se trouve en réalité dans
> `build/meta-bsp/recipes-bsp/so3/files/its/virt32_so3.its`. Le chemin
> `files/0001-so3-6.2.4-r0/` indiqué dans l'énoncé n'existe pas dans le dépôt.

Un fichier ITS (*Image Tree Source*) suit la syntaxe d'un device tree. Il décrit une
image FIT (*Flattened Image Tree*) : un conteneur unique, l'ITB, qui regroupe plusieurs
binaires (noyau, DTB, ramfs) avec leurs métadonnées. `mkimage -f` le compile en ITB.
U-Boot charge ensuite l'ITB en mémoire (`uEnv.txt` : `load virtio 0 0x70000000 virt32.itb`)
puis le démarre avec `bootm 0x70000000`. `bootm` copie chaque image à son adresse `load`,
passe l'adresse du DTB au noyau et saute à l'adresse `entry`.

### Adresses de chargement

| Image      | Fichier source  | `load`       | Taille                    | Fin           |
|------------|-----------------|--------------|---------------------------|---------------|
| `so3`      | `so3.bin`       | `0x41008000` | 258 136 o (≈ 252 Kio)     | `0x41047058`  |
| `fdt`      | `virt32.dtb`    | `0x44a00000` | 1 804 o                   | `0x44a0070c`  |
| `ramfs`    | `rootfs.fat`    | `0x44c00000` | 34 603 008 o (= 33 Mio)   | `0x46d00000`  |
| (ITB)      | `virt32.itb`    | `0x70000000` | 34 864 836 o (≈ 33,2 Mio) | `≈ 0x72140000`|

Le noyau a aussi `entry = 0x41008000` : c'est l'adresse à laquelle U-Boot saute après
la copie.

Pourquoi ces zones ne se chevauchent pas :

- **Toutes les images tiennent dans la RAM de SO3.** La RAM de la machine QEMU `virt`
  commence à `0x40000000`. Le nœud `memory` du DT de SO3 déclare
  `reg = <0x41000000 0x20000000>`, soit 512 Mio de `0x41000000` à `0x61000000`. Les trois
  images se trouvent dans cette plage.
- **Noyau.** Il est placé à `0x41000000 + 0x8000`. Ce décalage de 32 Kio en début de RAM
  est une convention ARM historique (le *text offset*) : il laisse de la place devant le
  noyau, par exemple pour les tables de pages initiales. Le binaire ne fait que
  ≈ 252 Kio. Même en ajoutant ce qui n'est pas dans `so3.bin` (BSS, pile de démarrage),
  il reste environ 58 Mio (`0x44a00000 - 0x41047058 ≈ 0x39B8000`) avant le DTB.
- **DTB.** Il fait moins de 2 Kio et dispose de 2 Mio (`0x44c00000 - 0x44a00000`) avant le
  ramfs. Cette marge permet aussi à U-Boot d'agrandir le DTB lorsqu'il y ajoute le nœud
  `/chosen`.
- **Ramfs.** Il occupe 33 Mio, de `0x44c00000` à `0x46d00000`, et se termine donc bien
  avant la fin de la RAM de SO3 (`0x61000000`).
- **L'ITB elle-même** est chargée par U-Boot à `0x70000000`, donc au-dessus de toutes les
  adresses de destination. Pendant `bootm`, les copies depuis l'ITB vers les adresses
  `load` n'écrasent jamais les données sources. L'ITB est en outre hors de la plage
  mémoire gérée par SO3, qui ne risque pas de la réutiliser pendant le démarrage.
- `uEnv.txt` fixe `fdt_high=ffffffff` et `initrd_high=ffffffff`. U-Boot ne déplace donc
  ni le DTB ni le ramfs : ils restent exactement aux adresses `load` de l'ITS. Au
  `bootm`, U-Boot inscrit l'emplacement du ramfs dans le DTB
  (`/chosen/linux,initrd-start` et `linux,initrd-end`). C'est ce que lit
  `get_ramdev()` dans `devices/ramdev/ramdev.c` pour retrouver le ramfs.

Si le ramfs grossit (ajout d'applications), il reste environ 450 Mio avant
`0x61000000`. Le noyau ne doit cependant pas dépasser `0x44a00000`.

### Nœud `configurations` et propriété `default`

```dts
configurations {
	default = "so3_ramfs";

	so3_ramfs {
		description = "SO3 kernel image including device tree";
		kernel = "so3";
		fdt = "fdt";
		ramdisk = "ramfs";
	};
};
```

Une configuration associe des images du nœud `images` : quel noyau, quel DTB, quel
ramdisk. Une même ITB peut contenir plusieurs configurations. La propriété `default`
désigne celle qu'utilise U-Boot lorsque `bootm` ne précise rien
(`bootm 0x70000000`).

Pour ajouter une seconde configuration sans ramfs, il suffit d'ajouter un nœud qui omet
la propriété `ramdisk` :

```dts
configurations {
	default = "so3_ramfs";

	so3_ramfs {
		description = "SO3 kernel image including device tree";
		kernel = "so3";
		fdt = "fdt";
		ramdisk = "ramfs";
	};

	so3_noramfs {
		description = "SO3 kernel and device tree, without ramfs";
		kernel = "so3";
		fdt = "fdt";
	};
};
```

On la sélectionne au démarrage avec la syntaxe FIT `<adresse>#<configuration>` :
`bootm 0x70000000#so3_noramfs`, ou en changeant `default`. L'image `ramfs` reste alors
incluse dans l'ITB, sans être chargée. Pour réduire l'ITB, on peut retirer l'image du
nœud `images` dans un ITS dédié. Sans ramfs, SO3 doit trouver son rootfs ailleurs, par
exemple sur la carte SD via le driver MMC (`CONFIG_MMC`, désactivé dans
`virt32_fb_defconfig`).

### Résolution de `${IB_SO3_PATH}` et `${IB_ROOTFS_PATH}`

Les chemins `${...}` de l'ITS ne sont compris ni par `dtc` ni par `mkimage`. Ce sont des
**marqueurs textuels** que le système de build (bitbake) remplace avant la compilation de
l'ITB.

1. **Définition des variables bitbake :**
   - `IB_DIR = "${TOPDIR}/.."` (`build/meta/conf/bitbake.conf`). `TOPDIR` est le
     répertoire `build/`, donc `IB_DIR` est la racine du dépôt.
   - `IB_SO3_PATH = "${IB_DIR}/so3"` (`build/meta-so3/classes/so3.bbclass`, avec une
     valeur par défaut identique en `?=` dans `build/meta-bsp/classes/bsp.bbclass`).
   - `IB_ROOTFS_PATH:so3 = "${IB_DIR}/so3/rootfs"` (`build/conf/local.conf`). Le
     suffixe `:so3` est un *override* bitbake : cette valeur ne s'applique que si `so3`
     fait partie de `OVERRIDES`. C'est le cas dans la recette `bsp-so3_1.0.0.bb`, qui
     déclare `OVERRIDES:append = ":so3"`. Pour la recette Linux,
     `IB_ROOTFS_PATH:linux` donne `linux/rootfs`.
   - `IB_ITB_PATH:so3 = "${IB_DIR}/so3/images"` (`bsp.bbclass`).

2. **Rendu de l'ITS (`do_render_its`, `bsp.bbclass`)** : avant `do_itb`, la fonction
   Python `bsp_render_its_py()` lit le modèle
   `build/meta-bsp/recipes-bsp/so3/files/its/virt32_so3.its` (`IB_ITS_SRC`). Elle
   remplace chaque marqueur (`${IB_SO3_PATH}`, `${IB_ROOTFS_PATH}`, `${IB_AVZ_PATH}`,
   `${IB_LINUX_PATH}`, `${IB_PLATFORM}`) par la valeur de la variable bitbake
   correspondante, puis écrit le résultat dans `so3/images/virt32_so3.its`. On peut y
   voir les chemins absolus, par exemple
   `/incbin/("<racine>/so3/so3/so3.bin")` et `/incbin/("<racine>/so3/rootfs/rootfs.fat")`.

3. **Compilation (`do_itb`)** : `mkimage -f so3/images/virt32_so3.its
   so3/images/virt32_so3.itb`. Le modèle est choisi par
   `IB_TARGET_ITS:so3:virt32 = "virt32_so3"` dans `local.conf`. Les directives
   `/incbin/` intègrent le contenu binaire des fichiers dans l'ITB.

4. **Déploiement (`do_deploy`)** : `__deploy_arm_common()` copie l'ITB et `uEnv.txt`
   sur la partition de boot (`p1`) de `filesystem/sdcard.img.virt32`, où U-Boot la
   charge sous le nom `virt32.itb`.

Le rendu se fait au moment du build, et non au parsing de bitbake. C'est pourquoi la
recette utilise des classes de caractères (`[$][{]...[}]`) dans la version shell
`bsp_render_its()` : sans elles, bitbake développerait lui-même les `${...}` en lisant
la recette.