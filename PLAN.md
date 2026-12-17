# Plan de conception d'un thème d'interface utilisateur pour TeamSpeak 6

Ce plan sert de feuille de route pour créer un thème officiel (*User Theme*) conforme aux exigences de TeamSpeak 6 (`6.0.0-beta5.3`), en tirant pleinement parti du moteur CSS et en déclinant une identité visuelle **cyberpunk sombre dominée par le bleu cyan néon** inspirée de votre image de référence (lueur du « 3 », armure métallique foncée et horizon bleu-sarcelle).

---

## 1. Cadrage du projet et identité visuelle

Avant d'écrire la moindre ligne de CSS, il est essentiel de définir des objectifs visuels et ergonomiques réalistes au regard du statut « alpha » du système de thèmes.

* **Parti pris esthétique (« Cyber Blue 3 ») :**
  * **Atmosphère :** interface sombre, contrastée et futuriste évoquant l'armure en métal anthracite de l'image, illuminée par des lignes d'énergie bleu cyan électrique (la teinte exacte du « 3 » sur l'épaulette).
  * **Équilibre des couleurs :** domination nette des bleus (du bleu nuit profond au cyan incandescent), avec quelques touches secondaires ultra-discrètes de magenta néon et d'ambre cuivré tirées de l'arrière-plan urbain uniquement pour les alertes et statuts spécifiques.
  * **Objectifs ergonomiques :** corriger la densité verticale surdimensionnée depuis `6.0.0-beta1`, maximiser la lisibilité en session longue et épurer l'interface.
