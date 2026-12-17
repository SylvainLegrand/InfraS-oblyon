# InfraS-oblyon — notes techniques

Sections reprises mot pour mot de CLAUDE.md le 17/12/2026 (pièges, décisions et détails techniques). Lues à la demande : chercher d'abord par mot-clé (`grep -n`), puis lire le passage concerné.

## Notes techniques (Technical notes)

### Déploiement d'une nouvelle version : réactiver le module (version du JS et cache long)

L'adresse du script du module est figée dans la constante `MAIN_MODULE_OBLYON_JS` (`/oblyon/js/oblyon.js?v=<version>`), écrite à l'**activation** du module. Sur les instances dont le vhost met les `.js` en cache un mois (`mod_expires`) et/ou qui sont derrière Cloudflare (kytom*), déposer les fichiers d'une nouvelle version sans réactiver le module laisse l'ancienne adresse dans les pages : les navigateurs et le CDN continuent de servir l'ancien `oblyon.js` (une fonctionnalité JS nouvelle, ex. centre de notifications ou avatar, reste muette sans aucune erreur). Après tout déploiement : désactiver / réactiver le module (ou `activateModule('modOblyon')` en CLI, après une désactivation dans la même entité : sinon `init()` restaure une sauvegarde `update.<entité>` peut-être ancienne — précision InfraS 2026-11), ce qui met aussi à jour les constantes de `data.sql` ; la feuille `style.css.php` n'a pas ce problème (`?revision=` piloté par `MAIN_IHM_PARAMS_REV` : cache 3 h, puis revalidation en 304 tant que la révision ne change pas ; toute écriture d'une constante lue par la feuille doit donc incrémenter la révision — précision InfraS 2026-11). Audit 2026-09-22 : plateforme kytom (Dolibarr 22.0.5, PHP 8.4, ModSecurity, CSP en rapport seul, `open_basedir`, Cloudflare) sans autre point bloquant pour la 3.8.0.

### Couleurs par utilisateur (3.6.0)

Besoin : utilisateurs daltoniens ou malvoyants. Chaque utilisateur (droit `user/self/write`) ou un gestionnaire d'utilisateurs (`user/user/write`, admin) règle des couleurs propres à un compte depuis l'onglet **Couleurs** de la fiche utilisateur (`user/colors.php`), présenté comme l'onglet core « Interface utilisateur » : tableau Paramètre / Valeur par défaut / case « Utiliser valeur personnalisée » (première ligne), une ligne par constante (groupes de `oblyon_user_colors_list()` = ceux de `admin/colors.php` + vignettes du tableau de bord + « Autres couleurs Eldy »), champs `jscolor` grisés tant que la case n'est pas cochée, bouton Modifier, `Form::buttonsSaveCancel()`.

- **Stockage** : `llx_user_param` via `dol_set_user_param($db, $conf, $object, $tab)` (4 arguments : signature 22 LTS). Case cochée → `OBLYON_USER_COLORS = 1` et **toutes** les couleurs (valeurs postées normalisées `#RRGGBB`, sinon valeur de l'instance : photo complète, l'utilisateur devient indépendant des presets appliqués ensuite à l'instance). Case décochée → `''` partout = lignes supprimées. Puis `MAIN_IHM_PARAMS_REV` + 1 (l'adresse de la feuille porte déjà `&userid=` et `&revision=` : cache navigateur par utilisateur, rechargé après enregistrement) et redirection.
- **Lecture** : `oblyon_color_setting($name, $default, $user)` (`lib/oblyon_colors.lib.php`, inclus par `style.css.php` juste après le backport) remplace `getDolGlobalString()` sur les 121 lectures de couleur de `style.css.php` (82), `global.inc.php` (21, dont le bloc `:root` l. 76-91) et `info-box.inc.php` (18). Valeur personnelle si `oblyon_user_colors_enabled()` (drapeau, ou ancien paramètre utilisateur `THEME_ELDY_ENABLE_PERSONALIZED`) **et** forme valide (`#hex`, `#` seul = hériter, `r,g,b`) ; sinon instance. Le core `user/param_ihm.php` écrit encore `THEME_ELDY_USE_HOVER/USE_CHECKED = 0/1` et `TOPMENU_BACK1/BACKTITLE1 = r,g,b` dans `llx_user_param` à chaque enregistrement : `0`/`1` ne sont pas des couleurs pour Oblyon → repli sur l'instance ; le prochain enregistrement de l'onglet Couleurs remet des hexadécimaux. `style.css.php` recharge `$user` depuis `$_SESSION['dol_login']` (l. 80-88) avant toute lecture ; sans session (connexion, mot de passe) → couleurs de l'instance.
- **Ratios exclus** du périmètre utilisateur : `THEME_INVERT_RATIO_FILTER`, `THEME_SATURATE_RATIO`, `THEME_AGRESSIVENESS_RATIO`.
- **Formes acceptées** (`oblyon_color_is_valid($value, $name)`) : `#RRGGBB` à 6 chiffres ou `#` seul pour toutes les constantes ; `r,g,b` (0-255) seulement pour celles que le thème normalise avec `colorStringToArray()` (`oblyon_colors_rgb_allowed()`). Un champ vide de l'onglet reprend la valeur de l'instance (une instance vide = contraste automatique, jamais stocké `#`). Décocher la case efface aussi l'ancien drapeau core `THEME_ELDY_ENABLE_PERSONALIZED`, que l'onglet et le thème honorent.
- **Droit** : l'onglet exige `oblyon` / `usercolors` (condition de l'onglet et garde `accessforbidden()` en tête de page, message `OblyonUserColorsNoRight`) en plus des règles de la fiche (`user/self/write` sur soi, `user/user/write` sur autrui).
- **Presets de l'onglet** (section « Presets de couleurs » au-dessus du tableau, `oblyon_print_user_preset_cards()`) : presets du module de `scope` vide (les 5 Oblyon) puis de `scope = user` (`presets/accessible.json`, « Oblyon Accessibilité », palette Okabe-Ito sur fond clair, jamais proposé dans l'onglet Couleurs du module), puis les presets personnels de l'utilisateur (`DOL_DATA_ROOT/oblyon/userpresets/<id>/<clé>.json`, `$conf->oblyon->dir_output`, dossier créé par `dol_mkdir` à la première écriture, donc par PHP-FPM : ne pas le créer à la main). « Appliquer à mes couleurs » (`apply_user_preset`) = `oblyon_apply_preset_to_user()` : photo complète des 116 constantes (couleur du preset si présente dans ses sections `colors` / `dashboard`, sinon valeur de l'instance) + drapeau + révision CSS. « Enregistrer mes couleurs actuelles comme preset » (`save_user_preset`) = `oblyon_save_user_preset()` : couleurs affichées (`oblyon_user_current_colors()`), sections `colors` + `dashboard` seulement, clé validée, refus des clés du module (-3) et des doublons (-4), écriture atomique. `delete_user_preset`, `download_user_preset` (GET + jeton, fichier du dossier de l'utilisateur seulement). Les presets d'instance ne sont pas proposés ici.
- **Test hors ligne** : scratchpad `oblyon_user_colors_test.php` (modes `user` / `set` / `css <login>` / `clean`, une génération de feuille par processus car `style.css.php` déclare des fonctions) enchaîné par `user_colors_test.sh <htdocs> <base>` ; `oblyon_user_page_test.php <htdocs> <id> [edit]` rend l'onglet.
- Piste : « enregistrer mes couleurs comme preset » = `oblyon_write_preset_file()` avec la photo utilisateur à la place de `oblyon_presets_current_values()`.

### Presets JSON (3.6.0)

Un preset = un fichier `<clé>.json` (`clé` : `[a-z0-9][a-z0-9_-]{1,39}`) : `{ "name", "description", "author", "version", "scope" (facultatif : `user` = proposé seulement sur l'onglet Couleurs de la fiche utilisateur), <sections> }`. `name`/`description` sont des clés de langue quand elles existent (`Oblyon<key>`, `Oblyon<key>Desc` pour le module), sinon du texte brut (presets d'instance). Sections facultatives, chacune avec sa liste blanche dans `oblyon_presets_sections()` : `colors` (`OBLYON_COLOR_*`, `THEME_ELDY_*` de couleur, `THEME_INVERT_RATIO_FILTER`, `THEME_SATURATE_RATIO`), `typography`, `menus`, `general`, `lists_cards`, `dashboard` (`MAIN_DISABLE_BLOCK_*`, `OBLYON_INFOXBOX_*`…), `custom_css` (valeur scalaire = `OBLYON_CUSTOM_CSS`). Exclus volontairement : `MAIN_FONTAWESOME_*` (dépend des dossiers installés, écrit à l'entité 0), `FCKEDITOR_*`, `MAIN_SECURITY_*`, menus forcés. Conventions conservées : `#` = hériter, `''` = supprimer la constante (`dolibarr_set_const`). Les couleurs hex sont normalisées en majuscules à la lecture.

- Dossiers : module `presets/` (lecture seule) puis instance `DOL_DATA_ROOT/[<entité>/]oblyon/presets` (même logique d'entité que la sauvegarde `oblyon_bkup_module`) ; un preset d'instance de même clé remplace celui du module. Cache statique par requête, `oblyon_get_presets_reset()` après écriture.
- « Modifié » = comparaison base ↔ fichier sur les sections du preset (`oblyon_preset_modified_sections()`, constante absente en base = `''`). `OBLYON_CURRENT_PRESET` désigne le preset courant ; si elle manque (instance mise à jour par copie de fichiers), `oblyon_detect_current_preset()` (appelée à l'ouverture de l'onglet Couleurs) la sème avec le premier preset identique à la base, sinon aucune carte n'est « Actuel ». Le bouton Enregistrer du formulaire des couleurs n'écrit jamais de fichier ; seuls « Enregistrer sous » (nouveau preset d'instance) et « Mettre à jour » (preset d'instance existant, version +1) écrivent.
- Application : une transaction, `dolibarr_set_const` par constante (note `Oblyon preset <clé>`), `oblyon_apply_menu_rules()` si la section `menus` est appliquée (mêmes règles que `admin/menus.php`), `OBLYON_CURRENT_PRESET`, `MAIN_IHM_PARAMS_REV` + 1. Codes retour : 1, -1 (rien écrit), -2 inconnu ; export : -2 clé invalide, -3 clé du module, -4 doublon ; import : -5 fichier invalide (256 Ko max).
- Contraste : le rapport de contraste texte / fond (3.6.0-3.7.0 : `oblyon_check_preset_contrast()`, ~70 couples + tuiles, bloc d'avertissement sous les deux onglets Couleurs et icône sur chaque carte de preset) est **retiré en 3.8.0** (2026-09-22) : mécanisme jugé trop lourd pour son usage, recalculé à chaque affichage. Les presets du module avaient été validés avec lui (version 2, 2026-09) ; Night est entièrement sombre (lignes, champs, onglet actif). Deux règles de `global.inc.php` hors bandeau de titre (crayon d'édition au survol, `.alilevel0`) utilisent `--colortext` et non `--colortexttitle`, ce qui autorise un texte de bandeau blanc. `oblyon_text_on()` (texte sombre / blanc sur un fond) conserve son propre calcul de luminance.
- Les presets du module sont générés depuis l'ancien tableau par un script jetable avec contrôle d'égalité ; pour en ajouter un, déposer un fichier dans `presets/` (et ses clés de langue).
- Sécurité (audit 2026-09) : `oblyon_preset_value_is_valid()` valide chaque valeur importée selon son type (couleur `#RRGGBB` / `#RGB` / `#` / `r,g,b`, nombre, texte libre sans `<>"'\` ni caractère de contrôle, `custom_css` sans `<`) car les valeurs finissent dans la feuille CSS et dans les champs de l'onglet Couleurs ; `oblyon_print_input()` échappe la valeur des champs. Écriture des fichiers atomique (`.tmp` + `rename`), détection du preset courant une fois par session (`$_SESSION['oblyon_current_preset_checked']`), clé refusant un `\n` final.

### Disposition mobile (3.5.0)

Principe : **la largeur d'écran décide, jamais l'agent utilisateur**. Toute la disposition est dans `themeoblyon/mobile.inc.php`, en `@media (max-width: 600px)` (téléphone) et `(max-width: 900px)` (tablette : colonnes de fiche empilées, boutons repliés). Le core décide « téléphone » d'après le navigateur (`$conf->browser->layout`, `$conf->dol_optimize_smallscreen`) : quand l'option est active, `style.css.php` force ces deux indicateurs à « bureau » pour la génération de la feuille (les ~30 branches PHP de `global.inc.php` produisent la feuille bureau) et `oblyon.lib.php` ne s'en sert plus pour le bouton pushy, les sous-menus dans la barre ni la désactivation des volets. Ce que le core imprime lui-même selon l'agent (une seule tête d'onglet, loupe de prévisualisation absente, lien « Rechercher… ») reste du core ; les onglets regroupés sont remis dans la bande par CSS.

- **Barre et tiroir** : `#id-top` devient une barre fixe de 48 px (bouton `.oblyon-mnav-btn` imprimé par le gestionnaire de menus, logo, icônes du bloc de connexion) ; `nav.main-nav` (dans la barre en menus classiques, dans la colonne gauche en menus inversés) devient le tiroir (`position: fixed`, `body.oblyon-mnav-open`), avec en-tête `.oblyon-mnav-head` et, sous chaque module, l'arbre `ul.oblyon-flyout` du mode volets (imprimé dès que l'option est active, `oblyon_flyout_tree_enabled()`) rendu en accordéon (`.oblyon-mnav-toggle`, classe `.is-mobile-open`). En menus classiques le JS déplace recherche et favoris de la colonne gauche dans le tiroir. `html, body { overflow-x: hidden }` : sans cela un contenu plus large élargit la fenêtre de rendu mobile et la barre fixe suit.
- **Fiches** : bandeau en grille (navigation / photo + référence / statut), onglets en bande défilante (`+N` du core réinjecté), tableaux `tableforfield*` en blocs (sélecteurs `div.fiche table…` pour l'emporter sur la hauteur 40 px forcée sous 570 px), boutons d'action empilés (liste déroulante fixée en bas), `#tablelines` et tableaux ≥ 6 colonnes à 640 px minimum dans leur cadre, colonne description 320 px (CKEditor), bloc `table.liste.formdoc` exclu des règles de liste.
- **Listes** : `overflow-x: auto !important` sur `div-table-responsive` (le thème l'annule partout ailleurs), première colonne collante (fond page + dégradé de rayure hérité : les rayures sont des `background-image` sur la ligne), cellules `nowrap` avec coupure, ligne de filtres repliée derrière un bouton inséré par `js/oblyon.js` (libellé via `--oblyon-lbl-filters`).
- **Formulaires / dialogues** : champs `.flat` des tableaux de saisie à 100 % (exceptions dates, montants, heures), 16 px (pas de zoom iOS), `div.center:has(.button)` en flex ; `.ui-dialog:not(.highlight):not(.select2-dropdown)` en feuille ancrée en bas (le core donne la classe `ui-dialog` aux listes select2 : exclusion indispensable) ; jNotify pleine largeur.
- **Tableau de bord / connexion** : vignettes en flex sur une colonne (icône étirée), colonnes de widgets empilées, carte de connexion pleine largeur (colonnes `#login_left/right` et champ plafonné à 140 px du thème neutralisés).
- **Jetons** : `--oblyon-mobile` (lu par le JS), `--oblyon-mobile-bp` (600), `--oblyon-mobile-bar-h` (48px), `--oblyon-touch-target` (44px), `--oblyon-mobile-gutter` (12px).
- **Test hors ligne** : le rendu se vérifie sans session avec des pages reconstruites (`oblyon_local_build.php` + `build_local.py` + `shot.js` du scratchpad de session : page + CSS générées avec constantes forcées, ressources téléchargées, capture Puppeteer à 400 / 800 / 1280 px). Les anciens points de rupture du thème (570/767/768/905/1000/1024/1170/1200/1400) sont conservés : ils servent les largeurs 600–1400 px du bureau.

### Jetons de design (3.4.1)

Déclarés dans le bloc `:root` de `global.inc.php` (fin du bloc, balise `InfraS add`), calculés dans `style.css.php` juste avant l'inclusion de `global.inc.php` :

| Jeton | Valeur | Usage |
|---|---|---|
| `--oblyon-radius`, `-radius-sm`, `-radius-pill` | `--infras_radius` (option « Rayon des arrondis », forcée à 6 si 0), sa moitié, 999px | cartes, tableaux, champs, boutons, badges |
| `--oblyon-shadow-sm/md/lg` | 3 niveaux d'ombre neutres | cartes / survol et popups / dropdowns, notifications, carte de connexion |
| `--oblyon-border`, `-border-strong`, `-neutral-bg`, `-muted-text` | mélanges fond des lignes ↔ texte des lignes (14 %, 30 %, 5 %, 40 %) via `oblyon_mix_colors()` | séparateurs, cadres, fonds discrets, textes secondaires — corrects en preset sombre comme clair |
| `--oblyon-input-border` | `-border` ou `-border-strong` selon `THEME_SHOW_BORDER_ON_INPUT` | bordure des champs et select2 (toujours complète, plus marquée avec l'option) |
| `--oblyon-focus`, `--oblyon-transition` | couleur principale, `.15s ease-in-out` | focus (bordure + halo + `:focus-visible`), transitions |
| `--login_bgcolor`, `--login_txtcolor` | `OBLYON_COLOR_LOGIN_BCKGRD`, texte blanc ou texte des lignes selon la clarté du fond | page de connexion |
| `--oblyon-cell-py/px`, `--oblyon-row-lh`, `--oblyon-head-h` | selon `OBLYON_DENSITY` (3.8.0) : 5/7/10 px, 8/10/12 px, 1.5/1.6/1.75 em, 34/38/44 px | densité des tableaux (`table.noborder`, `table.liste`, `.pair/.impair`, `dataTable`, en-têtes de liste) |
| `--oblyon-control-py`, `--oblyon-btn-py`, `--oblyon-card-py` | selon `OBLYON_DENSITY` : 5/7/9 px, .6/.7/.85 em, 12/16/20 px | remplissage vertical des `input`/`select` (hauteur des `select.flat` = `calc(1.3em + 2 × control-py + 2px)`), des `.butAction*`, marges hautes/basses de `div.tabBar` |
| `--oblyon-accent-tint`, `-accent-tint-strong`, `--oblyon-on-accent` | fond des lignes ↔ couleur principale (12 %, 20 %) via `oblyon_mix_colors()`, `oblyon_text_on($maincolor)` (3.8.0) | onglet pilule actif, bouton « doux », badges, avatar : fonds teintés de l'accent et texte lisible sur l'accent, corrects en preset sombre |

Règles : toute nouvelle règle CSS du thème doit consommer ces jetons plutôt qu'une valeur en dur (gris, rayon, ombre) ; les couleurs « métier » restent celles des constantes du preset. Après édition de `themeoblyon/`, resynchroniser `htdocs/theme/oblyon/` (`rsync -rlt --inplace`).

### Mécanisme de thème

Le descripteur force `MAIN_THEME=oblyon`. Dolibarr construit `$conf->css = "/theme/oblyon/style.css.php"` et le résout via `dol_buildpath(..., 1)`, qui teste **d'abord la racine principale** → c'est donc `htdocs/theme/oblyon/` qui est servi, **pas** la source `custom/oblyon/themeoblyon/`. Le décalage de nom (`themeoblyon` ≠ `theme/oblyon`) empêche le mécanisme « alt‑root » de servir la source directement : un `theme/oblyon/` physique est requis (fourni en LTS, ou (re)créé par `init()` sur Dolibarr standard). La source `themeoblyon/` reste le répertoire à éditer, puis à resynchroniser vers `theme/oblyon/`.

### Flux de chargement CSS

```
Dolibarr charge le thème actif
    ↓
style.css.php est appelé (NOLOGIN, NOCSRFCHECK, NOTOKENRENEWAL)
    ↓
theme_vars.inc.php lit les constantes OBLYON_* et THEME_ELDY_*
    → Définit les variables PHP ($colorbackhmenu1, $fontlist, etc.)
    ↓
global.inc.php inclut dans l'ordre (3.7.0) :
    → core.inc.php (variables CSS :root, styles par défaut ; inclut badges.inc.php)
    → tools, layout, cards (inclut main_menu_fa_icons, login, btn), tables, widgets, public, fixes
    → dropdown, touchmenu, flyoutmenu, info-box, progress, timeline, mobile, modules (CSS des modules tiers activés)
    → queue conditionnelle (fond des champs, saturation des tuiles, bordures des tables…)
    ↓
custom.css.php injecte le CSS personnalisé (OBLYON_CUSTOM_CSS)
```

### Mécanisme de backup/restore

Le module implémente un système de sauvegarde/restauration des constantes :

1. **Sauvegarde** (`oblyon_bkup_module`) : génère un dump `INSERT ... ON DUPLICATE KEY UPDATE` dans `DOL_DATA_ROOT/<entity>/oblyon/sql/update.<entity>`. La sélection combine des **préfixes LIKE** (`OBLYON_%`, `THEME_%`, `MAIN_FONTAWESOME_%`, `FIX_*`, `MAIN_DISABLE_BLOCK_*`, `MAIN_USE_TOP_MENU_%`, …) **et** la **liste exhaustive lue dans `data.sql`** (clause `name IN (…)`) → toute constante du module est sauvegardée.
2. **Restauration** (`oblyon_restore_module`) : exécute le fichier via `run_sql()`, **silencieux par défaut** (`$silent = !MAIN_DISPLAY_SQL_INSTALL_LOG`) ; activer `MAIN_DISPLAY_SQL_INSTALL_LOG` pour afficher le détail SQL.
3. Une copie horodatée est conservée dans `DOL_DATA_ROOT/<entity>/admin/`.

### Migration de constantes (oblyon → eldy)

Certaines constantes propres au thème ont été remplacées par les constantes standard Dolibarr/Eldy (réutilisation du socle natif) :

| Ancienne (`OBLYON_*`) | Nouvelle | Portée |
|---|---|---|
| `OBLYON_FONT_FAMILY` | `THEME_FONT_FAMILY` | police |
| `OBLYON_FONT_SIZE` | `THEME_ELDY_FONT_SIZE1` | taille de police |
| `OBLYON_STICKY_TOPBAR` | `THEME_STICKY_TOPMENU` | barre haute collante |
| `OBLYON_COLOR_BUTTON_ACTION1` | `THEME_ELDY_BTNACTION` | fond bouton d'action |
| `OBLYON_COLOR_FTITLE` | `THEME_ELDY_TEXTTITLE` | texte des titres |
| `OBLYON_COLOR_BLINE_HOVER` | `THEME_ELDY_USE_HOVER` (+ `_USE_CHECKED`) | survol / coché des lignes |
| `OBLYON_DISABLE_KANBAN_VIEW_IN_LIST` | `DISABLE_KANBAN_VIEW_IN_LIST` | masquage vue kanban |

- Le code lit désormais les constantes de droite (repli sur les défauts de `theme_vars.inc.php`).
- `sql/migration_3.2.0_oblyon_to_eldy.sql` recopie l'ancienne valeur vers la nouvelle à l'upgrade d'une instance existante depuis une version < 3.2.0. Migration **manuelle**, une seule fois, après la réactivation du module : `mariadb … <base> < sql/migration_3.2.0_oblyon_to_eldy.sql`. `sql/update_3.2.0_oblyon_to_eldy.sql` est neutralisé (correctif InfraS 2026-11).
- La constante kanban est migrée automatiquement par `init()` et à l'ouverture de `admin/options.php`.

### CSS des boutons (consolidé dans `btn.inc.php`)

Tout le CSS des boutons est regroupé dans le fichier dédié `btn.inc.php` : boutons génériques `.button*`, boutons d'action `.butAction*` (fusion de l'ancienne implémentation de `global.inc.php`), boutons form/submit (`input.button`, `input[type=submit]`) et boutons de paiement (`.buttonpayment*`). Les couleurs passent par les variables CSS `--colorButtonAction1/2`, `--colorTextButtonAction`, `--colorButtonDelete1/2` (issues des constantes migrées). Restent en place (contextuels, non déplacés) : `.websitebar .button`, `.searchpage .button`, `.liste_titre input[type=submit]`, `th .button`, `.ui-state-*`, `cke_*`. Les boutons de paiement conservent un style propre (`#9999bb`, page publique `public/payment/newpayment.php`).

### Gestionnaire de menus (MenuManager)

Le `MenuManager` Oblyon remplace le gestionnaire standard de Dolibarr :

- **Classe** : `MenuManager` dans `core/menus/standard/oblyon_menu.php`
- **Chargement** : `loadMenu()` charge les menus depuis la base via `Menubase` et `require_once` la bibliothèque `oblyon.lib.php`
- **Rendu top** : `showmenu()` génère le menu horizontal supérieur avec support dropdown
- **Rendu left** : affiche le menu latéral avec support des niveaux 0-3
- **Bibliothèque** : `oblyon.lib.php` (~2400 lignes) définit toutes les entrées de menus (home, thirdparties, products, commercial, compta, bank, projects, HRM, tools, members, admin)
- Le menu respecte les droits utilisateur (`$user->hasRight(...)`) et les modules activés (`isModEnabled(...)`)

### Pages d'administration

Toutes les pages d'administration suivent le même pattern :

1. Inclusion de `config.php` → charge `main.inc.php`
2. Contrôle d'accès : `if (!$user->admin) accessforbidden();`
3. Actions : `GETPOST('action', 'alpha')` avec support backup/restore, on/off (`set_*`), update (`update_*`)
4. Whitelist sur les constantes modifiables : `preg_match('/^(OBLYON_|THEME_|MAIN_|FIX_|DISABLE_)/', $confkey)`
5. Reset du cache : champ caché `dol_resetcache=1` dans le formulaire (lu par `main.inc.php`, qui incrémente `MAIN_IHM_PARAMS_REV`) ou incrément explicite de `MAIN_IHM_PARAMS_REV` ; `$_SESSION['dol_resetcache']` n'a aucun effet en 22 (précision InfraS 2026-11)
6. Rendu : `llxHeader()`, onglets via `oblyon_admin_prepare_head()`, `llxFooter()`

Cas particulier de `admin/colors.php` (3.6.0) : un bloc d'actions presets est traité **avant** le bloc générique `update_` — `download_preset` en GET (jeton, envoie le fichier JSON puis `exit`), puis `apply_preset`, `save_preset` (mise à jour), `saveas_preset`, `delete_preset`, `import_preset` en POST + jeton, chacun suivi de `setEventMessages()` et d'une redirection vers la page (motif Post/Redirect/Get : F5 ne rejoue pas l'action). Les cartes et les deux formulaires repliés (`<details>`) sont imprimés par `oblyon_print_preset_cards()` / `oblyon_print_preset_forms()` au-dessus du formulaire des couleurs. Le tableau `$listtheme` et le cas `theme` du bloc `update_` n'existent plus.

### Helpers HTML de la bibliothèque admin

La bibliothèque `lib/oblyon.lib.php` fournit des fonctions utilitaires pour les pages d'administration :

| Fonction | Description |
|----------|-------------|
| `oblyon_admin_prepare_head()` | Génère les onglets (Options, Menus, Icons, Colors, Dashboard, Custom CSS, About, Changelog) |
| `oblyon_bkup_module($name)` | Sauvegarde les constantes module en SQL |
| `oblyon_bkup_table($table, ...)` | Génère le SQL de backup d'une table |
| `oblyon_restore_module($name)` | Restaure les constantes depuis le fichier SQL |
| `oblyon_print_backup_restore()` | Affiche la section backup/restore HTML |
| `oblyon_print_colgroup($metas)` | Affiche un `<colgroup>` HTML |
| `oblyon_print_liste_titre($metas)` | Affiche un titre de liste HTML |
| `oblyon_print_btn_action($action)` | Affiche un bouton d'action (submit) |
| `oblyon_print_hr($cs1)` | Affiche un séparateur horizontal |
| `oblyon_print_final($cs1)` | Affiche une ligne finale |
| `oblyon_print_input($confkey, $tag, ...)` | Affiche un champ de formulaire (on/off, input, textarea, color, select, range) |

### Bibliothèque des couleurs par utilisateur (`lib/oblyon_colors.lib.php`, 3.6.0)

| Fonction | Rôle |
|----------|------|
| `oblyon_user_colors_enabled($user)` | Drapeau `OBLYON_USER_COLORS` (ou ancien `THEME_ELDY_ENABLE_PERSONALIZED` utilisateur) ; faux sans utilisateur chargé |
| `oblyon_color_is_valid($value, $name)` / `oblyon_colors_rgb_allowed()` | `#RRGGBB` (6 chiffres) ou `#` seul ; `r,g,b` seulement pour les constantes normalisées par le thème |
| `oblyon_color_setting($name, $default, $user)` | Valeur personnelle valide si drapeau, sinon `getDolGlobalString()` : **seul point de lecture des couleurs du thème** |
| `oblyon_color_setting_hex($name, $default, $user)` | Idem, mais renvoie `$default` si la valeur n'est pas `#RRGGBB` (3.7.0 : jetons imprimés comme couleur CSS brute) |
| `oblyon_text_on($background, $dark, $light)` | Texte sombre ou blanc selon le meilleur contraste WCAG sur le fond (3.7.0 : badges de statut) |
| `oblyon_color_to_hex($value, $fallback)` | `r,g,b` → `#RRGGBB`, hex → hex majuscule, sinon `$fallback` ou la valeur (3.7.0 : **format unique hex**) |
| `oblyon_colors_normalize_stored($user)` | Réécrit en hex les constantes (ou les couleurs personnelles de `$user`) encore en `r,g,b` ; appelée à l'ouverture des onglets Couleurs ; incrémente la révision CSS (3.7.0) |
| `oblyon_user_colors_list()` / `oblyon_user_colors_keys()` | Groupes → constantes de l'onglet (menus haut/gauche permutés si `MAIN_MENU_INVERT`), liste plate (116, 138 depuis 3.7.0) |
| `oblyon_user_color_label($name)` | Libellé (clé de langue = nom de la constante, TOP/LEFT permutés) |
| `oblyon_color_swatch($value)` | Pastille + code pour le mode lecture |
| `oblyon_user_presets_dir($userid)` / `oblyon_get_user_presets($userid)` | Dossier et liste des presets personnels (fichiers JSON, source `user`) |
| `oblyon_get_presets_for_user($userid)` | Presets proposés sur l'onglet : module (`scope` vide puis `user`) + personnels |
| `oblyon_preset_user_colors($preset)` / `oblyon_user_current_colors($object)` | Couleurs d'un preset limitées aux 116 constantes ; couleurs affichées à l'utilisateur (personnelles valides sinon instance) |
| `oblyon_apply_preset_to_user($preset, $object)` | Photo complète + drapeau + révision CSS ; 1 / -1 |
| `oblyon_save_user_preset($object, $key, $name, $desc)` / `oblyon_delete_user_preset($object, $key)` | Preset personnel : -2 clé invalide, -3 clé du module, -4 doublon, -1 écriture ; suppression -2 inconnu |
| `oblyon_print_user_preset_cards($object, $canedit)` | Cartes de l'onglet + formulaire replié « Enregistrer mes couleurs actuelles comme preset » |

### Bibliothèque des presets (`lib/oblyon_presets.lib.php`, 3.6.0)

Incluse par `admin/colors.php` (`dol_include_once`). Toutes les fonctions sont préfixées `oblyon_preset(s)_` ; les codes retour négatifs sont traduits en messages par `colors.php` (`OblyonPresetError*`).

| Fonction | Rôle |
|----------|------|
| `oblyon_presets_sections()` | Définition des sections et de leurs listes blanches (`names` exacts, `patterns` préfixe `*`, `scalar`) |
| `oblyon_presets_section_of($name)` | Section d'une constante (`''` = non gérée) |
| `oblyon_presets_dirs()` | Dossiers `module` et `instance` (logique d'entité de `oblyon_bkup_module`) |
| `oblyon_preset_key_is_valid($key)` | Clé `[a-z0-9][a-z0-9_-]{1,39}` |
| `oblyon_preset_file_path($key, $source)` | Chemin du fichier |
| `oblyon_load_preset_file($file, $source)` | Lit et normalise un fichier (256 Ko max, `json_last_error()`), `null` si invalide |
| `oblyon_normalize_preset_data($data)` | Filtre par listes blanches, hex en majuscules, méta nettoyées |
| `oblyon_get_presets()` / `oblyon_get_preset($key)` / `oblyon_get_presets_reset()` | Liste (cache statique par requête, l'instance écrase le module à clé égale), un preset, purge du cache après écriture |
| `oblyon_presets_current_values($sections)` | Valeurs en base des constantes des sections (une requête, entité 0 puis courante) ; liste vide = toutes |
| `oblyon_preset_modified_sections($preset)` | Sections où la base diffère du fichier (absent en base = `''`) |
| `oblyon_detect_current_preset()` | Sème `OBLYON_CURRENT_PRESET` si absente et qu'un preset est identique à la base |
| `oblyon_apply_menu_rules()` | Règles de cohérence de l'onglet Menus (rejouées après application de la section `menus`) |
| `oblyon_apply_preset($key, $sections)` | Transaction, `dolibarr_set_const` par constante, `OBLYON_CURRENT_PRESET`, `MAIN_IHM_PARAMS_REV`+1 ; 1 / -1 / -2 inconnu |
| `oblyon_build_preset_data($name, $description, $sections, $author)` | Tableau prêt à écrire depuis la base (version 1, auteur = société) |
| `oblyon_write_preset_file($key, $data)` | Écrit `<instance>/<clé>.json` (dossier créé) ; 1 / -1 |
| `oblyon_export_preset($key, $name, $description, $sections, $makecurrent)` | « Enregistrer sous » ; -2 clé invalide, -3 clé du module, -4 existe déjà |
| `oblyon_update_preset($key, $sections, $name, $description)` | « Mettre à jour » un preset d'instance : fichier reconstruit depuis la base, version +1 ; -2 inconnu ou module |
| `oblyon_delete_preset($key)` | Supprime un preset d'instance (et `OBLYON_CURRENT_PRESET` si c'était lui) ; -2 inconnu ou module |
| `oblyon_import_preset($tmpfile, $key, $replace)` | Fichier téléversé → normalisé → écrit ; -5 fichier invalide, -3 / -4 comme l'export |
| `oblyon_presets_section_label($section)` / `oblyon_preset_text($text)` / `oblyon_preset_color($preset, $name)` | Libellé de section, texte traduit si clé de langue, couleur d'aperçu (`#CCCCCC` si absente) |
| `oblyon_preset_card_preview($preset, $key, $source)` | Aperçu d'une carte (capture `img/oblyon<clé>.png` si `source = module` et fichier présent, sinon dessin), partagé avec l'onglet utilisateur |
| `oblyon_print_preset_cards()` | Cartes (module puis instance) : capture `img/oblyon<clé>.png` ou dessin CSS, nom + badges, boutons Appliquer / Mettre à jour / Télécharger / Supprimer |
| `oblyon_print_preset_forms()` | Formulaires repliés « Enregistrer sous » (clé avec `textwithpicto`, nom, description) et « Importer » |

L'écran applique, met à jour et enregistre toujours un preset **en entier** ; le paramètre `$sections` n'est utilisé que par des appels programmés (liste vide = tout).

### Fonctions du gestionnaire de menus ajoutées en 3.4.0 / 3.5.0 (`core/menus/standard/oblyon.lib.php`)

| Fonction | Rôle |
|----------|------|
| `oblyon_flyout_enabled()` | Volets actifs : menus inversés + menu réduit + effet `flyout`, pas de menu caché ; petit écran ignoré quand la disposition mobile est active |
| `oblyon_mobile_nav_enabled()` | `OBLYON_MOBILE_LAYOUT` (défaut 1) et pas en mode impression |
| `oblyon_flyout_tree_enabled()` | L'arbre des sous-menus doit être imprimé (volets **ou** disposition mobile) |
| `oblyon_mobile_nav_button()` / `oblyon_mobile_nav_head()` / `oblyon_mobile_nav_toggle()` | Bouton hamburger de la barre, en-tête du tiroir (nom de société + fermer), chevron d'accordéon |
| `oblyon_flyout_context($set)` | Transmet `tabMenu` / `type_user` à `print_oblyon_flyout()` |
| `oblyon_flyout_tabmenu_all($context)` | Entrées `llx_menu` des volets, chargées une fois par page avec `leftmenu = 'all'` (3.9.3) |
| `oblyon_flyout_build_url($entry)` | Adresse d'une entrée de sous-menu |
| `print_oblyon_flyout($idsel)` | Reconstruit l'arbre complet d'un module (`print_left_oblyon_menu()` silencieux) en `ul.oblyon-flyout` |

### js/oblyon.js

Un seul fichier, chargé sur toutes les pages (`module_parts['js']`, adresse versionnée). Il lit les indicateurs exposés par le CSS du thème (`--oblyon-touchmenu-forced` et `--oblyon-reduce-hover` de `touchmenu.inc.php`, `--oblyon-flyout` de `flyoutmenu.inc.php`, `--oblyon-mobile` et `--oblyon-mobile-bp` de `mobile.inc.php`) et n'active que les blocs correspondants :

- décalage du contenu sous la barre haute inversée collante (hauteur réelle de la barre) ;
- tiroir mobile : ouverture/fermeture (`body.oblyon-mnav-open`, overlay, Échap), accordéon des sous-menus (`.is-mobile-open`), déplacement de la recherche et des favoris dans le tiroir en menus classiques ;
- listes sur téléphone : bouton « Filtres » inséré avant le tableau, compteur de filtres actifs, classe `table.oblyon-mfilter-open` ;
- mode tactile : tap-to-toggle des menus inversés, du menu réduit `hover` et des volets ; fermeture au tap extérieur ;
- positionnement des volets (niveau 1 fixe sous barre collante, repli en cas de débordement).

Tous les comportements bureau sont gardés par `mobileActive()` (largeur ≤ point de rupture) pour ne pas entrer en conflit avec le tiroir.
