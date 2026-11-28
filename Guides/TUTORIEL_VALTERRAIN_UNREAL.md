# ValTerrain — profil Unreal Engine

Version 1.2.0 — 20 octobre 2026. Guide complet ; le guide court « Unreal pas à pas » est aussi fourni dans la distribution.

## Choisir la destination

Lancer `Distribution/ValTerrain-1.2.0-Windows/ValTerrain/ValTerrain.exe`, puis ouvrir **Paramètres → Destination du terrain** et choisir **Unreal Engine**. Le profil NWN2 reste disponible ; les anciens projets s’ouvrent toujours dans ce profil. Pour décliner un projet existant, utiliser **Enregistrer sous** et un autre nom.

## Préparer le relief

1. Importer les dalles MNT SwissTopo ou IGN (GeoTIFF ou ASCII), comme pour NWN2. Les données d’altitude se téléchargent manuellement ; le fond cartographique se charge automatiquement et sert seulement au repérage.
2. Dans **Terrain → Utiliser toute la source**, créer une zone couvrant le relief entier. Autre possibilité : maintenir **Maj + bouton gauche**, dessiner un rectangle puis relâcher et appuyer sur **Entrée sur la carte**, ou cliquer **Créer la zone sélectionnée**. Le dessin est libre et ne dépend pas des formats NWN2. Pendant le tracé et le redimensionnement, un cartouche affiche la largeur et la hauteur en pixels source. Avec un relief géoréférencé, son étendue en mètres s’affiche aussi. Ces dimensions source sont distinctes de la résolution du PNG exporté. Les aperçus sont recalculés au relâchement pour garder le geste fluide.
3. Dans **Réglages**, choisir les **résolutions maximales X et Y**. Pour commencer, laisser **1009 sur les deux axes** ; pour un essai léger, 505 sur les deux. Ce sont des limites : ValTerrain calcule automatiquement une grille rectangulaire adaptée à l’emprise, sans dépasser ces limites. La taille réelle du PNG apparaît dans Zones et infos et dans la barre de statut. Les limites proposées sont 127, 253, 505, 1009, 2017 et 4033. Une sortie intermédiaire comme 757 est également normale : elle correspond à un nombre entier de composants Unreal.
4. Garder **Amplification du relief = 1**, **Lissage du relief = 0** et **Inverser le relief** décoché pour conserver le relief sans retouche. Un lissage facultatif de 0 à 5 pixels de sortie atténue les petites irrégularités avec un filtre gaussien sur les altitudes flottantes, avant encodage 16 bits. Il peut réduire les sommets et modifier les pentes : comparer l’aperçu, puis suivre la nouvelle fiche d’import après chaque réexport. Il n’ajoute pas de détails. Le contraste n’est pas ajouté au profil Unreal : l’amplification reste le réglage direct du dénivelé. Les réglages Unreal sont communs au projet, indépendants des réglages manuels NWN2 de chaque zone.
5. Avec une source géoréférencée en mètres, les dimensions physiques et les altitudes sont automatiques. Avec une image classique, renseigner la largeur et la profondeur de la zone, ainsi que les altitudes correspondant au noir et au blanc. Avec un TIFF d’altitude sans géoréférencement, seules les dimensions horizontales sont à renseigner. Ces valeurs décrivent la zone choisie, pas l’image entière.
6. Vérifier l’aperçu et les informations : **zone sélectionnée**, **grille exportée** et **marges ajoutées par côté**. Toute la zone est conservée. Si nécessaire, les marges prolongent les altitudes de son bord ; elles ne contiennent pas de nouvelles données réelles. L’aperçu écran utilise 8 bits pour l’affichage ; le fichier exporté conserve 16 bits.
7. Cliquer **Exporter Unreal**, choisir un emplacement, puis enregistrer aussi le projet **.vtp** pour retrouver la source, les zones et les réglages.

L’export produit trois fichiers de même nom de base : le **PNG 16 bits**, une fiche **_IMPORT_UNREAL.txt** lisible et les paramètres **_unreal.json**. Le JSON est une fiche de métadonnées ValTerrain, pas un fichier à importer dans Unreal. Le PNG seul suffit à l’import, en suivant les valeurs indiquées dans le TXT.

## Importer dans Unreal Engine sans plugin

Pour le premier essai, utiliser un niveau simple. Le tutoriel vise un Landscape unique ; les réglages avancés World Partition ne sont pas automatisés.