* **Limites strictes à intégrer dès la conception (hors périmètre) :**
  * **Aucun script ni refonte DOM :** pas de JavaScript, pas de composants Vue, pas d'ajout de boutons/panneaux, pas de réorganisation structurelle (impossible de déplacer le chat en bas ou de le détacher).
  * **Zéro ressource distante :** aucune URL externe (`http://` ou `https://`), aucune police CDN, aucun arrière-plan hébergé en ligne. Tous les fichiers doivent être embarqués localement.
  * **Portée strictement locale :** le thème s'installe sur le poste de chaque utilisateur ; il ne pourra pas être poussé côté serveur.
  * **Aucun patch binaire ni modification d'assets système :** respect strict des CGU et des contrôles d'intégrité du client (pas de remplacement de sons `.wav` ni d'injection).

---

## 2. Structure du projet et empaquetage réglementaire

TeamSpeak 6 valide strictement les thèmes au démarrage via le schéma `extensions.json` et ignore silencieusement les archives mal structurées.

* **Arborescence du répertoire :**
  * Créer un dossier racine **entièrement en minuscules** correspondant **à l'identique** au champ `id` du manifeste (ex. : `cyber-blue-3`).
  * Éviter tout sous-dossier imbriqué inutile (source fréquente de rejet silencieux sous Linux).
  * Organiser les fichiers internes :
    * `package.json` (manifeste obligatoire)
    * `preview.png` ou `preview.svg` (image d'aperçu)
    * Feuille(s) de style CSS principale(s) et variantes éventuelles
    * Dossier local `assets/` pour d'éventuelles textures métalliques subtiles, fonds locaux ou polices embarquées.
* **Conformité du manifeste `package.json` :**
  * Versionnage **SemVer** obligatoire (ex. : `1.0.0`).
  * Champ `apiVersion` entier supérieur ou égal à `1`.
  * Déclaration des variantes recommandées : *Dark Cyber (Défaut)*, *Dark Compact* (hauteur de canaux réduite façon TS3) et éventuellement *Ice Light* (mode clair cohérent).
* **Conformité de l'image d'aperçu :**
  * Format strictement limité à `.png` ou `.svg`.
  * Nom de fichier compris entre 6 et 128 caractères (ex. : `preview-cyber-blue.png`).
  * Résolution recommandée de `1024 x 768 px` mettant en valeur la palette bleu cyan sur fond d'armure sombre.

---

## 3. Direction artistique et système de design (`:root`)

L'approche la plus pérenne consiste à traduire les couleurs de l'image dans les plus de 100 variables CSS exposées par TeamSpeak 6 afin de limiter la casse lors des mises à jour bêta.

### Palette chromatique inspirée de l'image

| Rôle dans l'interface | Inspiration dans l'image | Code Hex | Usage recommandé |
| :--- | :--- | :--- | :--- |
| **Accent principal (Néon)** | Cœur lumineux du « 3 » et circuits actifs | `#3CF2FF` | Indicateur de parole, focus actif, surlignage clé |
| **Bleu électrique (Action)** | Halo du « 3 » et lignes d'énergie de l'armure | `#00BFE8` | Boutons primaires, liens, sélection de salon, cases cochées |
| **Bleu sarcelle profond** | Ciel futuriste et brume entre les tours | `#0E6B80` | Dégradés subtils, badges de rôle, bordures actives |
| **Fond principal (Obsidienne)** | Zones d'ombre de l'armure métallique | `#0A0F15` | Arrière-plan global (`--tsv-bg`), barre de serveurs |
| **Surface secondaire** | Plaques d'armure gris-bleu foncé | `#111A24` | Arborescence des canaux, panneau de chat |
| **Surface élevée / Survol** | Reflets acier sur les articulations | `#192634` | Cartes, champs de saisie, survol de salon, menus contextuels |
| **Bordures métalliques** | Arêtes fines de l'armure | `#24384C` | Séparateurs discrets, contours de blocs de code |
| **Texte principal** | Reflet blanc bleuté du néon | `#EAF8FF` | Pseudos, titres de salons, corps des messages |
| **Texte secondaire** | Brume froide des bâtiments | `#89A5B8` | Horodatages, descriptions, métadonnées |
| **Accent secondaire (Discret)** | Enseignes magenta/violet de la ville | `#D066FF` | Mentions `@`, notifications non lues (dosage léger) |
| **Accent chaud (Alerte douce)** | Reflets bronze/cuivre des défenses et lumières basses | `#D99B66` | Statut absent/AFK, avertissements, micro coupé |

### Règles de mise en forme globales

* **Densité d'affichage et géométrie :**
  * Réduire l'espacement vertical excessif des salons en ajustant `--channel-height` et `--tsv-padding-v` dans `:root`.
  * Privilégier des angles légèrement biseautés ou faiblement arrondis (`4px` à `6px`) pour rappeler la découpe mécanique de l'armure plutôt que des bulles trop rondes.
* **Effets lumineux maîtrisés (CSS pur) :**
  * Reproduire la lueur du « 3 » avec des `box-shadow` et `text-shadow` cyan très légers (`rgba(60, 242, 255, 0.25)` à `0.40`) uniquement sur les éléments clés (salon actif, indicateur de parole, focus).
  * Éviter les effets CSS lourds en calcul GPU/CPU (flous `backdrop-filter` excessifs ou animations permanentes) pour ne pas aggraver les pics CPU observés sur CEF.
* **Cohérence du mode clair :**
  * Même si le thème est pensé pour le mode sombre, prévoir des surcharges propres si le client bascule en mode clair (fond bleu glacier très pâle `#EFF7FA`, surfaces `#FFFFFF`, accent bleu profond `#007EA7` pour garder un contraste lisible).
* **Typographie locale :**
  * Utiliser des polices système géométriques/techniques fiables (ou embarquer une police locale dans `assets/` sans aucun lien externe) et vérifier la compatibilité avec les réglages du Mode Développeur natif.

---

## 4. Ciblage des composants et déclinaison du bleu

Au-delà des variables `:root`, cibler de manière chirurgicale les sélecteurs internes clés (en documentant chaque recours à `!important`).

* **Arborescence des serveurs et canaux :**
  * **Salon actif :** fond bleu nuit teinté (`rgba(0, 191, 232, 0.14)`) avec une fine barre verticale lumineuse à gauche en `#3CF2FF` (rappel des circuits de l'armure).
  * **Indicateur de parole :** halo cyan `#3CF2FF` net autour de l'icône de l'interlocuteur actif pour une lecture instantanée en jeu ou en réunion.
  * **Bannière serveur & icônes :** adoucir localement le voile sombre d'opacité `0.9` par un dégradé tirant vers `#0A0F15` / `#0E6B80`, et harmoniser les masques d'icônes avec les surfaces `#192634`.
  * **Fenêtre étroite :** optimiser les marges internes pour limiter autant que possible la troncature des pseudos, icônes et badges.
* **Épuration de l'interface :**
  * Proposer (ou activer dans la variante *Compact*) le masquage propre via `display: none` des blocs jugés encombrants comme `.ts-server-header` ou le lien *Discover*.
* **Zone de chat et contenus enrichis :**
  * **Markdown natif :** titres soulignés ou teintés en `#3CF2FF`, blocs de code sur fond `#0A0F15` avec bordure `#24384C`, citations bordées d'un filet `#00BFE8`, spoilers au fond acier `#192634`.
  * **Mentions & notifications :** utiliser le contraste subtil du magenta néon (`#D066FF`) ou du cyan vif pour différencier immédiatement les mentions sans dénaturer la dominante bleue.
  * **Mode *Compact Chat* :** vérifier que les marges n'aggravent pas le débordement connu des diagrammes Mermaid et de séquence trop larges.
* **États interactifs critiques (zones de régression fréquentes) :**
  * Styliser et contrôler systématiquement les icônes (parole, muet, sourd, absent), les cases à cocher/interrupteurs (remplissage `#00BFE8`), les menus déroulants et les lignes d'insertion du glisser-déposer (*drag-and-drop* en cyan `#3CF2FF`).

---

## 5. Environnement de développement et flux de travail

Pour contourner la lourdeur du débogage natif de TeamSpeak 6, combiner les deux outils disponibles :

* **Phase 1 — Prototypage rapide :**
  * Utiliser *Unofficial TeamSpeak Theme Studio* pour appliquer immédiatement la palette `#0A0F15` / `#00BFE8` / `#3CF2FF` sur les plus de 100 variables CSS et prévisualiser le rendu sur les 48 vues répliquées.
* **Phase 2 — Inspection et ajustements fins dans le client réel :**
  * Lancer TeamSpeak 6 avec les drapeaux Chromium à jour : `--remote-debugging-port=9988 --remote-allow-origins=*` (avec l'échappement shell requis sous macOS/zsh).
  * Inspecter l'interface exclusivement depuis un navigateur basé sur Chromium via `about://inspect/#devices` (prévoir jusqu'à 5 minutes avant détection).
  * Reporter immédiatement chaque ajustement validé dans vos fichiers locaux (les modifications DevTools étant effacées à la fermeture).
* **Organisation modulaire du CSS :**
  * Découper la feuille de style en 6 sections commentées : `1. Variables :root (Palette Cyber Blue)`, `2. Densité & géométrie`, `3. Arborescence & états vocaux`, `4. Chat & Markdown`, `5. Éléments masqués`, `6. Correctifs de compatibilité bêta`.

---

## 6. Recette multi-OS, distribution et maintenance

L'absence de boutique intégrée et le rythme des mises à jour bêta imposent une discipline de test et de documentation rigoureuse.

* **Tests d'installation multiplateformes :**
  * Vérifier le chargement dans les répertoires attendus :
    * **Windows :** `%APPDATA%\TeamSpeak\Default\extensions`
    * **Linux :** `~/.config/TeamSpeak/Default/extensions` (et le dossier isolé correspondant sous Flatpak)
    * **macOS :** `~/Library/Preferences/...` ou `~/Library/Application Support/...`
  * Effectuer un **redémarrage complet du client** à chaque changement structurel (le bouton de rechargement interne pouvant ignorer les nouveaux fichiers).
* **Débogage en cas de non-apparition :**
  * Consulter les journaux locaux (`ts5client_2026*`) pour repérer toute erreur de validation `package.json`, de casse du dossier ou de chemin d'aperçu.
* **Checklist de non-régression à chaque build TeamSpeak 6 :**
  * Vérifier la validité de `apiVersion`.
  * Contrôler les zones historiquement fragiles : lisibilité du mode clair, contraste des textes sur fond sombre, états d'icônes, cases à cocher, glisser-déposer et rendu sur différentes échelles DPI.
  * Mesurer la fluidité lors des changements rapides de canaux (absence de surcharge CPU liée aux ombres ou dégradés CSS).
* **Guide d'installation utilisateur :**
  * Joindre un `README.md` indiquant le chemin exact d'extraction par OS, la procédure d'activation dans *Settings > Appearance* et les réglages recommandés du Mode Développeur pour accompagner le thème.