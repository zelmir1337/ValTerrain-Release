# ValTerrain — tutoriel complet

Version 1.2.0 — 20 octobre 2026. Fonctionnement commun et profil Neverwinter Nights 2 Enhanced Edition, Toolset 64 bits.

## 1. Ce que permet cette version

ValTerrain prépare un relief à partir de fichiers locaux. Le profil de destination détermine les contraintes de sortie. Deux profils sont disponibles : Neverwinter Nights 2 (NWN2) et Unreal Engine. Ce guide décrit NWN2 ; Unreal possède un guide dédié. Les exports génériques et les autres moteurs ne sont pas encore disponibles : ne pas utiliser un PNG NWN2 comme s’il s’agissait d’un export d’altitudes universel.

La chaîne est : obtenir les données → importer → repérer un lieu → placer une zone → préparer en automatique ou en manuel → exporter → importer dans le Toolset.

Les anciennes versions et les anciens projets restent utilisables. Cette version inscrit le profil NWN2 dans le fichier projet lorsqu’il est enregistré ; un ancien fichier sans cette information est lu comme un projet NWN2, sans conversion de ses sélections.

## 2. Démarrer et choisir la destination

Lancez ValTerrain.exe depuis le dossier complet de sa distribution. Gardez le dossier _internal à côté de l’exécutable ; ne copiez pas seulement le fichier .exe.

Ouvrez Paramètres → Destination du terrain : Neverwinter Nights 2. Le dialogue décrit le profil actif. Le profil Unreal Engine se sélectionne dans ce même menu ; ses formats et ses réglages sont distincts. Le profil NWN2 conserve ses contraintes lorsque cette destination est choisie.

Le profil NWN2 propose les valeurs 8, 12, 16, 24 et 32 sur chacun des axes. Les formats carrés et rectangulaires sont possibles. Le choix de format général sert au prochain placement. Une zone déjà créée conserve son propre format, même si le format général change.

## 3. Comprendre les données avant téléchargement

Un modèle numérique de terrain (MNT) décrit le sol. Un modèle numérique de surface (MNS) inclut des éléments tels que les bâtiments et la végétation. Pour retrouver le relief naturel dans notre parcours, choisissez un MNT.

Le fond cartographique est une image de repérage. Il ne fournit pas les altitudes exportées. Une frontière ou une route visible sur la carte ne prouve pas que la dalle d’altitude contient des données à cet endroit.

La résolution indique la distance entre les échantillons : 0,5 m/pixel est plus fin que 5 m/pixel. Agrandir une image ne recrée pas de détails absents. La résolution, la précision des mesures et l’échelle du rendu dans le jeu sont des notions différentes.

Les dalles d’altitude sont téléchargées manuellement par l’utilisateur puis importées depuis le disque. ValTerrain télécharge seulement le fond cartographique, ou le relit depuis son cache.

## 4. Obtenir des dalles SwissTopo

Ouvrez Aide → Télécharger les dalles SwissTopo lorsque le fournisseur actif est SwissTopo, ou consultez la [page officielle swissALTI3D](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d).

Choisissez une petite emprise, le GeoTIFF/COG et le repère suisse MN95/EPSG:2056. Pour reproduire la référence ValTerrain utilisée avec Vallorbe, utilisez des dalles à 0,5 m. SwissTopo propose également d’autres résolutions : leur emprise par pixel diffère.

Téléchargez quelques dalles adjacentes et placez-les dans un dossier dédié. Conservez leurs noms et fichiers associés. Le placement SwissTopo historique reste défini en pixels source ; il ne faut pas supposer qu’un autre pas que 0,5 m représente la même distance réelle.

## 5. Obtenir des dalles IGN françaises

Ouvrez la [fiche officielle RGE ALTI](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_RGE-ALTI), puis Ressources et liens → Téléchargements et flux. Utilisez la carte RGE ALTI portant la mention Téléchargement et sa flèche vers le bas. Les tableaux d’assemblage servent au repérage, ce ne sont pas les altitudes à importer. Ne choisissez pas MNS Correl à la place du MNT.