1. Passer en mode **Landscape**, puis choisir **Import from File**.
2. Sélectionner le PNG exporté. Si Unreal propose **Tiled Image**, répondre **Non** : on importe un seul relief. Les nouveaux noms proposés finissent par **_Unreal_relief.png**, sans dimension dans le nom, pour éviter cette confusion.
3. Choisir **Section Size = 63 quads** et **Sections per Component = 2 × 2** (4 sections).
4. Reporter **Number of Components X/Y** depuis la fiche, puis vérifier que **Overall Resolution / Résolution globale** correspond exactement aux dimensions du PNG. Modifier les sections peut changer le nombre de composants : vérifier les deux cases après cette modification.
5. Sur la ligne **Échelle / Scale**, saisir la valeur **X=Y** de la fiche : les axes X et Y liés prennent désormais la même valeur, ce qui est attendu. Saisir séparément **Échelle Z** dans la troisième case (bleue) de cette même ligne. Ces valeurs sont déjà converties pour Unreal : ne pas les multiplier à nouveau.
6. Sur la ligne **Emplacement / Location**, reporter **X = 0, Y = 0 et Z** depuis la fiche ; garder **Rotation = 0** et **Flip Y Axis désactivé**. Attention : **Emplacement Z est une position**, souvent bien plus grande que l’Échelle Z. Ne pas intervertir les deux lignes. Dans l’interface française, utiliser la virgule décimale si nécessaire. La position Z conserve les altitudes de la source, qui peuvent utiliser une référence verticale locale comme IGN69. Elle ne convertit pas ces hauteurs vers une autre référence.
7. Cliquer **Importer**, puis revenir en **Mode Sélection**. Dans l’**Organiseur**, rechercher et sélectionner **Landscape**, placer la souris dans la vue 3D puis appuyer sur **F**. Avec la vue **Perspective**, maintenir **Alt + bouton gauche** pour tourner autour. Le sol du niveau Basique reste loin en dessous des altitudes réelles ; ne pas modifier les hauteurs pour ramener le terrain sur ce sol. Ne pas ajuster séparément X et Y après l’import.

Exemple réel de Zone011 près de Vallorbe : sélection de **1800 × 839,5 m**, limites de résolution 1009 × 1009. Le PNG obtenu fait **1009 × 505**, avec **8 × 4 composants** et une seule échelle X/Y. Sa grille couvre **1800 × 900 m** : **30,25 m** sont ajoutés en haut et en bas, sans étirer la zone. Le dossier **Essai-Unreal-Proportions** contient un nouvel export de cette zone et un projet à ouvrir dans ValTerrain.

Utiliser la **nouvelle fiche** du fichier réexporté : l’interpolation change légèrement les extrêmes d’altitude, donc les anciennes valeurs Échelle Z et Emplacement Z ne doivent pas être réutilisées. Les anciennes images restent intactes mais doivent être réexportées pour bénéficier de la correction.

## Échelle et précision

L’emprise **sélectionnée** correspond à la distance entre les centres du premier et du dernier pixel sélectionné : `(largeur source − 1) × résolution source`. Une dalle de 1000 pixels à 5 m couvre donc 4995 m entre ses sommets extrêmes. Les colonnes vont vers l’est, les lignes vers le sud ; avec une rotation nulle, +X Unreal représente l’est et +Y le sud. Il n’y a pas de placement aux coordonnées géographiques mondiales.

Le nouveau profil utilise toujours un **même espacement horizontal X/Y**. Chaque composant compte 126 intervalles sur chaque axe. L’espacement est choisi pour respecter les deux limites de résolution ; chaque axe est ensuite complété au composant entier supérieur. Les marges sont centrées, déclarées dans la fiche et le JSON (`padding_m`), et échantillonnées en prolongeant la valeur du bord. La zone réelle garde ses proportions et n’est pas recadrée. Pour une sélection très étroite ou de petites limites de résolution, les marges peuvent occuper une part importante de la grille : vérifier les informations avant export et augmenter la limite sur l’axe contraignant si utile.

Les altitudes natives sont interpolées avant encodage ; elles ne passent jamais par la prévisualisation 8 bits ni par la plage NWN2 0–40. Le PNG contient des codes de 0 à 65535. Unreal utilise `(code − 32768) / 128 × Scale Z` en centimètres. ValTerrain calcule Scale Z et Location Z ensemble pour restituer les altitudes, avec une erreur d’arrondi au plus égale à un demi-niveau 16 bits. Pour les reliefs inférieurs à 1 m ou plats, la plage d’encodage minimale est 1 m sans créer de pente.

Augmenter la résolution de sortie ne crée pas de détails absents des dalles d’origine. Les pixels NoData dans une zone bloquent l’export : choisir une zone entièrement couverte, plutôt que créer des creux artificiels.

## Limites de cette première version

- Export d’un relief unique : pas de textures, bâtiments, végétation ou routes.
- Chaque zone est exportée indépendamment. Un assemblage de Landscapes raccordés demanderait une plage verticale et un quadrillage communs, non disponibles ici.
- Les images classiques 8 bits gardent leur précision d’origine, même dans un conteneur 16 bits.
- Le nouvel export SwissTopo rectangulaire a été importé et affiché par l’utilisateur dans Unreal ; ses transformations et dimensions calculées ont été vérifiées sur capture. Il ne s’agit pas d’une mesure indépendante sur le terrain. L’IGN conserve les vérifications existantes et les tests automatiques ; aucun nouvel essai avec des dalles IGN réelles dans Unreal n’est revendiqué pour cette livraison.

## Sources techniques officielles

- [Import et export de heightmaps](https://dev.epicgames.com/documentation/en-us/unreal-engine/importing-and-exporting-landscape-heightmaps-in-unreal-engine)
- [Landscape Technical Guide : dimensions et encodage vertical](https://dev.epicgames.com/documentation/en-us/unreal-engine/landscape-technical-guide-in-unreal-engine)
