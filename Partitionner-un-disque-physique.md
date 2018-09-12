## Ajouter un volume à un conteneur APFS

Le système Apple File System (APFS) attribue l’espace disque à la demande ; cependant, si vous le souhaitez, vous pouvez gérer manuellement l’attribution du volume APFS.

Important : par mesure de précaution, nous vous conseillons de sauvegarder vos données avant de créer une nouvelle partition sur votre appareil.

1. Choisissez Présentation > Afficher tous les appareils.

2. Sélectionnez un volume APFS existant dans la barre latérale, puis cliquez sur le bouton Ajouter un volume .

3. Saisissez un nom pour le nouveau volume APFS.

4. Cliquez sur le menu local Format puis choisissez un format.

     * APFS : Utilise le format Apple File System, recommandé pour les volumes utilisant macOS High Sierra.

     * APFS (chiffré) : Utilise le format Apple File System et chiffre la partition.

     * APFS (Sensible à la casse) : Utilise le format Apple File System et est sensible à la casse dans les noms de fichiers et de dossiers. Par exemple, les dossiers « Travail » et « TRAVAIL » sont deux dossiers différents.

     * APFS (sensible à la casse, chiffré) : Utilise le format Apple File System, est sensible à la casse dans les noms de fichiers et de dossiers et chiffre la partition. Par exemple, les dossiers « Travail » et « TRAVAIL » sont deux dossiers différents.

5. Si vous souhaitez gérer manuellement l’attribution de volume APFS, cliquez sur Options de taille et saisissez des valeurs dans les champs :

6. Taille de réserve : La taille de réserve facultative permet de garantir un espace de stockage minimum pour ce volume.

7. Taille du quota : La taille de quota facultative limite l’espace de stockage pouvant être attribué par ce volume. 

8. Cliquez sur OK lorsque vous avez terminé.

9. Cliquez sur Ajouter.

## Ajouter un volume à un appareil formaté comme Mac OS étendu, MS-DOS (FAT) ou ExFAT

Important : par mesure de précaution, nous vous conseillons de sauvegarder vos données avant de créer une nouvelle partition sur votre appareil.

1. Choisissez Présentation > Afficher tous les appareils.

2. Sélectionnez l’appareil dans la barre latérale, puis cliquez sur le bouton Partition. Les périphériques de stockage interne s’affichent dans la section Interne de la barre latérale. Les appareils externes s’affichent dans la section Externe de la barre latérale. 

Lorsque vous sélectionnez un volume sur lequel des données sont présentes, le diagramme circulaire indique une zone qui représente la quantité de données sur le volume et une zone claire représentant l’espace disponible pour un autre volume. Utilitaire de disque indique également si le volume peut être supprimé ou redimensionné.

Si un petit volume avec un astérisque s’affiche, la partition est plus petite que ce qui peut être affiché à échelle correcte dans le graphique.

3. Cliquez sur le bouton Ajouter.

4. Cliquez sur chaque volume du diagramme circulaire sur la gauche puis saisissez un nom.

   Pour les volumes MS-DOS (FAT) et ExFAT, le nom doit être de 11 caractères ou moins.

5. Saisissez la taille ou faites glisser le séparateur pour augmenter ou réduire la taille de chaque volume. Un disque physique avec deux partitions.

