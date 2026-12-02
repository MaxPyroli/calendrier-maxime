# Ma semaine TRAME — Maxime

Le résultat principal est **une page hebdomadaire**, conformément à la demande précisée : cours par jour, horaires de Paris et navigation entre semaines. Les salles ne sont pas affichées, sauf pour les cours donnés à l'ENPC (intitulé « (ENPC) », par exemple ACOST et MASYT) : `enpc.py` lit leur salle sur [l'emploi du temps de l'ENPC](https://emploidutemps.enpc.fr/) à chaque génération. Si plusieurs salles sont listées pour un même créneau (groupes), toutes sont affichées. Si le site est injoignable, la page est publiée sans salle. Aucun abonnement iCal n'est nécessaire. La page HTML fonctionne aussi en ouvrant le fichier localement.

**Vue semaine (ordinateur).** Sur un écran d'au moins 1000 px, la page s'ouvre en grille horaire : un jour par colonne, les heures à emplacements fixes de 08:00 à 19:00 (52 px par heure, élargies seulement si un cours sort de cette plage, pour pouvoir comparer la charge d'une semaine à l'autre), chaque cours à sa place réelle et à sa vraie durée, les cours simultanés côte à côte. L'en-tête de chaque jour donne son total d'heures de cours (chevauchements comptés une seule fois) et le résumé celui de la semaine. Les événements d'une journée ou de plusieurs jours sont des pastilles au-dessus de la grille ; une semaine transversale y est hachurée sur sa plage horaire réelle. L'eau suit l'heure réelle : jours passés remplis, colonne du jour descendue jusqu'à l'heure actuelle avec la vague et le pourcentage de la journée, jours futurs secs. Le bouton « Vue liste / Vue semaine » change de vue et le choix est mémorisé dans le navigateur ; sans choix, la liste verticale reste la vue des téléphones.

**Week-ends.** Seuls les jours du lundi au vendredi sont affichés, et l'intitulé de la semaine s'arrête au dernier jour affiché (« 19 octobre – 23 octobre 2026 »). Un samedi ou un dimanche réapparaît seulement s'il contient un événement, pour ne rien cacher. Ouverte un week-end sans événement, la page (et le bouton « Cette semaine ») affiche la semaine suivante plutôt qu'une semaine entièrement passée.

Chaque journée avec horaires précis affiche un fin repère coloré pour le début et la fin des cours. Un repère ocre « Pause déjeuner » indique seulement la durée libre autour de midi. Il est calculé à partir des cours affichés : ce n'est pas une pause officielle. Pour un atelier continu, aucune pause n'est inventée et une mention signale l'absence de précision.

Les événements qui durent toute la journée apparaissent en violet, sur une ligne à droite du jour. Ceux sur plusieurs jours apparaissent en bleu sur chaque jour concerné. Ils ne sont pas dupliqués dans la liste des cours. À l'inverse, un événement avec des horaires précis sur une seule journée, comme « Atelier (journée) » de 09:00 à 18:00, est une carte de cours normale même si son titre contient « journée » : c'est ce qui permet à la vague de progresser pendant l'atelier.

**Semaine transversale.** L'événement « Semaine transversale N » du calendrier court d'un lundi 09:00 à un vendredi 17:00. Plutôt que cinq cartes de jour presque vides, la page affiche **un seul bloc vertical** à l'aspect habituel : repères « Début · lundi 09:00 » et « Fin · vendredi 17:00 », fines graduations qui nomment chaque jour, et la vague habituelle qui descend de façon continue entre ces deux instants réels, avec son pourcentage à droite. Les autres événements de la semaine (par exemple « Travail personnel et collectif » le jeudi) sont posés dans le bloc à leur place sur cet axe ; si la semaine est très chargée, ils s'empilent et le bloc s'allonge. Le samedi et le dimanche ne sont pas affichés (voir ci-dessous). Le calendrier ne donne pas d'horaires par jour : la vague suit donc le temps réel de la semaine, nuits comprises, et aucun horaire n'est inventé.

