# ValTerrain 1.2.1 — notes de version

20 octobre 2026 — Windows — David Dupuis.

## Nouveautés

- Dimensions visibles en pixels source pendant le tracé, le redimensionnement et le déplacement d’une sélection libre, sur les deux profils. Étendue en mètres quand elle est connue. Cartouche indépendant du zoom.
- Mise à jour des aperçus au relâchement de la souris pour garder le tracé fluide.
- Lissage Unreal facultatif, de 0 à 5 pixels de sortie, appliqué aux altitudes flottantes avant l’encodage 16 bits. Zéro par défaut préserve le résultat précédent. Amplification et inversion restent disponibles ; aucun contraste ajouté au profil métrique Unreal.
- Export Unreal rectangulaire avec pas X/Y identique, emprise entière et marges déclarées ; fiche d’import distinguant Échelle Z et Emplacement Z. Le nom proposé évite les dimensions interprétables comme des indices de tuiles.
- Guide Unreal court en sept étapes, deux guides complets à jour et accueil hors connexion.
- Dossier de distribution et ZIP regroupant l’application, ses ressources, les guides et la DLL NWN2 Toolset 64 bits existante, sans projets personnels ni dalles.

## Compatibilité

Les anciens projets sans profil restent en NWN2. Les anciens projets Unreal sans champ de lissage utilisent 0. Les réglages NWN2 et Unreal sont indépendants ; le moteur scientifique NWN2 et le plugin C# n’ont pas été modifiés.

La DLL fournie est la compilation Release existante ValTerrainPlugin 1.0.0.0 pour NWN2 Enhanced Edition, Toolset 64 bits. Elle n’a pas été recompilée pour cette livraison. Si votre installation actuelle fonctionne, conservez-la. Aucun plugin n’est nécessaire pour Unreal.

## Vérifications et limites

Le parcours SwissTopo → NWN2 a été testé par l’utilisateur. Le nouvel export SwissTopo rectangulaire a été importé et affiché dans Unreal ; les transformations et les dimensions calculées ont été vérifiées sur capture. Ces observations ne constituent pas une mesure indépendante des distances ou une validation des collisions et des raccords.

Pour l’IGN, la lecture et les tests existants sont conservés. À la demande de l’utilisateur, aucun nouvel essai de bout en bout avec des dalles IGN réelles dans Unreal n’est exigé pour cette livraison, ces fichiers n’étant plus disponibles. Il ne faut pas annoncer cet essai comme réalisé.

Le lissage est une retouche facultative : il atténue les détails et peut modifier les extrema. Il ne crée pas de précision nouvelle. Toute modification du relief impose de suivre la nouvelle fiche d’import produite avec le PNG.

Export d’un Landscape individuel : pas de textures, bâtiments ou végétation automatiques ; pas d’assemblage garanti de terrains raccordés. Les dalles d’altitude restent à télécharger manuellement. Le fond cartographique sert au repérage.

Les résultats des contrôles de cette livraison sont consignés dans le suivi de développement du projet ; le manifeste SHA-256 permet de vérifier l’intégrité du dossier fourni.


## Contrôles de la livraison 1.2.0

442 tests réussis. Contrôles des gestes réels de sélection pour NWN2 et Unreal, des dimensions et de la fluidité, du lissage et de son enregistrement. À lissage zéro, référence PNG 1.1.1 inchangée. Exports SwissTopo NWN2 24×8 automatique et manuel identiques à la version précédente ; 57 empreintes de sources scientifiques et plugin conservées. Les détails sont dans le suivi du projet.


## Correctif 1.2.1 — Aide lisible sur petit écran

Le guide rapide utilise désormais une fenêtre redimensionnable avec défilement vertical et retour à la ligne. Les guides suivent les changements d’écran et de mise à l’échelle Windows. Le bouton Fermer reste hors de la zone de texte défilante. Aucun traitement de relief ni format de projet modifié. La distribution 1.2.0 est conservée.
