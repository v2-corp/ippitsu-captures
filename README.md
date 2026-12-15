# Captures d'Ippitsu

Planches et captures d'écran d'Ippitsu, publiques pour pouvoir les partager par lien (ChatGPT, autres IA, collaborateurs). Le code du jeu est dans un dépôt privé.

Lien direct vers une image : `https://raw.githubusercontent.com/vaucarre/ippitsu-captures/main/<chemin>`

| Dossier | Contenu |
|---|---|
| `m2-salle12/` | bosquets du monde 2 adossés au vide ou à 1 m du bord (PR ippitsu fix/m2-salle12-blocage) : schéma avant / après de l'îlot sud de la salle bloquée |
| `polices-glyphes/` | polices avec macrons, −, guillemets (PR ippitsu fix/polices-glyphes) : planche des glyphes avant / après sans repli système, carte des mondes |
| `retouches-m1-m2/` | retouches de texture des ennemis du monde 2 (PR ippitsu art/retouches-m1-m2) : planches avant / après en jeu (44°, gros plan, face, dos) |
| `version-publique/` | interrupteur « version publique » (PR ippitsu feat/version-publique) : options et carte des mondes, à gauche en dev, à droite avec `--public` (mondes 9-11 cachés, pas de MODE DÉVELOPPEUR) |
| `monde1/personnages-reference/` | ennemis du monde 1 refaits dans Blender : fiche modèle en haut, rendu en bas, scores de fidélité |
| `monde1/en-jeu/` | captures en jeu du monde 1 (héros et ennemis, rendu Compatibility et Mobile) |
| `monde1/decor-reference/` | planches de référence du décor de l'Archipel (v1 technique : cotes, palette, kit ; v2 : ambiance et lieux) |
| `monde2/personnages-reference/` | ennemis du monde 2 refaits d'après la planche découpée |
| `ui/refonte-v3/` | refonte UI v3 codée dans le jeu (PR de code) : captures en jeu `apres_*` et planche avant / après ; `fusion-1107/` : accueil, options, mondes, victoire après fusion de main (PR #32 à #38) ; `decisions-1107/` : après les décisions de Victor (REJOUER, rouleau de main, coffre aidé, aide dans les Options) |
| `ui/audit-ux/` | revue UI/UX (PR #26) : `captures/` écrans actuels en rendu Mobile, `refonte/` maquettes de la refonte v3, `planches/` synthèse, priorités, avant / après |
| `bouclier/` | effet de bouclier des ennemis (avant / après) |
| `ui/barres-pv/` | barres de PV à l'encre : planches des pistes et des 4 propositions vie + encre en haut, avant / après en jeu (PR ippitsu #27) |
| `monde1/ennemis-fidelite/` | 12 ennemis du monde 1 rapprochés de leurs images IA : `<ennemi>_planche.jpg` (référence, avant, après), `<ennemi>_44.jpg` (caméra du jeu, avant / après), lissage et couture des membres |
| `monde1/indigo/` | ennemis du monde 1 passés en indigo (PR ippitsu art/m1-indigo ; `v2/` : choix de Victor, plus vif, bouclier et casque du samouraï) : `en_jeu_44_avant_apres.jpg` (caméra par défaut), `<ennemi>_proche.jpg` (référence, avant, après), `textures_avant_apres.jpg` |
| `vfx-pouvoirs/` | revue des FX des 77 pouvoirs (PR ippitsu fx/revue-pouvoirs) : une planche par école (`feu`, `eau`, `foudre`, `vent`, `ombre`, `encre`, `figures` : icône, 4 instants sur main, 4 sur la branche), `cumul.jpg` (9 pouvoirs actifs, avant / après), `lisere_nuit.jpg` (liseré lilas des pièces sombres en monde de nuit) |
| `vfx-pouvoirs/raiju-synchro/` | Raijū : le chiffre de dégâts tombe à l'arrivée du loup (0,2 s), séquence image par image avant / après (PR ippitsu fix/raiju-synchro) |

Les fichiers gardent le nom de leur passe : le numéro le plus haut est le plus récent.
| `nuit-1106/` | nuit du 06/11 : boucliers du héros et des élites, plâtre du hondō (avant / après) |
| `monde2/` (racine) | refonte du monde 2 : 15 ennemis Meshy, décor, bordure et pont (avant / après) |
| `textes-store/` | pages du site (PR ippitsu docs/textes-store) : politique de confidentialité FR/EN et support FR/EN, rendu HTML |
| `magatama/` | maquette de principe de la boutique Magatama (PR ippitsu design/magatama) |
| `portes/` | portes de choix (PR ippitsu ui/portes-choix) : sceaux IA avant, trois directions, médaillon-estampe à kamon après |
| `perf-s24/` | mesures S24 et corrections de fluidité (PR ippitsu perf/s24-*) : monde 10 avant / après, graphes |
| `store-ads/` | écran d'âge brut du prototype achats + pubs (PR ippitsu feat/store-ads-couche) |
| `fx-suite/` | suites FX des pouvoirs (PR ippitsu fx/pouvoirs-suite) : `px01_w*` vague de Ressac avant / après, `px12_w*` sceau du pinceau, `px03_px08_w*` Souffle suspendu et voile, `px05_compat` Encre épaisse en Compatibility, `px04_w*` essai de signature d'Ippitsu (écarté) |
| `stele-elite/` | monde 2 (Archipel) : marquage au sol de la stèle réduit et discret, sanctuaire d'oni des élites dans la DA du port (PR ippitsu art/stele-maison-elite) : avant / après, plans entiers et détails `_zoom` |
| `ui-dojo/` | dojo (mannequins centrés sur l'ensō, cadrage sous l'en-tête) et carte des mondes (numéro centré, sans phrase d'ambiance ni « Scellé »), fiche du nœud de l'Atelier en rouleau makimono (`fiche_*`, `atelier_propositions` : les trois pistes A / B / C) : avant / après en rendu Mobile 390x845 (PR ippitsu fix/ui-dojo-mondes-atelier) |
| `monde3/p1-troupe/` | monde 3 Érables (id 9), prototype P1 Meshy (PR ippitsu art/monde3-meshy) : plaquette, découpes, vignettes Meshy, avant / après par mob (oni, kappa, tate), garde du tate, combat en jeu avant / après |
| `monde3/lot-c/` | monde 3 Érables (id 9), gardien Jōnin et boss Oni-musha en Meshy (PR ippitsu art/monde3-lot-c) : plaquettes, avant / après, arènes |
| `monde3/lot-b/` | monde 3 Érables, shuriken, kunoichi, kamaitachi, konoha en Meshy (PR ippitsu art/monde3-lot-b) : plaquettes, vignettes Meshy, avant / après, combat |
| `monde3/lot-a/` | monde 3 Érables, samouraïs rouges, épouvantail, ninja au mino, singe ninja et sa bûche (PR ippitsu art/monde3-lot-a) : plaquettes, vignettes Meshy, avant / après, combat |
| `monde3/lot-d/` | monde 3 Érables, décor du village de la récolte (PR ippitsu art/monde3-decor) : planches, objets, salles avant / après, vues larges |
| `monde3/lot-e/` | monde 3 Érables, sanctuaire, cour du Jōnin, aire de battage (PR ippitsu art/monde3-arenes) : planche, objets, arènes avant / après |
| `monde4/` | monde 4 Montagnes de neige (id 3) : plaquettes P1-P5 et décor D1-D3, mobs Meshy, gardienne, Gashadokuro, décor, glaçons et givre (PR ippitsu monde4/integration) |
| `jouer-1211/` | essai/jouer-1211 : autel des pactes plus lisible, monde 5 Volcan (salle avant / après, yōkai) |
| `apparences-premium/` | 7 apparences Magatama (PR ippitsu feat/apparences-premium) : `avant.jpg` (main : boutique « Bientôt », garde-robe, trait sumi), `apres_boutique.png` (prix, Confirmer, Il manque, texte à 150 %), `apres_fete_garderobe.png` (fêtes rare et légendaire, garde-robe encres et HÉROS), `apres_traits.jpg` (trait en jeu des 5 encres), `proposition_ronins.jpg` (premier jet Blender des rōnins), `v2_*` (après les réponses de Victor du 15/12 : rōnins corrigés dans Blender et dans Godot, fêtes avec portrait, boutique avec l'offre de départ, sakura et kage retouchés) |
| `polices-ui-kit/` | erreurs d'analyse au lancement fenêtré (PR ippitsu fix/polices-ui-kit-fil) : `planche.png` (avant / après des 5 écrans), `avant_*.png` et `apres_*.png` (carte des mondes, récapitulatif, ouverture, nouvelle figure, écran de fin ; 392 × 800, rendu Mobile) |
