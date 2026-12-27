# Korotech — production automatique

Dépôt des médias publiés sur Instagram @korotech_fr. Tout ce qui est ici est public (GitHub Pages) : uniquement des visuels de posts, jamais de secrets.

URL publique d'un fichier : `https://izac07.github.io/korotech-media/<chemin>`

## Ligne éditoriale
- Compte : « L'IA, ton meilleur prof » — mais pas un compte scolaire. On mixe les études avec la vie étudiante et l'IA au quotidien.
- Cibles : surtout les 15-25 ans (tutoiement) ; environ 1 post sur 5 pour les parents (vouvoiement).
- **Les 5 piliers (répartition sur 10 posts/jour)** :
  1. **Études malin** (≈ 4/10) : réviser, s'organiser, langues, examens — toujours avec un angle émotion (stress, retard, flemme, contrôle demain).
  2. **Vie étudiante** (≈ 2/10) : job étudiant, entretien, CV, alternance, budget, logement, orientation, premier appart.
  3. **L'IA au quotidien / curiosité** (≈ 2/10) : ce que l'IA sait faire et que personne ne montre, astuces fun ou surprenantes (photo du frigo → recette, préparer un voyage, écrire un message délicat…).
  4. **Humour / POV relatable** (≈ 1/10, au moins 1 par jour) : situations vécues par les élèves/étudiants, qui débouchent sur une astuce.
  5. **Parents** (≈ 1/10).
