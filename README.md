# Cyber Blue 3 — Pack de thèmes pour TeamSpeak 6

Pack de thèmes CSS officiel (*User Theme*) conçu pour **TeamSpeak 6 (`6.0.0-beta5.3`)**, inspiré d'une esthétique cyberpunk sombre dominée par le **bleu cyan néon (`#3CF2FF` / `#00BFE8`)** sur surfaces métalliques anthracite (`#0A0F15` à `#192634`), avec touches secondaires discrètes en magenta (`#D066FF`) et cuivre (`#D99B66`).

* **100 % CSS local :** aucun JavaScript, aucune URL distante (pleinement conforme à la politique CSP stricte introduite en `6.0.0-beta5.2`).
* **Aucune modification binaire :** respecte intégralement les contrôles d'intégrité du client et les CGU TeamSpeak.

---

## Variantes incluses

| Variante | Fichier CSS | Description |
| :--- | :--- | :--- |
| **Cyber Blue Dark** | `cyber-blue-dark.css` | Thème principal sombre équilibré (hauteur de salons native), halo cyan sur la parole et Markdown stylisé. |
| **Cyber Blue Compact** | `cyber-blue-compact.css` | Densité accrue (marges horizontales réduites ; combinez avec *Display size : Small*), masque `.ts-server-header` et *Discover*, affiche toujours les pseudos en *Compact Chat*. |
| **Cyber Blue Ice Light** | `cyber-blue-light.css` | Déclinaison claire bleu glacier (`#EFF7FA` / `#007EA7`) à fort contraste pour un usage en journée. |

---

## Installation multi-OS

Placez le dossier **`fr.cyberblue.theme`** directement (sans sous-dossier imbriqué supplémentaire) dans le répertoire `extensions` de votre profil TeamSpeak 6 :

* **Windows :**
  ```text
  %APPDATA%\TeamSpeak\Default\extensions\fr.cyberblue.theme
  ```
* **Linux (installation native) :**
  ```text
  ~/.config/TeamSpeak/Default/extensions/fr.cyberblue.theme
  ```
* **Linux (Flatpak) :**
  ```text
  ~/.var/app/com.teamspeak.TeamSpeak/config/TeamSpeak/Default/extensions/fr.cyberblue.theme
  ```
* **macOS :**
  ```text
  ~/Library/Preferences/TeamSpeak/Default/extensions/fr.cyberblue.theme
  ```
  *(ou `~/Library/Application Support/TeamSpeak/Default/extensions/fr.cyberblue.theme` selon la build installée)*

### Activation

1. **Redémarrez complètement** TeamSpeak 6 (indispensable pour charger un nouveau répertoire).
2. Ouvrez **Settings > Appearance > User Theme**.
3. Sélectionnez **Cyber Blue Dark**, **Cyber Blue Compact** ou **Cyber Blue Ice Light**.
4. *(Conseil pour les variantes sombres)* : assurez-vous que le mode de base du client est réglé sur **Dark** afin d'éviter toute résurgence de variables claires non surchargées.

---

## Réglages recommandés du Mode Développeur

Pour accompagner au mieux la variante **Cyber Blue Compact** :
1. Ouvrez le Mode Développeur via la barre de recherche interne de TeamSpeak 6.
2. Ajustez la taille de police légèrement à la baisse si vous utilisez une mise à l'échelle Windows à `125 %` ou `150 %`.
3. Réglez **Settings > Appearance > Display size** sur **Small** pour maximiser le nombre de canaux affichés simultanément.

---

## Débogage et ajustements fins (DevTools Chromium)

Si une mise à jour bêta modifie un sélecteur interne :

* **Lancement sous Windows :**
  ```cmd
  TeamSpeak.exe --remote-debugging-port=9988 --remote-allow-origins=*
  ```
* **Lancement sous macOS (zsh) :**
  ```bash
  open /Applications/TeamSpeak.app --args \
    --remote-debugging-port=9988 \
    --remote-allow-origins="*"
  ```
* Ouvrez un **navigateur Chromium** (Chrome, Edge, Brave — Firefox ne fonctionne pas) sur `about://inspect/#devices`, ajoutez `http://localhost:9988` dans *Configure...* et patientez jusqu'à 5 minutes que le client apparaisse.
* Si le thème n'apparaît pas du tout dans la liste, inspectez les journaux locaux (`ts5client_2026*.log`) pour vérifier l'absence d'erreur de validation JSON ou de chemin de fichier.

---

## Décisions techniques retenues (hypotheses de conception)

1. **Identifiant d'extension `fr.cyberblue.theme` :** le schéma officiel `extensions.scheme.json` de TeamSpeak 6 impose la regex `^[a-z]{2,}\.([a-z]{3,}\.){1,}[a-z]{3,}$` (aucun chiffre ni tiret autorisé). L'identifiant provisoire `cyber-blue-3` a donc été normalisé en `fr.cyberblue.theme`, tout en conservant le nom d'affichage *Cyber Blue 3*.
2. **Arborescence plate à la racine :** la propriété `content.themes[].source` du schéma officiel interdit le caractère `/` (`^[-\w\s=\.]{3,200}$`). Tous les fichiers `.css` et `.svg` ont donc été placés à la racine de `fr.cyberblue.theme/`.
3. **Aperçus vectoriels `.svg` 100 % locaux :** le schéma accepte `.png` et `.svg` (6 à 128 caractères, `1024×768 px` recommandés). Le format SVG permet de livrer des visuels nets sur tous les écrans HiDPI sans dépendance binaire ni lien externe.
4. **Métadonnées `repository` et `author` :** le schéma `extensions.scheme.json` rend ces champs obligatoires avec `additionalProperties: false`. Des valeurs propres et valides (`CyberBlue Studio` et URL HTTPS GitHub modèle) ont été renseignées et peuvent être remplacées par vos propres coordonnées avant publication.
5. **Hauteur des salons laissée au client :** `--channel-height` et `--tsv-padding-v*` ne sont pas surchargés. TeamSpeak 6 calcule la taille des bannières de salons et des *spacers* à partir de sa propre hauteur ; la réduire en CSS faisait se chevaucher les bannières dans l'arborescence. Pour plus de densité, utilisez **Settings > Appearance > Display size > Small**.
6. **Sobriété des effets lumineux :** aucun `backdrop-filter: blur()` permanent ni animation CSS infinie n'a été ajouté afin de préserver la réactivité du conteneur Chromium/CEF et d'éviter les pics CPU lors des changements rapides de canaux.

---

## Checklist de non-régression à chaque mise à jour TeamSpeak 6

- [ ] Vérifier le chargement sans erreur dans `ts5client_2026*.log` et la compatibilité `apiVersion: 1`.
- [ ] Contrôler le contraste des textes, des liens et des blocs de code Markdown (sombre et clair).
- [ ] Vérifier les états d'icônes vocales (silence, parole, micro coupé, AFK).
- [ ] Tester les cases à cocher, interrupteurs, menus contextuels et la barre de glisser-déposer (*drag-and-drop*).
- [ ] Contrôler l'affichage en fenêtre étroite et la fluidité CPU lors du changement rapide de salons.