Pour le premier essai près de Vallorbe, Jougne appartient au Doubs : sélectionnez D025, et non D023 (Creuse). Nous avons utilisé la livraison RGE ALTI 5M, ASCII, Lambert-93/IGN69.

Si les filtres D025 + ASCII + IGNF:LAMB93-IGN69 donnent zéro résultat, retirez seulement le filtre CRS et vérifiez le nom des archives. Lors de notre contrôle, la livraison ASCII n’avait pas sa catégorie CRS renseignée, bien que son nom mentionne Lambert-93/IGN69. Ce comportement de catalogue peut évoluer ; ne remplacez pas le repère par un numéro choisi au hasard.

Le nom de la livraison utilisée est RGEALTI_2-0_5M_ASC_LAMB93-IGN69_D025_2021-01-13. Une livraison peut être une archive .7z unique ou plusieurs parties .7z.001, .002, etc. Dans ce dernier cas, récupérez toutes les parties dans le même dossier puis lancez l’extraction depuis .001 avec un outil compatible. ValTerrain charge les fichiers extraits, pas l’archive.

Dans la livraison extraite, recherchez le sous-dossier de données RGEALTI_MNT_5M_ASC_LAMB93_IGN69_D025, situé dans RGEALTI puis 1_DONNEES_LIVRAISON… . Écartez les masques qualité et les autres produits. L’exemple fourni pour le centre de Jougne est RGEALTI_FXX_0955_6635_MNT_LAMB93_IGN69.asc : recherchez 0955_6635 dans l’Explorateur, puis copiez cette dalle dans un petit dossier d’essai.

Conservez les fichiers .prj lorsqu’ils sont fournis. Pour les ASCII explicitement nommés RGEALTI/LHD et LAMB93 sans .prj, ValTerrain peut déduire le Lambert-93 et l’indique dans les informations. Un nom arbitraire sans repère connu ne suffit pas.

Commencez par quelques dalles de métropole en Lambert-93, altitudes en mètres. Les autres territoires et tous les produits de l’IGN ne sont pas annoncés compatibles. Un téléchargement du département entier ne doit pas conduire à importer toutes ses dalles à la fois.

## 6. Importer les fichiers

Pour un dossier : Fichier → Importer un dossier GeoTIFF. Malgré ce libellé historique, les .asc sont aussi acceptés. La recherche inclut les sous-dossiers : sélectionnez un dossier ne contenant que les dalles MNT utiles, sans doublons ni masques qualité.

Pour un fichier seul : Fichier → Importer une image ou un GeoTIFF. Le filtre inclut GeoTIFF .tif/.tiff et ASCII .asc. Les images classiques PNG/JPEG/BMP restent possibles, mais ne fournissent pas les mêmes métadonnées d’altitude qu’un MNT.

L’assemblage utilise les coordonnées réelles. Les dalles doivent partager leur projection en mètres, leur résolution, leurs dimensions et un quadrillage cohérent. Les rotations, chevauchements, doublons et mélanges incompatibles sont refusés. Les trous sans données restent identifiés ; une grande mosaïque peut dépasser la mémoire disponible.

Vérifiez dans Zones et infos la source, les dimensions, la projection, la résolution et la référence altimétrique connue. La projection seule ne certifie pas le fournisseur : un fichier Lambert-93 peut rester affiché GeoTIFF générique.

## 7. Se déplacer sur la carte et comprendre le fond

Molette : zoom. Glisser : déplacement. Adapter la carte ou la touche F : vue d’ensemble. F11 : carte seule. Le séparateur entre la carte et les panneaux permet de régler leur largeur. Les panneaux défilent lorsqu’ils ne tiennent pas dans l’écran.

Fond : Automatique choisit SwissTopo pour EPSG:2056 et IGN pour les données françaises compatibles. Vous pouvez sélectionner un fond ou Aucun, puis changer son opacité. Le choix du fond ne change pas les altitudes ni l’échelle de la sélection.

Un fond flou à très fort zoom est normal : il reste une image. Si le téléchargement du fond échoue, les données locales peuvent rester utilisables. Paramètres → Recharger le fond cartographique permet de réessayer. Le fond IGN impose aussi des limites d’emprise pour éviter des téléchargements et images démesurés.

