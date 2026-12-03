# Changelog

## Non publié
- 📱 **Titres de vidéos qui sortaient de l'écran** : un nom sans espaces (« I.Know.What.You.Did.Last.Summer.1997… ») débordait à droite au téléphone ; il passe maintenant à la ligne.
- 📜 **L'étape en cours toujours visible pendant une recherche** : au téléphone, la liste des étapes d'une recherche YouTube (ou d'un téléchargement) grandissait sans arrêt, l'étape en cours finissait sous l'écran et la page sautait pour la suivre. Maintenant on ne montre que l'étape en cours et les 2 d'avant ; les plus anciennes sont repliées sur une ligne « ▸ N étape(s) faite(s) » (un toucher les montre). La fenêtre reste petite et ne bouge plus. Le cadre « Dernier traitement » ne reste plus collé en haut de l'écran quand aucun lot ne tourne (il cachait la page).
- 💿 **Nouvelle icône** : un disque vinyle avec une flèche de lecture (MouFlip, qui télécharge des clips, avait la même icône que lui ; il a maintenant la sienne). Remplacés : `icons/mouflopening.svg`, les trois PNG (512, 192, 180) et le favicon 32 px.
- 🪟 **« Revenir à MouFloster / MouFlanga ? » dans la fenêtre du kit commun** (boutons « Revenir » et « Rester ici »), la même que dans MouFloster, au lieu de la fenêtre native du navigateur.

## [1.1] - 2026-10-27
- 📁 **Les onglets Animes, Séries et Films reviennent tout seuls** : après un redémarrage du serveur, MouFlopening démarrait une seconde avant la fin du montage du NAS, calculait ses onglets sur un dossier vide (seul « Animes ⚠️ introuvable » restait) et ne les recalculait jamais avant le prochain redémarrage. Les onglets se recalculent maintenant dès que les dossiers apparaissent (au plus une vérification toutes les 15 secondes, seulement tant qu'un onglet manque ou est introuvable). Un partage qui disparaît un instant ne vide jamais les onglets déjà connus.
- 🗂️ **Ouverture beaucoup plus rapide : index SQLite de la médiathèque** (`data/index.sqlite`). Avant, chaque ouverture parcourait tout le NAS (1 712 titres et 1 725 saisons : 5,5 secondes à froid, 0,8 s ensuite). Chaque titre est maintenant mémorisé avec la date de son dossier et celle de ses saisons : un titre inchangé n'est pas relu (**0,03 seconde**), un thème qui arrive ou un dossier renommé ou effacé est vu tout seul, et la liste est identique à l'ancienne. L'index est préparé au démarrage, avec un contrôle complet toutes les 15 minutes en arrière-plan. S'il est absent ou abîmé, tout est recalculé une fois, sans rien perdre. La recherche des copains l'utilise aussi.
- 🚫 **Bandes-annonces et vidéos parlées jamais proposées** : une vidéo dont le titre contient bande-annonce, trailer, teaser, extrait, scène, interview, making of, critique, review, réaction, analyse, podcast, film complet, épisode… est écartée de la liste (pas seulement reléguée en bas) : on y parle, ce n'est pas un thème. Les mots sont cherchés en entier, sans accents (« Bande-annonce » comme « BANDE ANNONCE »), et un mot qui fait partie du titre cherché ne compte pas (le film « The Interview »). Quand il ne reste rien, mieux vaut aucun choix qu'une bande-annonce.
- 🔎 **Recherche YouTube élargie et plus précise** : douze formulations pour un film et quatorze pour une série (theme, **main theme**, theme song, **opening**, opening theme, title sequence, générique, générique de début, thème principal, soundtrack, OST, score…), au lieu de six. Le titre cherché doit se trouver dans la vidéo, sinon elle est écartée (avant, des vidéos sans rapport remontaient avec de bons mots-clés) ; « main theme », « theme song », « opening »… font monter une vidéo ; reprise, réaction, compilation, « best of », parodie, nightcore, mashup… la font descendre ; une chaîne officielle ou musicale gagne quelques points ; un titre tout seul (qui peut être une chanson) passe après une vidéo qui dit « theme ». La correspondance est mieux étalée (avant, beaucoup de choix affichaient 100 %), et **chaque choix dit pourquoi il est proposé** (« le titre exact, « main theme », chaîne officielle ou musicale »).

## [1.1] - 2026-10-26
La version affichée est maintenant « 1.1 » suivie du nombre de mises à jour (avant, elle était lue ici et restait bloquée à 1.0.1 quand les entrées étaient « Non publié »).
- 🌙 **Lot de nuit moins répétitif** : un film ou une série absent de ThemerrDB n'est revérifié qu'une fois par semaine (avant : près de 200 recherches TheMovieDB, Emby et ThemerrDB inutiles chaque nuit) ; une panne de ThemerrDB ou de TheMovieDB (« a répondu 503 »…) est une panne passagère, retentée la nuit suivante.
- 📨 **Compte rendu Telegram : seulement ce qui est nouveau**. Les titres sans thème déjà signalés tiennent en une ligne (« 📋 195 titres toujours sans thème ») ; pas de message du tout s'il n'y a rien de neuf (avant : « 196 sans thème » chaque nuit).
- 🆕 **Arrivés dans Emby** (compte rendu commun avec MouFloster) : pour chaque titre ajouté depuis le dernier compte rendu, son générique (posé cette nuit, déjà là, à chercher) et son poster (à faire ou fait, d'après MouFloster), avec le nombre de posters à faire et l'adresse de MouFloster. Sans MouFloster, la liste est lue dans Emby (sans les posters).
- ⏭ **Enchaîner** (case sur la fiche d'un titre) : une fois le générique posé, passage tout seul au titre suivant de la liste, recherche lancée ; bouton « ⏭ Titre suivant » pour passer sans rien enregistrer. Avec le filtre « Saison sans thème », la saison à faire est choisie directement.
- ⏭ **« Titre suivant » avance toujours** (correctif du 26/10) : après un générique posé ou une recherche sans résultat, le titre sort de la liste « sans thème » ; le bouton revenait alors au premier titre sans générique laissé de côté plus haut. Il passe maintenant au titre qui suit dans la liste, même si ceux d'avant n'ont toujours pas de générique (à refaire plus tard).
- 🖼️ **« Poster dans MouFloster »** sur la fiche d'un titre : MouFloster s'ouvre sur ce titre (identifiant TheMovieDB d'après Emby) et cette saison, avec un lien pour revenir ici. Adresses de MouFloster dans ⚙️ Réglages → Connexions (devinées s'il est sur le même serveur).
- 🎵 **Générique cherché à la demande de MouFloster** : après l'envoi d'un poster, MouFloster demande directement le générique validé (ThemerrDB, AnimeThemes) du titre, sans qu'on ait à ouvrir MouFlopening.
- 🔗 **Applis voisines** (⚙️ Réglages → Connexions) : les applis MouFl du même serveur se parlent avec une clé créée toute seule (`voisins.py`, identique dans MouFloster et MouFlopening) ; « 📥 Reprendre les réglages de » copie Emby, TheMovieDB ou Telegram d'une autre appli. Les clés ne s'affichent jamais (4 derniers caractères seulement). La clé TheMovieDB et le Telegram de MouFlanimeXer sont cherchés à côté de l'appli, plus à un chemin écrit en dur.
- 🗜️ **Liste compressée** (gzip) : 546 Ko → 51 Ko à chaque rechargement, au téléphone ; pages et réponses compressées dans les quatre applis (`compression.py`).
- 🎨 **Onglets et puces lisibles** : l'onglet choisi (et la saison choisie) est maintenant vert vif, les autres sombres ; le style commun des boutons inversait les couleurs.
- 🧰 **Installable chez d'autres**, comme MouFloster : identifiant créé à la première ouverture de la page (depuis le réseau local seulement), `install.sh` complet (python3-venv, ffmpeg, service, mise à jour chaque nuit/heure/minute ou jamais), valeurs par défaut neutres (adresse d'Emby vide, dossiers à choisir, anciens thèmes dans `data/anciens-themes` tant qu'aucun dossier n'est choisi), déploiement qui marche depuis n'importe quel dossier.

## [Non publié] - 2026-10-20
- 🎨 **Interface commune, version 2** (identique dans les cinq applis) : les fenêtres et les bulles de message suivent les couleurs du skin choisi, les fenêtres plus hautes que l'écran défilent avec leurs boutons collés en bas, la touche « retour » du téléphone ferme la fenêtre ouverte au lieu de quitter l'appli, et le **logo de l'en-tête et l'icône de l'onglet changent de couleur avec le skin**.
- 🖌️ **Skins et couleurs au choix, par compte** (bouton 🎨 Apparence) : trois skins officiels, Violet cinéma, Océan et Papier, partagés par toutes les applis.

## [Non publié] - 2026-10-17
- ✂️ **Lien collé à la main : jusqu'à 60 minutes** (avant 25) : on peut coller une bande originale entière et découper le bon passage dans l'éditeur.
- 🍪 **Cookies YouTube en dernier recours** : avec des cookies périmés, YouTube ne donnait plus que des vignettes, même pour une vidéo normale, et tous les téléchargements échouaient. Ils sont maintenant essayés seulement après un refus (vidéo réservée aux adultes, connexion demandée…) ; une vidéo normale se télécharge toujours sans.
- 🔞 Vidéo YouTube réservée aux adultes : le message dit maintenant quoi faire (coller les cookies de ton compte YouTube dans ⚙️ Réglages → Cookies YouTube) au lieu de « choisis-en une autre ».
- 👁 Page de connexion : case « Afficher le mot de passe » pour voir ce qu'on tape.
- 🔒 **Audit de sécurité des comptes copain** : un test essaie chaque adresse de l'appli avec un compte copain (seule sa page de génériques passe) et sans connexion (tout est refusé sauf la page de connexion). Identifiants « .. » ou commençant par « . » ou « _ » refusés ; une erreur envoyée par le navigateur ne peut plus fabriquer de fausses lignes dans le Journal.
- Plus de bulles à répétition pendant un téléchargement : la progression (« Téléchargement depuis YouTube : 22 % »…) était recopiée en bulle en bas de l'écran à chaque mise à jour. Elle garde son aspect mais n'est plus prise pour un message à afficher en bulle ; les vrais résultats (réussite, erreur) s'affichent toujours en bulle.

## [1.0.1] - 2026-10-12
- 🔄 Bouton **Redémarrer l'appli** dans ⚙️ Réglages → Général (commun aux quatre applis). Il prévient si un générique est en cours de téléchargement.
- Le message « dossier de médiathèque introuvable » n'est plus figé : l'état des dossiers est revérifié à chaque chargement.
- Saisons : une fiche AnimeThemes d'une autre série est refusée (« Dragon Ball Super » pour la saison 2 de Dragon Ball).
- Un générique supprimé à la main est mis de côté : le lot de nuit ne le remet plus tout seul.

## [1.0.0] - 2026-10-07
- 👥 **Comptes copains** (⚙️ Réglages → Comptes) : page « 🎵 Trouver un générique » rien que pour eux ; ils récupèrent les génériques déjà validés de l'admin (lecture seule) ou un générique validé par la communauté (ThemerrDB pour films et séries, AnimeThemes pour les animes). Jamais de recherche YouTube libre, jamais rien de modifié chez l'admin ; liens de téléchargement créés par le serveur
- ⚙️ Réglages en onglets (Général · Dossiers · Connexions · Comptes), communs aux quatre applis
- Ouverture depuis MouFlanga : bandeau et proposition de revenir une fois le générique posé
- Lot de nuit : la saison 1 n'est plus cherchée automatiquement (doublon du générique de la série)

## [0.26.1] - 2026-10-07
- Ouverture depuis MouFlanga (`?dossier=…&de=MouFlanga&retour=…`) : bandeau « envoyé par MouFlanga » et, une fois le générique en place, question « Revenir à MouFlanga ? » (même chose pour MouFloster)
- Lot de nuit : la **saison 1** n'est plus jamais cherchée automatiquement (son générique est celui de la série : doublon dans Emby, même quand le thème de la série a été choisi à la main). Elle se choisit à la main si besoin.

## [0.26.0] - 2026-10-06
- Alerte Telegram « redémarrage inattendu » : si l'appli a planté ou si le serveur a redémarré, un message part dès qu'elle repart (avec les dernières erreurs du journal en cas de plantage) ; case à cocher dans ⚙️ Réglages
- Messages toujours visibles : quand un message apparaît hors de l'écran après un appui (en haut ou en bas de la page), il s'affiche aussi dans une bulle en bas de l'écran (kit commun `ui/mou-ui.js`)

### Ajouté
- 📨 **Telegram : un sujet par appli** (Réglages → Lot de nuit & Telegram) : champ « Sujet du groupe » et bouton « 🔎 Détecter le groupe et le sujet » ; vide = comportement d'avant. Le sujet n'est jamais repris d'une autre appli.
- 🕘 **Anciens thèmes** : sur la fiche d'un titre, la liste de ses anciens thèmes (du plus récent au plus ancien) à écouter et à **restaurer** ; « ↩️ Annuler le dernier remplacement ». Restaurer met le thème actuel de côté, rien n'est jamais supprimé
- ✂️ **Coupe automatique** (Réglages → Volume) : les nouveaux thèmes plus longs que la durée choisie sont coupés avec un fondu de sortie (désactivée par défaut ; jamais pour un thème coupé avec l'éditeur)
- 🔁 **Titres mis de côté plus malins** : la raison et la date sont enregistrées (affichées sur la fiche et au survol), les titres sont retentés automatiquement après N jours (Réglages → Lot de nuit, 30 par défaut, 0 = jamais), et le bouton « Réessayer les mis de côté » les remet tout de suite dans « sans thème »
- 🛡️ **NAS vérifié avant chaque lot** (téléchargement, lot de nuit, normalisation) : si un dossier de la médiathèque est inaccessible, le lot s'arrête sans rien toucher ni mettre de côté, et le compte rendu Telegram le signale

### Amélioré
- Compte rendu Telegram de la nuit : envoyé aussi quand il n'y a que des échecs, avec les titres sans thème regroupés par raison (pas dans ThemerrDB, aucun générique trouvé, panne passagère…)

### Corrigé
- La normalisation ne peut plus rester bloquée « en cours » après une erreur de lecture du NAS

## [0.25.2] - 2026-10-06

### Corrigé
- « Erreur interne : PermissionError » quand le NAS refuse l'écriture dans un dossier (vu sur « Demon Slayer / Specials ») : les restes d'un essai précédent (`theme.nouveau.partiel…`) sont retirés avant d'écrire, et si l'écriture reste impossible, un message clair explique pourquoi (fichier temporaire bloqué ou dossier en lecture seule) ; l'ancien thème est toujours conservé

## [0.25.1] - 2026-10-06

### Corrigé
- Pendant un lot, une recherche manuelle ou l'ouverture de l'éditeur pouvaient ne rien afficher (la liste relue entre-temps faisait croire à un changement de titre)
- Seules les vraies pannes passagères (réseau, écriture, YouTube qui demande de réessayer) évitent la mise de côté ; une vidéo trop longue ou bloquée reste un échec définitif

## [0.25.0] - 2026-10-05

### Corrigé (audit complet)
- Changer de titre pendant une recherche pouvait afficher les résultats de l'ancien titre et enregistrer le thème dans le mauvais dossier : la recherche précédente est maintenant arrêtée et ses résultats ignorés
- Le remplacement d'un thème ne laisse plus jamais le titre sans thème : l'ancien est d'abord copié dans les anciens thèmes, puis remplacé d'un coup ; deux sauvegardes dans la même seconde ne s'écrasent plus
- Une panne passagère (AnimeThemes injoignable, erreur d'écriture sur le NAS) ne met plus le titre « de côté » : il sera retenté au prochain lot
- « Normaliser » refait bien le travail après un changement de niveau en dB (le niveau est retenu pour chaque fichier)
- Normalisation : les originaux de deux titres au même nom (ex. deux années différentes) ne s'écrasent plus
- Un lot ne peut plus rester bloqué « en cours » après une erreur de lecture du NAS
- « Arrêter » pendant le lot de nuit arrête tout le lot, pas seulement l'onglet en cours ; le journal du lot de nuit garde tous les onglets
- Les thèmes rangés dans un dossier `theme-music` peuvent être supprimés et dédoublonnés
- « ✂️ Éditer d'abord » accepte tous les liens (youtu.be, liens avec options, autres sites) comme « Utiliser ce lien »
- Liens directs vers un fichier audio (durée inconnue) acceptés
- Pendant un lot, la liste n'est plus relue toutes les 2 secondes (le lecteur ne se coupait plus) : seulement quand un titre est terminé
- La mise à jour automatique de yt-dlp attend la fin d'un téléchargement manuel
- Petites erreurs serveur corrigées (fichier envoyé laissé dans /tmp, limite de taille des envois, paramètres invalides)

## [0.24.2] - 2026-10-05

### Amélioré
- README entièrement en français et à jour (fonctionnalités, installation, utilisation), captures d'écran refaites (page Réglages et éditeur audio ajoutés)
- Menu et aide de la ligne de commande traduits en français

## [0.24.1] - 2026-10-05

### Amélioré
- L'explorateur de dossiers de la page Réglages est maintenant un outil commun aux trois applis (`fs_browser.py` et `ui/mou-settings.js`)

### Corrigé
- Sur téléphone, les champs de chemin (avec le bouton « Parcourir ») étaient écrasés à quelques pixels de large

## [0.24.0] - 2026-10-05

### Ajouté
- Réglages : nouveau cadre « 🔊 Volume des thèmes » pour choisir le niveau de normalisation en dB (89 par défaut, entre 70 et 100). Pris en compte tout de suite, sans redémarrage ; les thèmes déjà en place se ramènent au nouveau niveau avec « Normaliser les thèmes existants »

### Amélioré
- Le style et les petits outils de la page Réglages sont maintenant dans deux fichiers communs (`ui/mou-settings.css` et `ui/mou-settings.js`), pour avoir la même page dans les trois applis

## [0.23.4] - 2026-10-05

### Corrigé
- Thème personnalisé par lien : les liens YouTube courts ou avec des options (youtu.be, &t=, &list=, m.youtube, shorts) étaient refusés sans explication (« téléchargement ou conversion impossible », rien dans le Journal). Ils sont maintenant reconnus, les autres sites publics sont essayés, et un lien refusé est expliqué et écrit dans le Journal

## [0.23.3] - 2026-10-05

### Amélioré
- Éditeur audio : couleurs aux couleurs des apps MouFl (fond gris foncé, vert pour la courbe, les poignées et le bouton ENREGISTRER)

## [0.23.2] - 2026-10-05

### Corrigé
- Éditeur audio sur téléphone : la courbe du son était écrasée (invisible) quand l'écran était étroit

### Amélioré
- Éditeur audio refait en plein écran, pensé pour le téléphone : grande courbe centrale en barres (réglée sur le niveau du morceau), règle du temps, poignées bleues avec languettes, boutons − / + pour ajuster le début et la fin à 0,1 s près, zoom ⊖ ⊕, gros bouton Écouter avec « aller au début » et « écouter la fin », fondus d'entrée et de sortie en − / + (0,5 s), bouton ENREGISTRER en haut

## [0.23.1] - 2026-10-05

### Corrigé
- Éditeur audio : la vidéo YouTube (ou le son) en cours d'écoute se coupe dès qu'on lance l'édition, au lieu de continuer à jouer pendant qu'on coupe le son

## [0.23.0] - 2026-10-05

### Ajouté
- Éditeur audio « ✂️ » : courbe du son, zoom (boutons ➕ ➖, pincement au doigt, molette), défilement, poignées verte (début) et rouge (fin) pour couper les parties indésirables (intro de chaîne…), boutons « Début ici » / « Fin ici » pour une coupe précise à l'oreille, écoute de la partie gardée avec aperçu des fondus, fondu d'entrée et de sortie réglables. Pensé pour le téléphone
- Accessible depuis : « ✂️ Éditer ce thème » (thème actuel), le bouton ✂️ à côté de « Utiliser » sur chaque proposition, et « ✂️ Éditer d'abord » dans « Utiliser mon propre thème » (lien ou fichier)
- À l'enregistrement le thème est converti en MP3 et remis au volume habituel ; l'ancien thème est mis de côté (pas supprimé). Les copies de travail sont effacées au bout de 6 h

## [0.22.0] - 2026-10-05

### Ajouté
- « 🎵 Utiliser mon propre thème » sur chaque série, saison ou film : coller un lien (YouTube, ou autre site pris en charge par yt-dlp comme SoundCloud) ou envoyer un fichier audio de son ordinateur (mp3, m4a, flac, ogg, wav… 150 Mo maximum). Le thème est converti en MP3, mis au même volume que les autres, et remplace l'actuel (l'ancien est mis de côté, pas supprimé). Pratique pour choisir le thème d'un héros plutôt qu'un générique de saison
- Les liens vers le réseau local ou une adresse privée sont refusés (l'appli ne sert pas à atteindre le réseau de la maison)

## [0.21.1] - 2026-10-05

### Corrigé
- Une saison (y compris la saison 1) qui aurait exactement le même thème que la série n'est plus enregistrée, et le contrôle « Doublons de saisons » la signale aussi : une saison sans fichier propre reprend la musique de la série, alors qu'un fichier identique mais distinct peut faire repartir la musique en entrant dans la saison

## [0.21.0] - 2026-10-05

### Ajouté
- Réglages · Dossiers : chaque sous-dossier du dossier des médiathèques est proposé avec une case à cocher et un menu « Films / Séries / Animes » (le type est deviné d'après le nom, modifiable ; un dossier au nom inconnu s'active en choisissant son type)
- Réglages · Dossiers : « ➕ Ajouter un dossier » pour un dossier situé ailleurs, et explorateur « 📂 Parcourir » pour naviguer dans les dossiers du serveur au lieu de taper un chemin (il ne montre que des dossiers et ne modifie rien)
- Contrôle « 🔎 Doublons de saisons » : repère les saisons qui ont exactement le même thème que la série (saison 1 exceptée) ou qu'une autre saison, et permet de les remettre dans « sans thème » (les fichiers vont dans le dossier des anciens thèmes, rien n'est supprimé)
- Réglages · Cookies YouTube (facultatif) : coller un fichier cookies.txt pour aider quand YouTube demande une connexion ou refuse un téléchargement. Gardé sur le serveur (droits 600), jamais affiché ni écrit dans le Journal
- Réglages · Lot de nuit : option « Remplir aussi les saisons des animes »

### Corrigé
- Animes : une saison 2 ou plus ne reçoit plus automatiquement le même thème que la série ou qu'une autre saison (cas où AnimeThemes n'a pas de fiche propre à la saison et où la recherche retombait sur celle de la saison 1) : elle reste « sans thème » pour un choix manuel. L'origine de chaque thème est mémorisée (data/theme_sources.json)

## [0.20.0] - 2026-10-05

### Ajouté
- Page « ⚙️ Réglages » (bouton en haut de la page, à la place de « Clé Emby » et « Clé TMDB ») qui regroupe tout : adresse et clé API d'Emby, clé TheMovieDB, dossier des médiathèques, dossier des anciens thèmes, lot de nuit et bot Telegram. Les onglets trouvés dans le dossier choisi sont affichés
- Changer les dossiers redémarre l'appli toute seule (quelques secondes) pour les relire ; l'adresse d'Emby, les clés et Telegram sont pris en compte tout de suite
- Rien n'est enregistré si le dossier est introuvable sur le serveur ou si Telegram refuse le jeton

### Modifié
- Le panneau « Lot de nuit » quitte la page d'accueil pour la page Réglages

## [0.19.0] - 2026-10-05

### Ajouté
- Lot de nuit : chaque nuit à l'heure choisie (3 h par défaut), l'appli cherche les thèmes manquants de tous les onglets (mêmes règles que le lot manuel) puis envoie un compte rendu illustré d'emojis sur Telegram. Aucun message n'est envoyé quand rien de nouveau n'a été trouvé
- Panneau « 🌙 Lot de nuit & compte rendu Telegram » sur la page : activer, choisir l'heure, régler le bot Telegram (jeton + identifiant de discussion, vérifiés par un message de test), « Lancer maintenant ». Le jeton est gardé dans data/secrets.env, jamais sur GitHub ni renvoyé à la page ; à défaut, la config Telegram de MouFlanimeXer est reprise si elle existe sur la même machine

## [0.18.0] - 2026-10-05

### Ajouté
- Mise à jour automatique de yt-dlp : au démarrage de l'appli puis chaque jour (en attendant qu'aucun lot ne tourne). YouTube change souvent et yt-dlp suit : l'appli reste à jour sans intervention

### Amélioré
- Un `theme.mp3` vide ou tronqué (moins de 8 Ko : reste d'un ancien plugin ou d'un téléchargement cassé) compte maintenant comme « sans thème » : il réapparaît dans la liste, est pris en compte par le lot automatique, et l'ancien fichier est mis de côté au remplacement

## [0.17.1] - 2026-10-05

### Amélioré
- Quand un traitement automatique est terminé, un bouton « ✕ Fermer » apparaît dans la fenêtre « Dernier traitement » : il retire la fenêtre et la barre verte « Terminé », qui ne reviennent pas au rechargement de la page (elles réapparaissent au prochain traitement)

## [0.17.0] - 2026-10-05

### Amélioré
- « ⏭ Mettre de côté » pendant une recherche l'arrête tout de suite (la page n'attend plus la fin, et le serveur cesse de chercher sur YouTube à l'étape suivante) puis met le titre de côté

## [0.16.5] - 2026-10-05

### Corrigé
- « Introuvable dans Emby (pas encore scanné ?) » s'affichait à tort pour des films pourtant présents (Destination finale 4, Me Time - Enfin seul !, OSS 117, Terminator, Troie…) : la recherche texte d'Emby les ratait. L'application charge maintenant la liste complète des films/séries d'Emby (gardée 2 minutes) et retrouve chacun par le nom exact de son dossier (accents et majuscules ignorés, « Films HD » / « Films 4K » distingués). L'ancienne recherche reste en secours
- Conséquence : l'identifiant TheMovieDB et le titre original d'Emby sont retrouvés, et Emby est bien rafraîchi après l'enregistrement d'un thème

## [0.16.4] - 2026-10-05

### Amélioré
- Si le thème de la communauté (★) ne peut pas être téléchargé (vidéo bloquée par YouTube pour droits d'auteur…), la page lance tout de suite la recherche YouTube normale, sans cette vidéo, pour proposer d'autres choix au lieu de rester bloqué

## [0.16.3] - 2026-10-05

### Amélioré
- Les thèmes choisis par la communauté (ThemerrDB) peuvent maintenant durer jusqu'à 25 minutes (limite de 10 minutes pour les autres vidéos YouTube) : plusieurs étaient refusés « trop longue » à tort
- Les refus de YouTube sont expliqués précisément : durée réelle de la vidéo quand elle est trop longue, ou « YouTube bloque cette vidéo (droits d'auteur / pays) » quand le titre est bloqué pour cause de contenu protégé (cas de Man of Steel)

## [0.16.2] - 2026-10-05

### Corrigé
- Quand une mise à jour redémarre l'appli au milieu d'un téléchargement, le fichier temporaire « theme.nouveau.partiel » restait dans le dossier du film. Il est maintenant retiré automatiquement au démarrage (s'il date de plus de 10 minutes)

## [0.16.1] - 2026-10-05

### Amélioré
- Quand ThemerrDB ne donne rien, la progression dit pourquoi et avec quel identifiant TheMovieDB la base a été interrogée (pour repérer une mauvaise correspondance de titre)

## [0.16.0] - 2026-10-05

### Amélioré
- La recherche du thème validé par la communauté (ThemerrDB) se fait maintenant d'abord avec le **titre original** : l'identifiant TheMovieDB est pris chez Emby quand il le connaît (correspondance exacte, rien à deviner), sinon retrouvé d'après le titre original (la plupart des films sont américains et la base les connaît sous ce nom), et en dernier recours d'après le titre du dossier. Valable pour la recherche à la main comme pour le téléchargement de tous les thèmes manquants (qui ne prend toujours que les thèmes validés, sans aucun choix sur YouTube)
- Les étapes de cette recherche s'affichent en direct dans la progression

## [0.15.1] - 2026-10-05

### Amélioré
- Le détail du traitement en lot (téléchargement ou normalisation) est maintenant une petite fenêtre de 4-5 lignes, toujours visible sous la barre de progression, qui défile toute seule : la ligne en cours (⏳) est en bas, en gras, et les précédentes remontent. Plus besoin de l'ouvrir ni de défiler la page. Elle reste collée en haut de l'écran quand on descend dans la page, et un bouton « Tout voir » l'agrandit pour relire tout l'historique

## [0.15.0] - 2026-10-05

### Ajouté
- **Supprimer un thème existant**, avec double validation : le bouton « 🗑 Supprimer ce thème » (sous le lecteur du thème actuel) demande d'abord « Continuer », puis une « Dernière validation ». Le serveur refuse aussi toute suppression sans cette double validation. Le fichier n'est pas détruit : il est mis de côté dans le dossier des anciens thèmes, et Emby est prévenu

## [0.14.0] - 2026-10-05

### Corrigé
- **Films et séries : le téléchargement de tous les thèmes manquants ne prend plus que les thèmes validés par la communauté (ThemerrDB).** Avant, il choisissait tout seul la première vidéo YouTube à peu près ressemblante, et validait n'importe quoi. Maintenant, si ThemerrDB ne connaît pas le titre, on passe directement au suivant (le titre reste dans « sans thème » pour une recherche à la main). Les animes continuent d'utiliser AnimeThemes
- Pour les films et séries, le lot ne traite plus les saisons (ThemerrDB ne connaît que le film ou la série entière)

## [0.13.1] - 2026-10-05

### Amélioré
- Quand ThemerrDB propose un thème (validé par la communauté), la recherche s'arrête là : plus de recherche YouTube ni de recherche du titre original, donc le résultat arrive beaucoup plus vite. Un bouton « Chercher aussi sur YouTube » (ou le bouton « Chercher ») permet de voir d'autres propositions

## [0.13.0] - 2026-10-05

### Ajouté
- **Mis de côté** : quand une recherche ne trouve rien, le titre quitte automatiquement la liste « sans thème » (il est marqué « rien trouvé ») : plus besoin de refaire défiler toute la liste pour retrouver ceux qu'on n'a pas encore cherchés. Un nouveau filtre « Recherché sans résultat » les regroupe, et un compteur « mis de côté » apparaît en haut
- Boutons « ⏭ Mettre de côté » (à la main) et « ↩ Remettre dans la liste » sur la fiche d'un titre. Un titre mis de côté n'est plus recherché tout seul quand on le sélectionne
- Le téléchargement de tous les thèmes manquants laisse de côté les titres déjà recherchés sans résultat, et y range ceux qu'il ne trouve pas. Dès qu'un thème est enregistré, le titre sort de cette catégorie

## [0.12.2] - 2026-10-05

### Corrigé
- Sur téléphone, l'étape en cours de la recherche est maintenant placée à environ un tiers de la hauteur de l'écran (la page laisse la place nécessaire) et reste visible quand de nouvelles étapes arrivent

## [0.12.1] - 2026-10-05

### Corrigé
- Sur téléphone, la progression en direct (recherche et « Utiliser ») est maintenant ramenée automatiquement à l'écran : plus besoin de faire défiler la page vers le bas pour la voir

## [0.12.0] - 2026-10-05

### Ajouté
- **Progression en direct** pendant la recherche : la page affiche chaque étape au fur et à mesure (titre original, ThemerrDB trouvé ou non, recherche YouTube, vérification des dates, classement) avec un compteur de secondes, au lieu d'un « Recherche sur YouTube… » figé
- **Progression en direct** quand on clique sur « Utiliser » : connexion à YouTube, pourcentage de téléchargement, nouvel essai si YouTube refuse, conversion et réglage du volume, mise en place du thème, mise à jour d'Emby

## [0.11.3] - 2026-10-05

### Corrigé
- Recherche d'un film ou d'une série : l'erreur « 'Urllib3PercentREOverride' object has no attribute 'sub' » est corrigée. Elle venait d'une incompatibilité entre yt-dlp et la bibliothèque de requêtes (urllib3) : une fois yt-dlp chargé, plus aucune requête vers TheMovieDB, ThemerrDB ou Emby ne passait. La pièce abîmée est remise en état avant chaque requête

## [0.11.2] - 2026-10-05

### Amélioré
- Le journal indique maintenant ce qui se passe pour ThemerrDB et TheMovieDB (titre trouvé, identifiant, ou raison de l'échec), pour comprendre pourquoi une recherche ne donne rien
- Quand YouTube refuse un téléchargement, le profil de connexion qui a fini par marcher est mémorisé et réessayé en premier la fois suivante
- Le rapport de diagnostic indique si la clé TheMovieDB est définie (4 derniers caractères seulement)

## [0.11.1] - 2026-10-05

### Corrigé
- Le numéro de version affiché en haut de la page (« v0.11.1 (abc1234) ») correspond maintenant à celui de ce journal des modifications. Avant, la page comptait les mises à jour (« v0.2.33 ») et ne correspondait à aucun numéro annoncé

## [0.11.0] - 2026-10-05

### Ajouté
- Nouvelle source pour les films et les séries : **ThemerrDB** (https://github.com/LizardByte/ThemerrDB, licence BSD-3-Clause), une base communautaire qui associe chaque film ou série (identifiant TheMovieDB) à la bonne vidéo YouTube de son thème, validée par des humains. Le thème proposé apparaît en tête de la liste, marqué « ★ », avant les résultats de la recherche YouTube ; il est aussi essayé en premier par le téléchargement automatique
- Nécessite la clé TheMovieDB (reprise de MouFloster ou saisie avec le bouton « Clé TMDB »). Sans clé ou si la base n'a rien pour un titre, la recherche YouTube habituelle continue seule

## [0.10.0] - 2026-10-05

### Amélioré
- La date de mise en ligne compte dans la recherche YouTube : avec l'année du dossier (« Titre (2025) »), une vidéo mise en ligne plus d'un an avant la sortie du film est fortement déclassée (sans rapport possible). L'année de mise en ligne s'affiche à côté de la durée dans chaque résultat
- L'année du dossier est aussi ajoutée à deux des recherches (« <titre> 2025 theme »), et prise en compte par le téléchargement automatique

## [0.9.2] - 2026-10-05

### Corrigé
- « This video is not available » alors que la vidéo marche dans le navigateur : YouTube refuse certains téléchargements depuis un serveur. L'appli déclenche maintenant la mise à jour de yt-dlp pour ce message aussi, puis réessaie avec d'autres « profils » de lecteur YouTube (tv, safari, mobile…) avant d'abandonner
- Le message d'échec ne prétend plus que la vidéo est retirée : il dit que YouTube refuse depuis le serveur ; la version de yt-dlp est inscrite dans le Journal pour le diagnostic

## [0.9.1] - 2026-10-05

### Corrigé
- Un téléchargement raté ne fait plus perdre le thème en place : le nouveau est d'abord reçu à côté, et l'ancien n'est mis de côté qu'une fois le nouveau bien enregistré (avant, l'ancien était déjà déplacé quand le téléchargement échouait)
- Message clair quand YouTube refuse une vidéo (« cette vidéo n'est plus disponible… choisis-en une autre », connexion demandée, vidéo trop longue, refus 403) au lieu de « voir le Journal »

## [0.9.0] - 2026-10-05

### Ajouté
- Titre original retrouvé sur Internet (TheMovieDB) quand Emby ne connaît pas le titre : cas des dossiers vides créés par Radarr pour un film pas encore téléchargé. On cherche avec le titre du dossier et l'année ; le thème peut ainsi être préparé « en prévision ». Emby reste consulté en premier
- Même repli dans le téléchargement automatique : si rien n'est trouvé sous le titre du dossier, le titre original est essayé
- Bouton « 🔑 Clé TMDB » (saisie et test de la clé depuis la page). Sans clé enregistrée ici, la clé de MouFloster est reprise automatiquement (lue sur le serveur, jamais copiée ni affichée)

## [0.8.1] - 2026-10-05

### Amélioré
- Le titre original (d'après Emby) est maintenant cherché en premier
- Quand le titre original ne peut pas être utilisé, la page dit pourquoi (titre introuvable dans Emby, ou pas de titre original renseigné dans Emby) et le Journal garde le détail (« nom Emby », « titre original »)

## [0.8.0] - 2026-10-05

### Amélioré
- Recherche YouTube beaucoup plus large, comme une recherche à la main : six formulations lancées en parallèle (« <titre> theme », « main theme », « soundtrack », « OST », « bande originale »… ; pour une série : « theme song », « intro », « générique »…), résultats fusionnés sans doublon et classés, jusqu'à 10 propositions par titre (12 avec le titre original)
- Recherche plus rapide : liste légère (titre, durée, chaîne) au lieu de l'analyse complète de chaque vidéo

## [0.7.3] - 2026-10-05

### Corrigé
- Écoute : lancer un thème arrête et ferme celui qui jouait déjà (lecteur YouTube comme lecteur audio d'AnimeThemes). Un seul thème à la fois

## [0.7.2] - 2026-10-05

### Corrigé
- Téléchargement YouTube refusé (« HTTP Error 403: Forbidden ») : l'outil de téléchargement (yt-dlp) devient vite trop ancien quand YouTube change. Dans ce cas l'appli le met maintenant à jour toute seule (au plus une fois toutes les 6 h) puis réessaie

## [0.7.1] - 2026-10-05

### Corrigé
- Les listes s'adaptent à l'onglet : « Film sans thème / Tous / Avec thème » pour les films (plus de choix « saison »), « Anime sans thème » pour les animes, « Série sans thème » pour les séries ; le compteur indique « animes », « séries » ou « films »

## [0.7.0] - 2026-10-05

### Ajouté
- Recherche sous le titre original : une case « Chercher aussi sous le titre original (d'après Emby) », cochée par défaut, lance la recherche avec le titre du dossier ET le titre original connu d'Emby, et fusionne les résultats (les titres essayés sont indiqués au-dessus de la liste). Le choix de la case est mémorisé dans le navigateur

### Supprimé
- Le bouton « ⚡ Automatique » de la fiche d'un titre (contrôle manuel : on choisit soi-même avec « Utiliser »). Le lot automatique de tout un onglet reste disponible

## [0.6.4] - 2026-10-05

### Corrigé
- Écoute YouTube : le lecteur intégré affichait « Erreur 153 » car l'appli n'envoyait aucune information de provenance à YouTube. Le lecteur est de nouveau autorisé à démarrer (la provenance n'est envoyée que par une connexion HTTPS)

## [0.6.3] - 2026-10-05

### Corrigé
- Barre de progression : les films n'apparaissent plus comme « série » (libellé « film » pour l'onglet Films, et plus de saisons cherchées pour un film)
- Recherche automatique de tout un onglet : le type de l'onglet (anime, série, film) n'était plus transmis, donc YouTube était utilisé même pour les animes. Chaque onglet utilise de nouveau sa bonne source (AnimeThemes pour les animes)

## [0.6.2] - 2026-10-05

### Amélioré
- Normalisation : l'avancement est enregistré au fil de l'eau (toutes les 20 thèmes). Si l'appli redémarre en plein traitement (mise à jour automatique), la relance ne refait pas ce qui était déjà fait
- Les thèmes déjà au bon niveau sont aussi mémorisés ; les restes de copie interrompue (`*.partiel`) sont nettoyés

## [0.6.1] - 2026-10-05

### Corrigé
- La normalisation s'arrêtait sur le NAS (« Operation not permitted » : dates des fichiers non modifiables). Les copies et déplacements passent maintenant par un mode tolérant (copie à côté puis renommage), et un fichier en erreur n'arrête plus tout le lot

## [0.6.0] - 2026-10-05

### Modifié
- **Trois onglets seulement : Animes, Séries, Films.** Les dossiers du même type sont regroupés (Films HD + Films 4K dans l'onglet Films, avec le dossier d'origine affiché sur chaque ligne). Les dossiers dont le nom n'évoque aucun de ces types sont ignorés (liste dans le Journal) ; on peut les ajouter à la main dans `config.json` (`library.categories`, avec `kind` et `path` ou `paths`)
- **Les anciens thèmes sont mis de côté dans `/mnt/mouflosyno/MouFlopening/Anciens thèmes`** (réglable : `themes.backup_dir`), plus dans `data/`. Les sauvegardes déjà faites dans `data/themes-backup` y sont déplacées automatiquement. Si le partage est inaccessible, repli provisoire sur `data/`
- Actualisation Emby : distingue un même film présent en HD et en 4K

## [0.5.1] - 2026-10-05

### Ajouté
- Bouton **« 🔑 Clé Emby »** : on colle la clé dans la page, elle est testée auprès d'Emby puis enregistrée dans `data/secrets.env` (plus besoin de ligne de commande)

## [0.5.0] - 2026-10-05

### Ajouté
- **Onglets par médiathèque** (Anime, Séries, Films…) : chaque sous-dossier de `/mnt/mouflosyno/Emby-Media` devient un onglet, le type est deviné d'après le nom (Manga/Anime → anime, Films → films, le reste → séries). Réglable dans `config.json` (`library.auto_parent`, `library.categories` avec `name`, `path`, `kind`)
- **Source YouTube** (yt-dlp) pour les séries et les films : résultats classés, écoute dans la page, téléchargement de l'audio converti en MP3 normalisé à 89 dB. AnimeThemes reste la source des animes
- **Films** : un dossier par film, un `theme.mp3` dedans ; actualisation Emby ciblée du film
- Le lot automatique et les compteurs s'appliquent à l'onglet affiché ; l'onglet choisi est mémorisé

## [0.4.0] - 2026-10-05

### Ajouté
- Bouton **« Normaliser les thèmes existants à 89 dB »** : traite les thèmes MP3 déjà présents, sans rien refaire si déjà à 89 dB (registre `data/normalized.json`), sauvegarde de l'original dans `data/themes-backup`
- Reconnaissance de `theme.mp3/.flac/.wav/.ogg/.m4a…` et du sous-dossier `theme-music/` (comme Emby) ; l'ancien thème est sauvegardé avant tout remplacement
- Interface mobile adaptée (plus de débordement horizontal) ; liste et candidats se replient quand on choisit une série (▾ changer)
- Dossier **Specials / S0** géré comme une saison (un thème pour le dossier). Emby ne gère pas de thème par fichier : pour un thème par film, mettre chaque film dans son propre dossier

## [0.3.0] - 2026-10-05

### Ajouté
- **Normalisation à 89 dB** de chaque thème (référence ReplayGain, celle de MP3Gain), mesurée puis appliquée précisément pendant la conversion, avec un limiteur à -1 dBFS contre la saturation. Réglable : `audio.target_db` dans `config.json`
- **Thèmes de saison** : `theme.mp3` dans chaque dossier de saison (Season 1, Saison 02, S03, Specials), choix manuel par saison (onglets Série / Saison 1 / Saison 2…), actualisation Emby de la saison concernée
- Lot automatique : case « avec les saisons » (saison N cherchée sous « Titre Season N »)
- Filtre « Saison sans thème » et compteur de saisons dans la liste

## [0.2.0] - 2026-10-05

### Ajouté
- **Interface web** (port 8001) : connexion par formulaire, thème sombre Emby, choix manuel avec écoute, mode automatique, lot avec barre de progression, fenêtre Journal copiable, numéro de version affiché
- Identifiant et clé Emby repris automatiquement de MouFloster au déploiement
- Source AnimeThemes fonctionnelle : recherche (titres alternatifs inclus), choix du générique (OP1 puis ED1), téléchargement et conversion en MP3 via ffmpeg
- Analyse de la médiathèque (`--scan-missing`, avec `--dry-run` et `--limit`) : enregistre `theme.mp3` dans le dossier de chaque série qui n'en a pas
- Actualisation ciblée d'Emby (uniquement la série modifiée) après chaque téléchargement
- Clé API Emby stockée localement via `set-secret.sh` (jamais sur GitHub)
- Déploiement automatique par cronjob (`deploy.sh`, `setup-cronjob.sh`, `install.sh`, `INSTALL.md`)
- Tests unitaires (`python3 -m unittest discover -s tests`)

### Modifié
- Spotify abandonné (compte requis, extraits de 30 secondes seulement)
- Comparaison de titres via `difflib` (plus de dépendance `fuzzywuzzy`)

### Corrigé
- Premier déploiement du service web : relancé par un nouveau commit (l'ancien `deploy.sh` s'était remplacé en cours d'exécution et avait sauté l'installation du service)
- Les messages de log n'apparaissaient pas à l'écran
- Version `ffmpeg-python` inexistante dans `requirements.txt`

## [0.1.0] - 2024-10-05

### Added
- Initial project structure and setup
- Main application entry point with CLI interface
- Configuration system (JSON-based)
- Base source abstraction for theme providers
- AnimeThemes source skeleton
- MIT License