6. Pour chaque volume, cliquez sur le menu local Format puis choisissez un format.

   * APFS : Utilise le format Apple File System, recommandé pour les volumes utilisant macOS High Sierra.

   * APFS (chiffré) : Utilise le format Apple File System et chiffre la partition.

   * APFS (Sensible à la casse) : Utilise le format Apple File System et est sensible à la casse dans les noms de fichiers et de dossiers. Par exemple, les dossiers « Travail » et « TRAVAIL » sont deux dossiers différents.

   * APFS (sensible à la casse, chiffré) : Utilise le format Apple File System, est sensible à la casse dans les noms de fichiers et de dossiers et chiffre la partition. Par exemple, les dossiers « Travail » et « TRAVAIL » sont deux dossiers différents.

   * Mac OS étendu (journalisé) : Utilise le format Mac (journalisé HFS Plus) afin de protéger l’intégrité du système de fichiers hiérarchisé.

   * Mac OS étendu (journalisé, chiffré) : Utilise le format Mac, exige un mot de passe et chiffre la partition.

   * Mac OS étendu (sensible à la casse, journalisé) : Utilise le format Mac et est sensible à la casse des noms de fichiers et de dossiers. Par exemple, les dossiers « Travail » et « TRAVAIL » sont deux dossiers différents.

   * Mac OS étendu (sensible à la casse, journalisé, chiffré) : Utilise le format Mac, est sensible à la casse des noms de dossier, exige un mot de passe et chiffre le volume.

   * MS-DOS (FAT) : Utilisez ce format pour les volumes Windows de 32 Go ou moins.

   * ExFAT : Utilisez ce format pour les volumes Windows de plus de 32 Go.

7. Cliquez sur Appliquer.

   Cliquez sur Afficher les détails pour voir toutes les étapes de la création d’un volume.

8. Une fois qu’Utilitaire de disque a terminé de créer les volumes, cliquez sur OK.

Après avoir partitionné un périphérique de stockage, une icône apparaît pour chaque volume dans les barres latérales d’Utilitaire de disque et du Finder.

## Agrandir un volume formaté comme Mac OS étendu, MS-DOS (FAT) ou ExFAT

Si vous avez plusieurs volumes formatés comme Mac OS étendu, MS-DOS (FAT) ou ExFAT sur un appareil et que l’un deux est à court d’espace, vous pouvez peut-être l’agrandir sans perdre aucun des fichiers qu’il contient.

Pour agrandir un volume, vous devez supprimer le volume qui le suit sur l’appareil, puis déplacer le point de sortie du volume que vous souhaitez agrandir dans l’espace ainsi libéré. Vous ne pouvez pas agrandir le dernier volume d’un appareil.

AVERTISSEMENT : si vous supprimez un volume, toutes ses données sont effacées. Assurez-vous de sauvegarder vos données avant de commencer.

1. Choisissez Présentation > Afficher tous les appareils.

2. Dans la barre latérale, sélectionnez l’appareil contenant le volume à agrandir puis cliquez sur le bouton Partition. 

3. Dans le diagramme circulaire sur la gauche, sélectionnez le volume à supprimer puis cliquez sur le bouton Supprimer .

4. Cliquez sur Appliquer. Le volume est supprimé, reformaté et tout l’espace libre est assigné au volume précédent.

5. Cliquez sur OK.

## Effacer et repartitionner un appareil

Vous pouvez effacer tous les volumes d’un appareil et en créer de nouveaux. Par exemple, vous pouvez modifier le tableau de partition d’un périphérique de stockage USB, Thunderbolt ou autre d’Enregistrement de démarrage principal en tableau de partition GUID. Si vous souhaitez simplement effacer un volume, consultez la rubrique Effacer un volume.

AVERTISSEMENT : l’effacement et le partitionnement d’un appareil détruisent toutes les données de tous les volumes de l’appareil.

1. Choisissez Présentation > Afficher tous les appareils.

2. Dans la barre latérale, sélectionnez l’appareil que vous souhaitez effacer et repartitionner, puis cliquez sur le bouton Effacer.

Remarque : vous ne pouvez pas effacer l’appareil contenant votre volume de démarrage.

3. Saisissez un nom pour le volume initial.

4. Cliquez sur le menu local Tableau puis choisissez un format pour la partition initiale.

Pour les partitions MS-DOS et ExFAT, le nom doit être de 11 caractères au maximum.

   * Tableau de partition GUID : Utilisé pour tous les ordinateurs Mac à processeur Intel.

   * Enregistrement de démarrage principal : Utilisé pour les partitions Windows qui seront au format MS-DOS (FAT) ou ExFAT.

   * Table de partition Apple : Utilisé pour la compatibilité avec des ordinateurs Mac plus anciens à processeurs PowerPC.

5. Cliquez sur Effacer, puis sur OK.

> source : Apple.com