La progression de la semaine forme une seule vague : toute date passée, y compris dans les semaines précédentes et même sans cours identifié, est remplie uniformément d'eau bleue et reste immobile. Le jour en cours est le seul à conserver la vague douce animée ; les jours futurs restent vides. La couche d'eau active est volontairement plus large et plus haute que la carte, mais elle est découpée par les bords arrondis de celle-ci. Son mouvement vertical, plus ample et plus lent, ne devient donc visible qu'à la surface basse, jamais au-dessus de la carte. Le pourcentage de la journée, sans libellé, se place à l'extérieur de la carte, à droite et à la hauteur moyenne de la vague ; il se recale aussi au redimensionnement, sans animer ses petits ajustements horaires. Chaque cours est présenté dans son propre bloc, sans bande colorée latérale. Les jours s'affichent sur une seule colonne, avec une largeur maximale de 640 px. L'animation est désactivée si l'appareil demande de réduire les animations. Ce repère n'est pas affiché quand la journée ne contient pas de créneau horaire exploitable.

## Mise en place gratuite : GitHub Actions + Pages (branche)

1. Dépôt **public** GitHub avec une branche `main` (ici `MaxPyroli/calendrier-maxime`).
2. Dans **Settings → Pages → Build and deployment**, choisir **Source : Deploy from a branch**, branche `main`, dossier `/ (root)`. Le site est donc servi directement depuis `index.html` à la racine.
3. Le workflow `.github/workflows/calendar.yml` (« Actualiser le calendrier ») s'exécute toutes les six heures (minute 17 UTC), à la demande (**Actions → Actualiser le calendrier → Run workflow**) et à chaque modification du code de génération sur `main`. Il lance les tests, télécharge la source, régénère `index.html` et `audit.json`, puis les commit avec `github-actions[bot]` seulement si la génération a réussi et si les fichiers ont changé. La permission `contents: write` est déclarée dans le fichier ; aucun secret n'est nécessaire.
4. Ouvrir `https://maxpyroli.github.io/calendrier-maxime/`. Ajouter cette adresse aux favoris, ou à l'écran d'accueil du téléphone (la page s'installe aussi comme application).

La date de mise à jour change à chaque exécution : le dépôt reçoit donc environ quatre commits automatiques par jour. Pages est disponible pour les dépôts publics avec GitHub Free et les runners standard Actions sont gratuits pour les dépôts publics. Les données affichées et le code sont publics. Les descriptions ne sont pas affichées ; elles servent uniquement au filtrage.

Les tâches planifiées peuvent être retardées par GitHub. Elles sont désactivées après 60 jours sans activité dans un dépôt public ; les commits automatiques comptent en principe comme activité, mais vérifier Actions de temps en temps et réactiver le workflow si nécessaire. Ce service n'est donc pas une notification garantie de changement de salle de dernière minute. La date de mise à jour figure en bas de page. En cas d'échec de téléchargement ou de validation, le dernier déploiement reste en place.

## Exécution locale

Python 3.11 ou supérieur :

```sh
python -m venv .venv
# Windows : .venv\Scripts\activate
# macOS / Linux : source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python weekly.py
```

Ouvrir `index.html` (à la racine, c'est aussi le fichier servi par Pages). Pour une autre date ou une source téléchargée :

```sh
python weekly.py --week 2026-09-28
python weekly.py --input source.ics --week 2026-10-05
```

La page contient 25 semaines : douze avant et douze après la semaine choisie. Les flèches et le sélecteur naviguent dans cette période. À l'ouverture, la page affiche directement la semaine en cours et défile jusqu'au jour actuel (le lundi, premier jour de la semaine, elle reste en haut) ; la semaine choisie à la génération n'est qu'un repère pour la plage de 25 semaines. Le bouton « Cette semaine » fait de même et, dans une ancienne copie dont la plage ne contient plus aujourd'hui, revient à la limite disponible sans défiler. Le fichier local est un instantané ; la version hébergée est reconstruite automatiquement. Recharger la page pour voir une nouvelle génération.

## Menu de la cantine (myMRS)

`menu.py` se connecte à myMRS, récupère le planning des repas et produit `menu.html`, une page étroite prévue pour être intégrée dans Notion. Seuls les plats sont publiés : ni nom, ni solde, ni badge. L'étape du workflow est facultative : sans secrets ou en cas d'échec, le calendrier est publié normalement et le dernier menu en ligne reste en place.

**Onglet « Cantine » dans le calendrier.** La page du calendrier a deux onglets, « 📅 Calendrier » et « 🍴 Cantine ». L'onglet Cantine affiche le même menu que `menu.html` (émojis, couleurs par station, badge « Semaine du goût », jour précédent / suivant, menu de demain dépliable, avertissement si le menu n'est pas actualisé depuis plus de 36 h). Les règles d'émojis et de couleurs sont reprises de `template_menu.html` au moment de la génération du code de l'onglet. `weekly.py` embarque une copie de `menu.json` dans la page (affichage immédiat, même hors connexion), puis la page relit `menu.json` à l'ouverture de l'onglet pour être à jour sans attendre une régénération. `#cantine` à la fin de l'adresse ouvre directement l'onglet. `menu.html` (pour Notion) et le workflow du menu ne sont pas modifiés.

Accès, par ordre de préférence (Settings → Secrets and variables → Actions) :

1. `MYMRS_LOGIN` + `MYMRS_PASSWORD`, durable. Si le mot de passe commence par un caractère spécial et que le champ le refuse, fournir `MYMRS_PASSWORD_HEX` à la place : le mot de passe en hexadécimal. Dans la console du navigateur : `[...new TextEncoder().encode(prompt('Mot de passe ?'))].map(b=>b.toString(16).padStart(2,'0')).join('')`.
2. `MYMRS_TOKEN`, le jeton de l'appli (`token=` dans la requête `connexion.cfc`), sans mot de passe mais **susceptible d'expirer après quelques jours** : le journal indique alors « Jeton refusé ou expiré ».

Les jours de semaine, de 7 h à 14 h 30 (heure de Paris), le workflow repasse toutes les 30 minutes mais ne contacte myMRS que si `menu.json` ne contient encore aucun menu pour aujourd'hui (`python menu.py --only-if-missing`) : quand myMRS publie tard, le menu apparaît donc dans la demi-heure.

Un lancement manuel du workflow avec l'option « essai » affiche la forme des réponses et le menu obtenu sans rien publier.

```sh
export MYMRS_LOGIN=... MYMRS_PASSWORD=...
python menu.py
```

Les formes de réponse sont déduites du code public de l'appli ; `tests/test_menu.py` les vérifie avec des données factices.

## Filtrage et limites explicites

Correction du 29/09/2026 fondée sur le livret M2 TRAME 2026–2027 fourni : les UE obligatoires « Réseaux et territoires » (p. 5), « Transitions socio-écologiques et environnementales » (p. 6), « Planification, gouvernance, politiques et action publique » (p. 7) et « Usages, usagers, pratiques sociales » (p. 8) sont reconnues explicitement, en plus des enjeux et controverses déjà couverts. Les intitulés de professionnalisation (p. 39) sont également reconnus. Les intitulés abrégés exacts « Transition » et « Transitions » sont rattachés à l'UE commune ; « High tech / low tech » est rattaché au cours RIS et exclu. Les choix personnels d'options restent ceux indiqués par Maxime, même lorsqu'un cours non choisi figure au catalogue TM. Aucun numéro UE seul n'autorise un événement : ces numéros se répètent entre blocs.

`rules.json` contient les motifs nommés. Normalisation des accents, casse, apostrophes, tirets, ponctuation et entités HTML. Le titre et la description sont examinés séparément. **Exclusion prioritaire**, puis liste d'autorisation ; un cours inconnu est masqué et consigné dans `audit.json`. Les expressions reconnaissent les noms complets des cours avec des préfixes UE/EC et suffixes de salle ; il ne s'agit pas d'une recherche générique du mot « transport ».

- ACOST / Analyse et conception des systèmes de transport est autorisé ; Conception systèmes transport et mobilité est exclu.
- Économie des réseaux est autorisé à tous niveaux. Économie des transports débutants n'est pas assimilé à ce cours et reste masqué.
- SIG est exclu sauf lorsque le même champ précise les données de mobilité autorisées.
- Les intitulés « Atelier », « Atelier (journée) », ateliers TM, restitutions et certains suffixes de salle sont considérés comme le projet commun. Tout atelier portant un autre nom doit être explicitement reconnu.
- « Semaine transversale 1 » et « Semaine transversale 2 » (titre exact) sont retenues : voir l'affichage dédié plus haut. Un titre qui ajoute autre chose reste masqué.
- Confirmés par Maxime le 19/10/2026 (titres complets) : « Données territoriales et de mobilité » (avec suffixe de groupes), « Séminaire pro », « Travail personnel et collectif », « Présentation recherche stages … », « Forum des métiers » et « Férié ». Les règles sont volontairement strictes : un intitulé voisin reste masqué. Les codes historiques EC seuls ne suffisent pas à établir une équivalence avec les cours attribués.
- Une description listant à la fois un cours autorisé et un cours exclu provoque l'exclusion : revoir le rapport pour les descriptions génériques.
- Aucun filtre d'année n'est appliqué à la source ; seule la fenêtre hebdomadaire limite l'affichage.

La source réelle contient des intitulés historiques dont l'équivalence au profil actuel n'est pas démontrée. Ajouter des alias dans `rules.json` seulement après confirmation pédagogique, puis relancer le workflow. Consulter `audit.json` localement, ou télécharger l'artefact `audit-filtrage` d'une exécution GitHub (conservé sept jours). `classification` indique keep/exclude/unknown et `kept` la décision finale.

Les récurrences sont développées par `recurring-ical-events` avec les exceptions et fuseaux. Les événements annulés ne sont pas affichés. Les journées entières et événements sur plusieurs jours sont pris en compte. Par prudence, une série récurrente contenant une exception interdite ou ambiguë est entièrement masquée : cela évite de réintroduire une occurrence interdite par sa règle de récurrence. Une exception sans texte hérite du maître autorisé.

## Ancienne piste iCal

`filter_calendar.py` conserve le moteur et une commande d'export optionnelle (`python filter_calendar.py`). Le workflow principal **ne génère ni ne publie de nouveau fichier .ics**. Cette piste est conservée pour une éventuelle reprise ; les UID, dates, SEQUENCE, règles de récurrence, alarmes et fuseaux des événements gardés restent préservés dans cet export.

## Fichiers et reprise

- `weekly.py` : génération hebdomadaire et développement des récurrences ; écrit `index.html` et `audit.json`.
- `.github/workflows/calendar.yml` : tests, génération et publication automatiques.
- `sw.js`, `install.js`, `manifest.webmanifest`, icônes : installation en application et consultation hors connexion (le réseau est essayé d'abord, le cache sert de secours).
- `template.html` : interface autonome, données distantes insérées comme texte.
- `filter_calendar.py`, `rules.json` : moteur de filtrage.
- `tests/test_calendar.py` : cas de filtrage, récurrence, stabilité, sécurité d'affichage.
- `MEMOIRE.md` : historique, vérifications et tâches restantes.

## Références

- [Source publique M2 TM](https://calendar.google.com/calendar/ical/m2.tm.orga%40gmail.com/public/basic.ics)
- [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Facturation Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [Déclencheurs et limites des tâches planifiées](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
- [Bibliothèque icalendar](https://icalendar.readthedocs.io/en/latest/how-to/usage.html)