Près de la frontière franco-suisse, gardez votre sélection dans les cellules qui possèdent réellement des altitudes. La carte peut couvrir des territoires où la dalle MNT sélectionnée ne fournit rien.

## 8. Placer une zone NWN2

Choisissez le format de la prochaine zone, par exemple 8×8, puis cliquez sur Placer une zone et cliquez à l’endroit souhaité. Échap annule le placement. Le mode peut rester actif pour poser plusieurs zones ; désactivez-le lorsque vous avez terminé.

Les nouvelles zones IGN sont adaptées à la résolution avec la référence SwissTopo de 0,5 m/pixel. Pour une zone 8×8, la référence sélectionne 145×145 pixels à 0,5 m, environ 72,5 m d’emprise de cellules. Sur IGN à 5 m, l’arrondi donne 15×15 cellules, environ 75 m de côté, puis le PNG est rééchantillonné vers 145×145 pixels. Cette interpolation ne crée pas de nouveaux détails.

Les anciennes zones IGN conservent leur ancien rectangle ; elles ne sont pas réduites automatiquement. Pour profiter de cette adaptation, créez une nouvelle zone avec Placer une zone. Pour dessiner une sélection libre, maintenez Maj et faites glisser le bouton gauche, puis relâchez. Validez avec Entrée lorsque la carte a le focus, Terrain → Créer une zone depuis la sélection, ou le bouton Créer la zone sélectionnée dans Zones et infos. Ctrl+Entrée est également disponible. Le rectangle choisi est conservé ; ses altitudes sont adaptées à la grille PNG du format NWN2 affiché, en automatique comme en manuel. Cette sélection libre définit sa propre emprise et son échelle, indépendamment du placement standard IGN. Vérifiez les proportions ; une sélection de proportions différentes peut être étirée vers le format de sortie. Une fois validée, la zone apparaît dans la liste ; Ctrl+S enregistre le projet. Les anciennes zones enregistrées ne sont pas converties automatiquement.

Dans Zones et infos, sélectionnez la zone à traiter. Les commandes du panneau permettent de gérer les zones. Le format enregistré de la zone active gouverne son aperçu et son export : un format général 8×8 ne transforme pas une ancienne zone 24×8.

## 9. Préparation automatique des altitudes

Pour un GeoTIFF ou un ASCII altimétrique, l’automatique est le comportement par défaut. Il travaille sur les altitudes valides de la zone et choisit une dynamique verticale adaptée, dans le profil NWN2 0–40. Ce rendu prépare le terrain pour le jeu ; il ne prétend pas exporter les mètres absolus d’origine.

L’aperçu d’origine, l’aperçu de sélection et l’aperçu NWN2 ont des rôles différents. L’aperçu NWN2 est la préparation finale utilisée pour l’export altimétrique. Il est naturellement sombre parce que 40 reste faible sur une image 8 bits pouvant aller à 255. Ne l’éclaircissez pas dans un autre logiciel avant import, sauf volonté explicite de modifier les hauteurs.

Les analyses de terrain utilisent les altitudes natives et leur résolution. Elles restent distinctes du rendu artistique choisi pour le PNG.

## 10. Réglages manuels facultatifs

Sélectionnez une zone puis l’onglet Réglages. Cochez Activer les réglages manuels. À la première activation, les valeurs sont initialisées pour reproduire l’automatique ; elles deviennent ensuite indépendantes du classement automatique.

- Altitude source minimale/maximale (m) : bornes réelles associées au bas et au haut du relief ; les valeurs extérieures sont écrêtées.
- Amplitude du relief NWN2 : écart de hauteur final. Choisir 10 au lieu de 20 change réellement le PNG, sans remise à 40 après coup.
- Plancher NWN2 : hauteur de base ; ce réglage ne crée pas de surface d’eau.
- Contraste : modifie la courbe du relief et peut produire des plateaux s’il est poussé.
- Lissage : adoucit les irrégularités, en pixels de la grille de sortie.
- Inverser : échange creux et bosses.