- **Accroches** : jamais « voici une méthode ». Priorité à l'émotion, la situation vécue, la curiosité ou le défi : « POV : … », « Personne ne t'a dit que… », « Arrête de… », « Le truc que je fais quand… ». Hook ≤ 3 lignes courtes.
- **Varier la structure** : pas toujours « colle ce prompt ». Alterner : mini-histoire (problème → astuce → résultat), liste de 3, avant/après, mythe vs réalité, démonstration. Le prompt peut apparaître, mais ce n'est pas obligatoire.
- **Reels = format motion « cheatsheet » validé par Goat le 16/10/2026** : 25-30 s (revu le 25/10/2026), 4-5 scènes, 70-90 mots de voix off, une seule idée par reel. Spec et rendu : voir `tools/MOTION.md` (remplace l'ancien format `korotech.py reel`).
- Chaque post finit par le **mot-clé à commenter** du compte (décision du 23/10/2026, voir `ressources/mots-cles.json`) : « 💬 Commente PROMPTS et je t'envoie les 10 prompts pour réviser en DM ». Goat répond en DM avec le lien (`ressources/messages-dm.md`). Jamais le lien dans la légende.
- Reels : texte animé + **voix off ElevenLabs « Brian » (modèle Eleven v4)** sur TOUS les reels + musique lo-fi originale en fond (baissée automatiquement sous la voix).
- Carrousels : sans musique (l'API Instagram ne le permet pas). Le contenu complet (prompt, liste) est DANS le carrousel.
- Rester exact : pas de chiffres, résultats de « tests » ou anecdotes personnelles inventés. Ne jamais présenter un test comme réalisé s'il ne l'a pas été. Ajouter « l'IA peut se tromper » quand c'est pertinent.

## Rythme (heure de Paris) — 2 posts par jour (décision de Goat du 16/10/2026)

| Créneau | Format | Pilier |
|---|---|---|
| 12:15 | Reel | Études malin le plus souvent |
| 19:15 | Reel | Vie étudiante, IA au quotidien, Humour/POV ou Parents (tourner) |

Sur une semaine (14 posts) : 14 REELS, plus aucun carrousel (décision de Goat du 18/10/2026).

**À PARTIR DE LA PRODUCTION DU 31/10/2026 (décision de Goat du 24/10/2026) : 100 % POV.** Les 14 reels de la semaine sont des POV « galère d'étudiant » (règles ci-dessous), en ALTERNANT les layouts `cheatsheet` et `interface` (un sur deux, voir `tools/MOTION.md` ; exemple interface : `posts/x06-pov-partiel-demain/motion.json`), pour comparer les deux au bilan. Pourquoi : sur les 8 derniers reels, les 3 meilleurs (partages, enregistrements, likes) sont tous des POV étudiants ; les reels « astuce » classiques font 0 partage et 0 enregistrement. Varier les situations (jamais deux fois la même galère dans la semaine) et les piliers derrière le POV (Études malin surtout, aussi Vie étudiante et IA au quotidien).

**TEST POV de la semaine du 24/10/2026 (décision de Goat du 23/10/2026)** : **7 reels sur 14 (un par jour)** ont une accroche « POV : [galère d'étudiant que tout le monde a vécue] », du type qu'on envoie à un pote. Pourquoi : le reel viral du compte (1 M vues) était un POV étudiant (« POV : moi après avoir oublié tout ce que j'ai appris pendant l'exam 😂 »), et « POV : exposé de groupe, et personne ne bosse à part toi 😤 » a fait 3 partages pour 89 vues, contre 0 partage pour le reel CV (112 vues). Règles du POV : la situation est dans le texte affiché dès la 1re image ET dans la 1re phrase de la voix ; elle vise une émotion partagée (flemme, panique la veille, prof, groupe, partiels, oubli) ; puis l'astuce IA qui règle la galère ; puis le mot-clé. Exemples de situations : la veille du partiel à 23 h, le prof qui rend les copies, le groupe WhatsApp de l'exposé, le réveil après 3 alarmes, la fiche de révision jamais finie. Les 7 autres : Études malin et IA au quotidien (moins de Vie étudiante / Parents cette semaine). Dans `journal.py ajouter`, mettre `--formule pov` pour les reels POV, afin que le bilan compare les partages POV vs non-POV.
Le stock R11-R16 / C09-C12 couvre du 17 au 21/10/2026.

Production À LA SEMAINE : la tâche « Korotech - production de la semaine » tourne le samedi vers 01:00 et remplit les créneaux encore vides des 7 jours suivants (du dimanche au samedi suivant) — voir « Lire / corriger la file ».

### Ancienne grille à 10 posts (plus utilisée, gardée pour référence)
| Heure | Format | Pilier |
|---|---|---|
| 07:15 | Reel | Humour / POV |
| 08:30 | Carrousel | Études malin |
| 10:30 | Reel | IA au quotidien |
| 12:15 | Reel | Études malin |
| 13:30 | Carrousel | Vie étudiante |
| 16:45 | Reel | Études malin |
| 18:00 | Carrousel | IA au quotidien |
| 19:15 | Reel | Vie étudiante |
| 20:30 | Carrousel | Parents |
| 21:45 | Reel | Études malin |

## Outils
`python3 tools/korotech.py carrousel posts/<dossier>/spec.json posts/<dossier>` → `slide_XX.jpg` (1080×1350, JPEG obligatoire pour Instagram)
REELS : `python3 tools/motion.py posts/<dossier>/motion.json posts/<dossier>/reel.mp4` (layout `cheatsheet`, voir `tools/MOTION.md`). L'ancien `korotech.py reel` n'est plus utilisé.

Dépendances : `pip install --break-system-packages playwright scipy numpy pillow && python3 -m playwright install chromium`, plus ffmpeg et les polices Poppins/Inter.

### Spec carrousel
```json
{"id":"C05","slides":[
 {"type":"cover","title":"**Mot en dégradé**<br>suite du titre","size":100,"sub":"Sous-titre"},
 {"type":"item","num":1,"when":"Étape 1","title":"Titre","card":"Prompt avec [placeholder]","card_label":"LE PROMPT"},
 {"type":"item","num":2,"when":"Étape 2","title":"Titre","body":"Texte avec **mots en dégradé**"},
 {"type":"cta","title":"Titre<br>**fin en dégradé**","size":96,"ctas":[["🔖","Enregistre ce post"],["💬","Commente **MOT**"]],"note":"Petite note"}]}
```
5 à 8 slides. `**...**` = dégradé, `[...]` = rose (placeholder), `<br>` = retour à la ligne.

### Ancienne spec reel (NE PLUS UTILISER — voir tools/MOTION.md)
```json
{"id":"R05","music_seed":12,"scenes":[
 {"type":"hook","lines":["Ligne 1","Ligne 2","**Ligne en dégradé**"]},
 {"type":"chat","label":"Le prompt","title":"Colle ce prompt","text":"Texte tapé en direct avec [placeholder]"},
 {"type":"list","label":"Pourquoi","title":"Titre","items":["Point **1**","Point 2","Point 3"]},
 {"type":"result","label":"Résultat","title":"Titre de la fiche","sections":[{"t":"Section","tx":"Texte"}]},
 {"type":"text","label":"Astuce","title":"Une phrase **forte**"},
 {"type":"cta","title":"Tu veux<br>**le prompt ?**","ctas":[["💬","Commente **MOT**"],["🔖","Enregistre"]]}]}
```
Chaque scène accepte `"dur"` (secondes). Hook : 3 lignes courtes max, ≤ 14 caractères par ligne.

### Voix off (tous les reels)
Chaque scène porte un champ `"vo"` : la phrase dite par Brian pendant cette scène (français oral, naturel, tutoiement pour les élèves / vouvoiement pour les parents ; écrire les nombres en lettres ; total 70-90 mots par reel motion).
Avant de générer la vidéo, pour chaque scène k qui a un `vo`, lancer le scénario Make **9977445** (« Korotech - Voix off ElevenLabs ») avec :
`texte` = la phrase, `chemin` = `posts/<dossier>/vo_<k>.mp3` (k = index de la scène, à partir de 0), `voix` = `nPczCjzI2devNBz1zQrb` (Brian), `modele` = `eleven_v4` (ce sont aussi les valeurs par défaut du scénario). Make ne peut PAS écraser un fichier existant dans GitHub : toujours écrire vers un chemin nouveau (pour refaire une voix, supprimer d'abord l'ancien fichier du dépôt et pousser).
Puis `git pull` : les `vo_<k>.mp3` arrivent dans le dossier du post. `tools/motion.py` les détecte, allonge chaque scène pour caler la voix, et mixe la musique en dessous. S'il manque un fichier, le script s'arrête avec une erreur : relancer la génération de cette scène.
Si ElevenLabs refuse (quota épuisé), produire le reel SANS `vo` (musique seule) et le signaler à Goat.

## File d'attente
Google Sheet « Korotech - File d'attente Instagram ». On y ajoute une ligne via le scénario Make **9971858** (« Korotech - Ajouter à la file ») avec les entrées :
`id, date ("AAAA-MM-JJ HH:mm", heure de Paris), heure, format ("Reel" ou "Carrousel"), titre, legende, medias, statut ("À valider"), note`.
- Reel : `medias` = URL publique du MP4.
- Carrousel : `medias` = `{"files":[{"media_type":"IMAGE","image_url":"<url slide 1>"}, ...]}`.

### Lire / corriger la file
Scénario Make **9989122** (« Korotech - Admin file »), à lancer avec `scenarios_run` (responsive true), un appel à la fois :
- `exporter` = `oui` → dépose `admin/file-AAAA-MM-JJ-HHmmss.csv` dans ce dépôt (faire `git pull`). Colonnes sans en-tête : `ligne;id;date;heure;format;titre;statut;id_instagram`.
- `ligne`, `date`, `heure`, `statut` → replanifie une ligne (colonnes B, C, H).
- `cellule`, `valeur` → modifie une cellule précise (ex. `H12` = `Refusé`).

Validation par défaut avec droit de veto : le scénario 9972048 publie toutes les 15 min (7h-22h30) les lignes « À valider » ou « Validé » dont l'heure est passée. Goat passe en « Refusé » ce qu'il ne veut pas publier. Statuts posés par le scénario : « En cours », « Publié », « Erreur ».

## Journal
`journal.md` liste chaque post produit (date, id, sujet). Le lire avant de choisir de nouveaux sujets pour ne pas se répéter.

## Statistiques et bilan hebdomadaire
Le scénario Make **9975091** (« Korotech - Stats ») récupère le nombre d'abonnés et, pour chaque post visible, les métriques views, reach, saved, shares, likes, comments. Il dépose un fichier `stats/AAAA-MM-JJ-HHmm.csv` dans ce dépôt (ligne 1 : abonnés, nombre de posts, date ; puis une ligne par post et par métrique). Les anciens posts du stylo (2024-2025) restent dans le fichier : ne comparer que les posts de la nouvelle ligne (à partir du 14/10/2026).

Chaque dimanche soir, la tâche « Korotech - bilan hebdo » lance ce scénario, compare avec le fichier de la semaine précédente, écrit `stats/bilan-AAAA-MM-JJ.md` et met à jour la section ci-dessous.

## Leçons des bilans (à appliquer par la tâche du soir)
- 2026-10-18 : un seul reel dépasse 3x la médiane (53 vues) : « Ta série préférée peut devenir ton cours d'espagnol », 166 vues (3.1x). Échantillon de 1 reel sur 14 : on ne généralise pas, on l'analyse. À analyser avec le skill analyse-reel : https://www.instagram.com/reel/Dem05SuCdG6/
- 2026-10-18 : l'écart est large (17 à 166 vues) mais les reels « méthode/outil IA » R04 (18) et R10 (17) sont à 0.3x. Aucun lien causal démontrable avec si peu de reels : tester avant de conclure.
- 2026-10-18 : 12 reels sur 14 affichent « ? / ? » et 2 « non relié au journal » : aucun bilan par pilier ou formule de hook n'est possible. Relier les reels à journal-reels.csv avant le prochain bilan. Abonnés : 148 (+0), vues des reels de plus de 3 jours inchangées (+0).
- 2026-10-26 : @mentaldacier2030 a deux reels publiés le 25/10 au-dessus de 3x la médiane (128 vues) : « Ce que tu fais à 22 h décide de ta journée de… » 1326 vues (10.4x, 17 enregistrements) et « Abonne toi ! #discipline… » 512 vues (4.0x). Les deux sont « non relié au journal » et ont moins de 3 jours : chiffres encore mouvants, et 2 reels ne suffisent pas pour conclure sur un thème ou un hook. À analyser avec le skill analyse-reel : https://www.instagram.com/reel/De6EcF4KPcn/ ; à analyser avec le skill analyse-reel : https://www.instagram.com/reel/De6YSOGx6aJ/
- 2026-10-26 : @revenus_malins a une médiane de 6 vues seulement : ses « x médiane » sont gonflés (RM-R15 « Fixer ses premiers prix » 115 vues = 19.2x ; RM-R10 « Livret A ou LEP » 30 vues = 5.0x). Le « chiffre 9.8x » par hook repose sur 2 reels (115 et 2 vues) : échantillon trop petit, ne pas en faire une règle. À analyser avec le skill analyse-reel : https://www.instagram.com/reel/De33kc4DKs-/ ; à analyser avec le skill analyse-reel : https://www.instagram.com/reel/DewJRjNCeBG/
- 2026-10-26 : @korotech_fr (seul compte couvert par le scénario Stats avant ce bilan) n'a aucun reel à 3x ; le meilleur est à 2.6x (172 vues, « Ta série préférée… ») et 6 reels sont à 0.4x ou moins (15 à 27 vues, dont R04, R06, R10, R16, R21). Abonnés : 150 (+1 depuis 149 le 23/10). Beaucoup de reels restent « ? / ? » ou « non relié au journal » : aucun bilan par pilier ou hook fiable (1 seul reel relié). Relier les reels à journal-reels.csv.
- 2026-11-02 : @mentaldacier2030 (médiane 195.5 vues, 88 reels) a 46 reels ≥ 3x la médiane ; les deux plus forts sont publiés le 31/10 : « Commente PLAN 👇 #mentaldacier… » 9992 vues (51.1x, 46 enreg., 170 partages) et « MDA-X55 Arrêter d'un coup ne marche jamais » 7616 vues (39.0x, 32 enreg., 148 partages). Ces chiffres montent encore (+3180 et +1581 depuis le dernier fichier, reels de moins de 3 jours). Par formule de hook (reels reliés au journal) : histoire 5.7x (4), erreur 4.6x (4), question 4.0x (2) contre liste 0.6x (3) et défi 0.6x (4) ; par pilier : « Jour 1 sans… / défis en N jours » 7.9x (3 reels). Échantillons de 2 à 4 reels par catégorie : tendance à tester, pas une règle. À analyser avec le skill analyse-reel : https://www.instagram.com/reel/DfLC8_usrjd/ ; à analyser avec le skill analyse-reel : https://www.instagram.com/reel/DfKgl7qprvc/ ; à analyser avec le skill analyse-reel : https://www.instagram.com/reel/DfFoRZESoRK/ (30.7x)
- 2026-11-02 : @korotech_fr (médiane 87 vues, 39 reels) n'a aucun reel à 3x ; le meilleur est à 2.0x (172 vues, « Ta série préférée… », inchangé depuis le 17/10) et 9 reels sont à 0.3x ou moins ou proches (9 à 30 vues, dont les récents « POV : choisir ta formation… » 9 vues, « POV : 2 h du mat… » 16 vues, « Page blanche… » 16 vues, « Tu relis dix fois… » 30 vues). Abonnés : 149 (-1 depuis 150 le 25/10). Sur les 39 reels, un seul est relié au journal avec un pilier et un hook (« X05 », Études malin / liste, 1.3x) : bilan par pilier/hook impossible, relier les reels à journal-reels.csv reste prioritaire.
- 2026-11-02 : @revenus_malins (médiane 5 vues) : le « chiffre 11.7x » par hook repose sur 2 reels (RM-R15 23.0x et RM-R10 6.0x) et la médiane est trop basse pour être fiable ; ne rien en tirer. @coeurlucide__ (médiane 115, 1 abonné), @lia.entrepreneur et @zerosallefit : derniers fichiers du 25 et du 28/10, donc non rafraîchis cette semaine (seul korotech_fr est couvert par le scénario Stats, mentaldacier2030 est mis à jour par ailleurs).
- 2026-11-02 : à analyser avec le skill analyse-reel (≥ 3x, @revenus_malins) : https://www.instagram.com/reel/De33kc4DKs-/ (23.0x) ; https://www.instagram.com/reel/DewJRjNCeBG/ (6.0x)
- 2026-11-09 : le scénario Stats a échoué deux fois (« Bad Gateway »), ce bilan repose donc sur les derniers CSV présents (korotech_fr : 2026-11-01 23:52, 149 abonnés, -1 depuis le 2026-10-25). Seul korotech_fr est couvert par le scénario Stats ; les autres comptes datent d'anciens relevés. Aucun reel de korotech_fr n'atteint 3x la médiane (88 vues) ; le meilleur est à 2.0x (172 vues, « Ta série préférée… »).
- 2026-11-09 : @korotech_fr, 8 reels publiés du 27 au 31/10 sur 11 récents sont sous 1.0x ; les plus bas sont à 0.1x–0.3x (9 à 30 vues), mais ils ont moins de 3 jours à la date du relevé pour certains, donc à revérifier avec un relevé frais. La plupart des reels restent « ? / ? » ou « non relié au journal » : seul 1 reel est relié (Études malin / liste, 1.3x) et un seul reel ne permet aucune conclusion par pilier ou hook. Relier les reels à journal-reels.csv avant le prochain bilan.
- 2026-11-09 : @mentaldacier2030 a deux reels « Commente PLAN 👇 » à 3.0x la médiane (1366 et 1346 vues, publiés le 31/10) ; par pilier, « Phrases fortes / vérités qui piquent » est à 4.3x (7 reels) contre 0.5x pour « POV du soir / habitudes cachées » (7 reels) : écart net mais sur un seul compte et un mois, à tester avant d'en faire une règle. À analyser avec le skill analyse-reel : https://www.instagram.com/reel/DfKkCBlPp6a/ ; à analyser avec le skill analyse-reel : https://www.instagram.com/reel/DfKS3VlATRe/
- 2026-11-16 : le scénario Stats a renvoyé « Bad Gateway » au lancement ; le relevé korotech_fr du 2026-11-15 23:47 était pourtant présent après git pull et sert de base (seul korotech_fr est couvert par le scénario Stats ; les autres comptes datent d'anciens relevés). @korotech_fr : 148 abonnés (+0 depuis le 08/11), médiane 95 vues (47 reels), aucun reel à 3x ; le meilleur est à 1.8x (172 vues, « Ta série préférée… »). Les vues ne bougent presque plus (+0 sur la plupart), donc les reels de la semaine du 27/10 au 02/11 sont figés : 9 à 31 vues pour « POV : choisir ta formation… », « POV : 2 h du mat… », « Page blanche… », « Tu relis dix fois… ».
- 2026-11-16 : @korotech_fr, parmi les reels POV du 25/10 au 02/11 (1.0x ou plus : « fiche de révision trop longue » 1.5x, « prof rend les copies » 1.5x, « interro surprise » 1.3x, « raté un cours » 1.3x) comme sous 1.0x (« 200 messages non lus » 0.7x, « oral d'anglais dans dix minutes » 0.6x, « 2 h du mat » 0.2x, « choisir ta formation » 0.1x), les résultats vont de 0.1x à 1.5x : le format POV seul ne garantit rien, et le bilan par pilier/hook reste impossible (1 seul reel relié au journal, Études malin / liste 1.2x) : échantillon trop petit pour conclure. Relier les reels à journal-reels.csv.
- 2026-11-16 : @mentaldacier2030 (relevé du 12/11, médiane 1254.5 vues, 120 reels) : trois reels dépassent 3x, dont deux sur le thème de l'envie qui monte (« L'envie de te masturber monte ? 4 étapes… » 7623 vues, 6.1x, 34 enregistrements, 139 partages ; « L'envie monte, là, maintenant ? Fais ça dans… » 6274 vues, 5.0x) et un « Commente NNN » (4228 vues, 3.4x, 108 partages). Trois reels ne permettent pas de généraliser, mais les deux premiers ont les plus hauts comptes d'enregistrements et partages de cette liste.
- 2026-11-16 : à analyser avec le skill analyse-reel (≥ 3x, @mentaldacier2030) : https://www.instagram.com/reel/DffibXaqs-K/ (6.1x) ; https://www.instagram.com/reel/DfdBJPOBou7/ (5.0x) ; https://www.instagram.com/reel/DfjiTYgKF4f/ (3.4x).
- 2026-11-16 : à analyser avec le skill analyse-reel (≥ 3x, @revenus_malins, médiane 5.5 vues donc ratios gonflés) : https://www.instagram.com/reel/De33kc4DKs-/ (21.8x) ; https://www.instagram.com/reel/DfNYR75iFUi/ (10.4x) ; https://www.instagram.com/reel/DewJRjNCeBG/ (5.5x). (@zerosallefit, relevé du 02/11, 623 vues = 4.9x : https://www.instagram.com/reel/DfJhGRJjGVg/.)
- 2026-11-22 : le scénario Stats n'a pas pu tourner (« Scenario cannot be run because its organization or team is paused. Resolve the exceeded operations or data transfer limit » : quota d'opérations Make dépassé). Bilan fondé sur les derniers CSV : @korotech_fr relevé du 2026-11-15 (inchangé, 148 abonnés, +0, médiane 95 vues sur 47 reels, aucun reel ≥ 3x, meilleur 1.8x). Il faut lever la limite Make avant de tirer une tendance de la semaine. Seul korotech_fr est couvert par le scénario Stats.
- 2026-11-22 : @mentaldacier2030 (relevé du 2026-11-17, 585 abonnés, +3 depuis le 16/11, médiane 1215.5 vues sur 120 reels) a trois reels ≥ 3x : 6.5x, 5.4x (alertes > 5x : proposer une suite/déclinaison) et 3.6x. Trois reels ne permettent pas de généraliser : les analyser avant de conclure.
- 2026-11-22 : @revenus_malins (médiane 5.5 vues) : 5 reels ≥ 3x dont 21.8x et 10.4x, mais le « chiffre 11.1x » par hook repose sur 2 reels et la médiane est trop basse : échantillon trop petit, rien à en tirer. Relevés de @coeurlucide__, @lia.entrepreneur, @revenus_malins et @zerosallefit datés du 2026-11-02 (non rafraîchis).
- 2026-11-22 : à analyser avec le skill analyse-reel (≥ 3x, @mentaldacier2030) : https://www.instagram.com/reel/DffibXaqs-K/ (6.5x) ; https://www.instagram.com/reel/DfdBJPOBou7/ (5.4x) ; https://www.instagram.com/reel/DfjiTYgKF4f/ (3.6x)
- 2026-11-22 : à analyser avec le skill analyse-reel (≥ 3x, @revenus_malins, ratios gonflés par la médiane de 5.5) : https://www.instagram.com/reel/De33kc4DKs-/ (21.8x) ; https://www.instagram.com/reel/DfNYR75iFUi/ (10.4x) ; https://www.instagram.com/reel/DewJRjNCeBG/ (5.5x) ; https://www.instagram.com/reel/De97mUfifd1/ (4.4x) ; https://www.instagram.com/reel/DfMkykuiFhu/ (4.0x)
- 2026-11-22 : à analyser avec le skill analyse-reel (≥ 3x, @zerosallefit) : https://www.instagram.com/reel/DfJhGRJjGVg/ (4.9x, relevé du 02/11)
- 2026-11-29 : le scénario Stats n'a pas pu tourner (« Scenario cannot be run because its organization or team is paused. Resolve the exceeded operations or data transfer limit » : quota Make toujours dépassé, 2e semaine de suite). Bilan fondé sur les CSV existants, donc identique à celui du 22/11 : @korotech_fr relevé du 2026-11-15, 148 abonnés (+0), médiane 95 vues (47 reels), aucun reel ≥ 3x (meilleur 1.8x). Aucune tendance de la semaine ne peut être tirée sans relevé frais ; lever la limite Make d'abord. Seul korotech_fr est couvert par le scénario Stats.
- 2026-11-29 : @korotech_fr, par pilier et hook, seul 1 reel est relié au journal (Études malin / liste, 1.2x) : échantillon trop petit, aucune leçon par pilier ou formule. Le blocage reste de relier les reels à journal-reels.csv (les reels récents sont « ? / ? » ou « non relié au journal »).
- 2026-11-29 : @mentaldacier2030 (relevé du 2026-11-17, médiane 1215.5) : les 3 reels ≥ 3x (6.5x, 5.4x, 3.6x) ont 32 à 139 partages ou enregistrements élevés (34, 32 et 6 enregistrements ; 139, 63 et 108 partages), et aucun n'est relié au journal. Trois reels sur un compte ne permettent pas de généraliser ; analyser avant de conclure.
- 2026-11-29 : à analyser avec le skill analyse-reel (≥ 3x, @mentaldacier2030) : https://www.instagram.com/reel/DffibXaqs-K/ (6.5x, alerte > 5x) ; https://www.instagram.com/reel/DfdBJPOBou7/ (5.4x, alerte > 5x) ; https://www.instagram.com/reel/DfjiTYgKF4f/ (3.6x)
- 2026-11-29 : à analyser avec le skill analyse-reel (≥ 3x, @revenus_malins, médiane 5.5 vues donc ratios gonflés) : https://www.instagram.com/reel/De33kc4DKs-/ (21.8x) ; https://www.instagram.com/reel/DfNYR75iFUi/ (10.4x) ; https://www.instagram.com/reel/DewJRjNCeBG/ (5.5x) ; https://www.instagram.com/reel/De97mUfifd1/ (4.4x) ; https://www.instagram.com/reel/DfMkykuiFhu/ (4.0x)
- 2026-11-29 : à analyser avec le skill analyse-reel (≥ 3x, @zerosallefit, relevé du 02/11) : https://www.instagram.com/reel/DfJhGRJjGVg/ (4.9x)
- 2026-12-07 : le scénario Stats a renvoyé « Bad Gateway » au lancement mais l'exécution a bien abouti côté Make (SUCCESS, 92 opérations) : relevé korotech_fr du 2026-12-06 23:48 présent. Quota Make de nouveau OK. Seul korotech_fr est couvert par le scénario Stats ; les autres comptes datent d'anciens relevés (coeurlucide__, lia.entrepreneur, revenus_malins, zerosallefit : 02/11 ; mentaldacier2030 : 17/11).
- 2026-12-07 : @korotech_fr : 148 abonnés (+0 depuis le 15/11), médiane 95 vues (47 reels), aucun reel ≥ 3x ; le meilleur reste à 1.8x (172 vues, « Ta série préférée… »). Le dernier reel date du 02/11 et les vues n'ont presque pas bougé (+0 sauf +1 sur un reel) : sans nouvelle publication, aucune tendance de la semaine ne peut être tirée. 9 reels sur 47 sont à 0.3x ou moins (9 à 31 vues).
- 2026-12-07 : par pilier et hook, un seul reel de korotech_fr est relié au journal (Études malin / liste, 1.2x) : échantillon de 1, aucune leçon par pilier ou formule. Le blocage reste de relier les reels à journal-reels.csv.
- 2026-12-07 : à analyser avec le skill analyse-reel (≥ 3x, @zerosallefit, relevé du 02/11) : https://www.instagram.com/reel/DfJhGRJjGVg/ (4.9x). Les reels ≥ 3x de @mentaldacier2030 et @revenus_malins sont inchangés depuis le 22/11 (voir lignes précédentes).
- 2026-12-14 : le scénario Stats a renvoyé « Bad Gateway » au lancement mais l'exécution a abouti côté Make (SUCCESS, 92 opérations) : relevé korotech_fr du 2026-12-13 23:47 présent. Seul korotech_fr est couvert par le scénario Stats ; les autres comptes datent d'anciens relevés (coeurlucide__, lia.entrepreneur, revenus_malins, zerosallefit : 02/11 ; mentaldacier2030 : 17/11).
- 2026-12-14 : @korotech_fr : 148 abonnés (+0 depuis le 06/12), médiane 95 vues (47 reels), aucun reel ≥ 3x ; le meilleur reste à 1.8x (172 vues, « Ta série préférée… »). Les vues n'ont pas bougé d'une semaine à l'autre (+0 sur tous les reels listés) : aucune tendance de la semaine, aucune nouvelle publication à évaluer.
- 2026-12-14 : par pilier et hook, un seul reel de korotech_fr est relié au journal (Études malin / liste, 1.2x) : échantillon de 1, aucune leçon par pilier ou formule ; relier les reels à journal-reels.csv reste le préalable.
- 2026-12-14 : à analyser avec le skill analyse-reel (≥ 3x, relevés non rafraîchis) : @mentaldacier2030 https://www.instagram.com/reel/DffibXaqs-K/ (6.5x) ; https://www.instagram.com/reel/DfdBJPOBou7/ (5.4x) ; https://www.instagram.com/reel/DfjiTYgKF4f/ (3.6x) · @zerosallefit https://www.instagram.com/reel/DfJhGRJjGVg/ (4.9x) · @revenus_malins (médiane 5.5, ratios gonflés) https://www.instagram.com/reel/De33kc4DKs-/ (21.8x) ; https://www.instagram.com/reel/DfNYR75iFUi/ (10.4x) ; https://www.instagram.com/reel/DewJRjNCeBG/ (5.5x) ; https://www.instagram.com/reel/De97mUfifd1/ (4.4x) ; https://www.instagram.com/reel/DfMkykuiFhu/ (4.0x)
- 2026-12-21 : Stats relancé (succès), relevé korotech_fr du 2026-12-20 23:48 : 148 abonnés (+0 depuis le 13/12), médiane 95 vues (47 reels). Seul korotech_fr est couvert par le scénario Stats ; les autres comptes datent d'anciens relevés. Aucun reel ≥ 3x ; meilleur 1.8x (172 vues, « Ta série préférée… »). Les vues sont identiques au relevé précédent (+0 partout) : les reels sont figés, plus de gain à attendre des anciens.
- 2026-12-21 : leçon (chiffres du bilan) : les 10 reels R01 à R10 publiés les 14-15/10 sont tous sous la médiane (18 à 78 vues, 0.2x à 0.8x). Constat sur 10 reels d'une même série, à ne pas généraliser à un type de contenu sans comparer avec les reels suivants.
- 2026-12-21 : leçon : les reels les plus vus (130 à 172 vues, 1.4x à 1.8x) mélangent des POV, des questions, des « 3 IA » et des reels à préfixe R/X (R23, X04), tous publiés du 17 au 30/10 ; des reels de mêmes formats sont aussi parmi les plus bas (9 à 31 vues, 0.1x à 0.3x). Écart très large au sein d'un même format : le format seul n'explique pas la perf, ne rien conclure avant d'avoir piliers/hooks reliés.
- 2026-12-21 : échantillon trop petit pour toute leçon par pilier ou hook : un seul reel de korotech_fr est relié à journal-reels.csv (Études malin / liste, 1.2x). Prérequis avant le prochain bilan : relier les reels au journal.
- 2026-12-21 : à analyser avec le skill analyse-reel : aucun reel ≥ 3x sur korotech_fr cette semaine ; voir les lignes du 2026-12-14 pour les ≥ 3x des autres comptes (relevés non rafraîchis).
- 2026-12-28 : Stats relancé (succès), relevé korotech_fr du 2026-12-27 23:48 : 148 abonnés (+0 depuis le 20/12), médiane 95 vues (47 reels), aucun reel ≥ 3x, meilleur 1.8x (172 vues, « Ta série préférée… »). Toutes les vues sont identiques au relevé précédent (+0 partout) : les reels sont figés. Seul korotech_fr est couvert par le scénario Stats ; les autres comptes datent d'anciens relevés (non rafraîchis).
- 2026-12-28 : leçon (chiffres du bilan) : les 5 reels les plus bas sont à 9, 16, 16, 18 et 19 vues (0.1x à 0.2x) ; quatre d'entre eux (9, 16, 16 vues + « Tu relis dix fois… » 31) datent des 27-30/10 et sont des POV ou des questions de type « page blanche / 2 h du mat / choisir ta formation ». Des POV figurent aussi parmi les meilleurs (« fiche de révision trop longue » 139 vues, 1.5x ; « exposé de groupe » 156 vues, 1.6x) : le format POV seul ne prédit rien, ne pas en faire une règle.
- 2026-12-28 : leçon : l'engagement est trop faible pour être exploité : au maximum 2 enregistrements et 3 partages par reel, la plupart à 0. Écart de vues (9 à 172) non expliqué par les enregistrements/partages ; on ne peut pas dire ce qui déclenche la diffusion avec ces chiffres.
- 2026-12-28 : échantillon trop petit pour toute leçon par pilier ou hook : un seul reel de korotech_fr est relié à journal-reels.csv (Études malin / liste, 1.2x). Prérequis inchangé : relier les reels au journal avant le prochain bilan.
- 2026-12-28 : à analyser avec le skill analyse-reel : aucun reel ≥ 3x sur korotech_fr cette semaine ; voir les lignes du 2026-12-14 pour les ≥ 3x des autres comptes (relevés non rafraîchis).
