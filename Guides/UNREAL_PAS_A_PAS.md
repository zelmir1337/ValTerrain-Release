# ValTerrain → Unreal : pas à pas

Version 1.2.0 — 20 octobre 2026. Un relief unique, sans plugin Unreal.

## 1. Préparer le terrain dans ValTerrain

Ouvrir **ValTerrain/ValTerrain.exe** dans le dossier extrait. Dans **Paramètres → Destination du terrain**, choisir **Unreal Engine**. Importer les dalles d’altitude SwissTopo ou IGN téléchargées manuellement. Le fond cartographique sert à se repérer ; le relief vient des dalles.

Maintenir **Maj + bouton gauche**, tracer le rectangle, puis relâcher. Le cartouche affiche les dimensions en pixels source pendant le tracé ; il affiche aussi des mètres quand l’échelle de la source est connue. Appuyer sur **Entrée avec le focus sur la carte** pour créer la zone, ou cliquer **Créer la zone sélectionnée**. **Terrain → Utiliser toute la source** sélectionne l’ensemble des dalles chargées.

## 2. Exporter

Dans **Réglages**, laisser les limites X et Y à **1009** pour commencer. La sortie sera automatiquement adaptée au rectangle, par exemple 1009 × 505. Dans **Zones et infos**, vérifier la taille réelle du PNG, la zone sélectionnée, la grille et les marges éventuelles.

Pour conserver le relief sans retouche : **Amplification = 1**, **Lissage = 0**, **Inverser** décoché. Un lissage facultatif peut atténuer les petites irrégularités. Il change le relief : comparer l’aperçu, réexporter puis toujours suivre la nouvelle fiche.

Cliquer **Exporter Unreal**. Conserver les trois fichiers ensemble : **PNG**, **_IMPORT_UNREAL.txt** et **_unreal.json**. Le PNG contient le relief ; le TXT fournit les valeurs à saisir ; le JSON est descriptif et ne s’importe pas comme une image. Enregistrer aussi le projet ValTerrain **.vtp**.

## 3. Créer un niveau dans Unreal

Dans un projet Unreal ouvert, choisir **Fichier → Nouveau niveau → Basique → Créer**. Garder l’essai dans un nouveau niveau. Dans le sélecteur en haut à gauche, passer de **Mode Sélection** à **Mode Paysage**.

Élargir le panneau **Paysage** si les libellés sont coupés. Dans **Gestion → Nouveau**, cliquer **Importer depuis un fichier**. Utiliser le bouton **…** pour choisir le PNG. Si une question **Tiled Image** apparaît, répondre **Non** : il s’agit d’une seule image.

## 4. Régler la grille

Suivre la fiche TXT produite avec ce PNG : **Taille de la section = 63 × 63**, **Sections par composant = 2 × 2**, puis **Nombre de composants X et Y** indiqués dans la fiche.

Après avoir changé les sections, vérifier les deux nombres de composants : ils peuvent avoir changé automatiquement. **Résolution globale** doit être exactement identique à la taille du PNG. Exemple : pour 1009 × 505, on utilise **8 × 4 composants**. Pour 1009 × 1009 : 8 × 8.

## 5. Saisir les hauteurs sans mélanger les lignes

Sur la ligne **Échelle**, saisir la valeur **X=Y** de la fiche. Les deux cases horizontales se suivent : c’est normal et voulu. Dans la **troisième case bleue de cette même ligne Échelle**, saisir **Scale Z** depuis la fiche.

Sur la ligne **Emplacement**, laisser **X=0 et Y=0**, puis saisir **Location Z** dans sa troisième case bleue. **Cette valeur est une position, pas une échelle.** Ne pas la recopier dans Échelle Z. Garder les trois **Rotations à 0**. Utiliser la virgule décimale si nécessaire dans l’interface française.

Ne pas recopier les nombres d’un exemple ou d’un ancien export : prendre ceux de la fiche correspondant au PNG actuel. Vérifier une dernière fois la résolution globale puis cliquer **Importer**.

## 6. Retrouver le relief dans la vue

Le terrain peut se trouver à plusieurs centaines de mètres au-dessus du sol Basique : c’est sa véritable altitude dans les données. **Ne pas changer les hauteurs pour le faire descendre sur ce sol.**

Revenir en **Mode Sélection**. Dans la recherche de l’**Organiseur**, taper **Landscape**, puis sélectionner l’objet. Placer la souris dans la vue 3D et appuyer sur **F** pour cadrer. Maintenir **Alt + bouton gauche** et bouger doucement la souris pour tourner autour. Si le terrain reste vu de profil, changer l’angle de vue plutôt que les transformations.

## 7. Vérifier et enregistrer

Dans les détails de Landscape, vérifier les rotations nulles et les trois échelles de la fiche. La grille peut comporter des marges déclarées : ces bordures prolongent les altitudes du bord et n’ajoutent pas de données réelles. Le relief est seul : ni bâtiments, ni végétation, ni textures automatiques.

Utiliser **Ctrl + S** pour enregistrer le niveau. Garder le projet ValTerrain et la fiche d’export comme références. Les réglages des prochains terrains dépendront de chaque export.