Le plancher et l’amplitude restent ensemble dans la plage 0–40. La valeur invalide d’une borne affiche une explication ; les derniers paramètres valides restent appliqués. Certaines petites variations disparaissent à la quantification, et lisser un plan régulier peut ne rien changer visiblement.

Décochez la case pour revenir à l’automatique, sans perdre vos valeurs manuelles. Réinitialiser sur le résultat automatique remplace ces valeurs et laisse la case cochée. Le mode et ses paramètres sont propres à chaque zone et sauvegardés dans le .vtp. Les images classiques conservent leur panneau de traitement historique, dont la calibration finale n’est pas identique à ce nouveau parcours altimétrique.

Les cellules NoData restent au plancher ; le lissage pondère les données valides. Une zone sans aucune altitude valide ne peut pas être exportée. Le manuel n’invente pas les altitudes manquantes.

## 11. Exporter pour NWN2

Sélectionnez la zone voulue puis Exporter NWN2, ou Fichier → Exporter la heightmap NWN2. Choisissez un nouveau nom et enregistrez le PNG. Les dimensions dépendent du format enregistré de la zone.

- 8 sur un axe → 145 pixels.
- 12 sur un axe → 169 pixels.
- 16 sur un axe → 193 pixels.
- 24 sur un axe → 241 pixels.
- 32 sur un axe → 289 pixels.

Exemples : 24×8 → 241×145 ; 16×32 → 193×289. Largeur et hauteur ne doivent pas être échangées entre ValTerrain et le Toolset. L’export automatique ou manuel des altitudes conserve directement l’image finale : pas de deuxième normalisation du PNG.

Enregistrez aussi votre projet avec Ctrl+S ou Enregistrer sous. Le PNG seul ne contient ni toutes les altitudes originales, ni les zones, ni leurs réglages.

## 12. Importer avec le plugin NWN2

Dans un module de test du Toolset, créez ou ouvrez une zone ayant exactement le format choisi dans ValTerrain, par exemple 24×8. Conservez votre terrain de référence avant d’importer : le plugin remplace le relief de la zone ciblée.

Ouvrez Plugins et lancez ValTerrain Import. Choisissez la zone correspondante dans la liste, utilisez la commande d’import PNG, sélectionnez le fichier et vérifiez le récapitulatif avant de confirmer. Fermez la fenêtre du plugin pour observer le terrain. Les libellés exacts peuvent varier selon la version de la DLL installée ; ces étapes décrivent le plugin local étudié.

Le plugin exige une grille de dimensions compatibles avec la zone. Il lit les niveaux du PNG comme hauteurs et ne les remet pas automatiquement dans 0–40. Cette plage relève du profil ValTerrain actuel. Les copies internes de travail du plugin ne doivent pas être prises pour une sauvegarde utilisateur ou une commande Annuler garantie.

Vérifiez relief, orientation, proportions et éclairage. Pour le manuel, comparez deux exports à amplitudes différentes dans des zones de test distinctes. Vérifiez les raccords si vous juxtaposez des zones : une normalisation ou des réglages indépendants peuvent rendre les bords différents.

La réussite du chargement du PNG ne prouve pas à elle seule une restitution à l’échelle réelle exacte. Les essais visuels réalisés sur Vallorbe, Chamonix et Jougne constituent des références pratiques, pas une validation exhaustive de tous les terrains et réglages.

## 13. Enregistrer et retrouver son travail

Le .vtp conserve les chemins des données, les rectangles des zones, leur format, leur état, les réglages, le choix du fond et le profil. Il ne remplace pas les dalles source. Si vous déplacez ou renommez les fichiers, leur chemin peut ne plus être accessible à la réouverture.

Gardez un dossier par essai et conservez les dalles originales. Enregistrez une copie avant les changements importants. Une ancienne version du programme peut ignorer les nouveaux paramètres manuels ou de profil : utilisez la version correspondante au projet.

Les préférences des fournisseurs sont communes aux projets, dans le dossier utilisateur .valterrain/providers.json. Les caches cartographiques sont séparés des dalles d’altitude et ne sont pas des sauvegardes de celles-ci.

## 14. Changer un lien de fournisseur

