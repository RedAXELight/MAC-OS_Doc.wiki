## Apple File System (APFS)

Le format Apple File System (APFS), le système de fichiers par défaut pour les ordinateurs Mac avec des disques SSD, est doté d’un chiffrement robuste, du partage d’espace, de la capture d’instantanés, du dimensionnement rapide de répertoires et d’un fonctionnement radicalement amélioré. Bien que l’APFS soit optimisé pour le stockage Flash/SSD utilisé dans les ordinateurs Mac récents, il peut également être utilisé avec les anciens systèmes dotés de lecteurs de disques durs traditionnels et de stockage externe à connexion directe. macOS High Sierra prend en charge l’APFS pour les volumes démarrables ou les volumes de données.

L’APFS alloue de l’espace disque dans un conteneur à la demande. L’espace libre du disque est partagé et peut être attribué à tout volume individuel selon les besoins. Si vous le souhaitez, vous pouvez indiquer la taille de la réserve et celle du quota de chaque volume. Chaque volume utilise uniquement une partie du conteneur global, de sorte que l’espace disponible est la taille totale du conteneur, moins la taille de tous les volumes dans le conteneur.

Chaque volume au sein d’un conteneur APFS peut disposer de son propre format APFS : APFS, APFS (chiffré), APFS (sensible à la casse) ou APFS (sensible à la casse, chiffré).

## Mac OS étendu, MS-DOS (FAT) et ExFAT

Les volumes peuvent également être formatés aux formats Mac OS étendu (le système de fichiers qui existait sous macOS Sierra et antérieur), MS-DOS (FAT) ou ExFAT.
La fenêtre Utilitaire de disque affichant un volume Mac OS étendu.

L’appareil doit contenir au moins un volume avec des données. Pour obtenir des instructions, consultez la rubrique Ajouter un volume à un appareil formaté comme Mac OS étendu, MS-DOS (FAT) ou ExFAT. Si un volume au format Mac OS étendu ne dispose pas de suffisamment d’espace disque disponible, vous pouvez l’agrandir.

> Source : Apple.com