Paramètres → Sources et liens : choisissez SwissTopo ou IGN. L’adresse du service cartographique et la page de téléchargement manuel des altitudes sont distinctes.

Changez l’adresse, utilisez Tester la connexion, puis Enregistrer. Adresses avancées permet d’ajuster le document WMTS et le modèle d’adresse des tuiles. Annuler ne sauvegarde pas. Valeurs par défaut prépare les adresses initiales du fournisseur affiché ; confirmez avec Enregistrer pour les appliquer.

Le test vérifie un service et une tuile témoin ; il ne télécharge pas de MNT. Un changement de protocole, de couche ou de projection peut demander une adaptation de code, même si l’adresse est modifiable.

## 15. Résoudre les problèmes courants

- Aucune archive avec les filtres IGN : retirer le filtre CRS, vérifier le nom du produit et éviter MNS-Correl.
- Format 24×8 refusé malgré une zone correcte : utiliser la version qui prend le format propre à la zone ; le format général du prochain placement est indépendant.
- Dalle illisible : extraire l’archive, conserver les .prj, vérifier qu’il s’agit d’une grille MNT prise en charge et consulter le détail de l’erreur.
- Mémoire ou fond trop grand : copier seulement quelques dalles contiguës dans un dossier séparé. Ne pas importer tout un département.
- Image noire : vérifier les valeurs du PNG et la plage 0–40 avant de conclure à un échec.
- Pas de relief : vérifier la validité des altitudes, l’amplitude manuelle et le fait que le secteur soit naturellement plat.
- Zone étendue différemment entre deux sources : comparer résolution et mode de placement ; les anciennes zones restent historiques.
- Résultat différent dans le Toolset : vérifier le fichier importé, le format de zone, l’absence de retouche extérieure du PNG et la version du plugin.

## 16. Autres usages et évolutions futures

Le travail commun sur les données locales, les projets, les sélections et les analyses prépare d’autres usages. Cependant, seul le profil NWN2 est actuellement opérationnel. Les dimensions libres, l’export altimétrique flottant/16 bits, la conservation de l’altitude absolue à l’export et les profils Unreal/Unity/Godot ne sont pas livrés dans cette version.

Un futur profil devra définir ses formats, unités, emprise, orientation, plage de hauteurs et règles de NoData, puis être testé dans sa destination réelle. Il ne suffira pas de renommer le PNG NWN2. Les autres pays restent hors du développement courant ; leur utilisation manuelle pourra être étudiée ultérieurement.

## 17. Repères et ressources

Les pages des fournisseurs et les catalogues évoluent ; vérifiez les noms de produits et les indications du téléchargement au moment de votre essai.

- [SwissTopo — swissALTI3D](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d)
- [IGN — catalogue RGE ALTI](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_RGE-ALTI)
- [Géoplateforme — documentation du téléchargement](https://cartes.gouv.fr/aide/fr/guides-utilisateur/utiliser-les-services-de-la-geoplateforme/telechargement/)

Ce tutoriel décrit les fonctions livrées. Les documents de suivi consignent les tests automatiques, les vérifications réalisées dans le Toolset et celles qui restent à effectuer.


## 18. Dimensions visibles pendant la sélection

Pendant **Maj + bouton gauche et glisser**, un cartouche reste lisible dans le coin de la carte : largeur × hauteur en **pixels de la source**, puis étendue en mètres si le géoréférencement est connu. Il se met aussi à jour pendant le redimensionnement et le déplacement. Il conserve sa taille à l’écran lorsque la carte est zoomée. Les aperçus sont recalculés au relâchement de la souris. Après le tracé, **Entrée sur la carte**, le bouton **Créer la zone sélectionnée** ou le menu **Terrain → Créer une zone depuis la sélection** crée la zone.

Les pixels affichés ici décrivent le rectangle découpé dans l’image d’entrée. Le PNG NWN2 garde les dimensions imposées par le format de zone choisi : le cartouche ne change pas ces contraintes ni le moteur scientifique. Le profil Unreal possède son propre lissage facultatif ; les réglages manuels NWN2 restent indépendants.
