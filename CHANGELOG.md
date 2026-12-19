# Journal des versions

## v44.12 — 19 décembre 2026

Correctifs techniques, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques (seul le numéro de cache du service worker passe de v44.11 à v44.12). Aucun changement éditorial.

### Corrigé

- **CI du 19/12/2026.** Le test de la prochaine ascension (`4,3,12`) fige la date au 18/12/2026, veille de la fermeture ski du Sancy. La logique métier de fermeture n’est pas modifiée.
- **Batterie GPS.** « Ma position » coupe `watchPosition` dès qu’on quitte la fiche ou l’onglet Itinéraire. Le mode Terrain garde son propre suivi.
- **Timeout GPS (code 3).** Un fix encore frais (moins de 2 minutes) est conservé. Passé ce délai, le comportement d’indisponibilité reste le même.
- **Fuseau solaire.** `calcSolarNOAA` et `planHoraire` utilisent le décalage `Europe/Paris` (heure d’hiver / d’été), plus le fuseau du téléphone.
- **Hors-ligne.** `offPts` prend la trace par défaut s’il n’y a pas de trace perso. Les 13 objectifs restent sous 180 tuiles. Les traces par défaut restent en lecture seule.
- **`saveSyncCfg`.** L’écriture dans `localStorage` est protégée si le quota est plein. Format et comportement nominal inchangés.
- **Service worker.** Une navigation ne met en cache qu’une réponse HTML. `sw.js` ne se met pas en cache lui-même. Préfixes de cache et `img-v1` inchangés.

## v44.11 — 13 décembre 2026

Traces et position, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques (seul le numéro de cache du service worker passe de v44.10 à v44.11). `GPX_MAX_PTS` reste 420 pour les imports.

### Ajouté

- **13 traces par défaut OpenStreetMap.** Une table statique, en lecture seule. Elle n’entre pas dans les objectifs, le gist, l’export ni la synchro. Si une trace perso existe, elle s’affiche. La retirer ramène la trace par défaut. Le GR 441 (n° 10) garde ses 739 points : il ne passe pas dans `sanGpx`.
- **Localisation, option A.** Sous la carte de l’itinéraire et dans l’onglet Trace : distance au tracé, distance restante (jusqu’au point le plus haut, puis jusqu’au parking), seuil 50 m avec la précision GPS, hystérésis de 15 m. Au-delà de 80 m de précision : « Précision insuffisante », sans alerte d’écart. Le point n’est dessiné que pour un vrai GPS de moins de 2 minutes. Refus et indisponibilité sont deux messages, avec « Réessayer ».
- **Mention ODbL.** « Trace par défaut · © les contributeurs OpenStreetMap », ou « Trace perso · fond © les contributeurs OpenStreetMap ».

## v44.10 — 12 décembre 2026

Correctifs visibles, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques (seul le numéro de cache du service worker passe de v44.9 à v44.10).

### Corrigé

- **C8, pied de fiche Infos.** La mention figée « consultés en octobre 2026 » devient la date `verifiedAt` du sommet : « vérifiées le JJ/MM/AAAA pour ce sommet ». Sans date, ou avec une date impossible : « non vérifiées », sans date inventée. Au-delà de 6 mois, la même alerte orange que l’onglet Sécurité.
- **C9, renommer une catégorie.** La feuille du bas remplace `prompt()`. Le nom est prérempli, le champ est en 16 px, Annuler et Enregistrer font au moins 48 px. Le focus entre dans le champ, Échap annule, un nom vide ou inchangé n’est pas enregistré.
- **C10, Partir de l’accueil.** Le bouton ouvre la feuille Avant (horaires, météo, sac). Le second Partir enregistre et ouvre l’onglet Sortie, sans demander la caméra. Le viseur reste le bouton « Ouvrir le viseur AR » et l’onglet AR du mode Terrain.

## v44.9 — 12 décembre 2026

Correctifs visibles, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques (seul le numéro de cache du service worker passe de v44.8 à v44.9).

### Corrigé

- **C5, luminosité.** Le bouton unique « Plein soleil » devient deux boutons côte à côte, « Soleil nuit » et « Plein soleil », avec `aria-pressed`. Le bouton choisi est en glacier sur fond sombre, en encre sur ivoire quand Plein soleil est actif. Ils restent alignés et entiers à 320 px.
- **C6, D+ sans altitude GPS.** Une trace sans altitude (GPS muet, ou GPX sans `<ele>`) n’affiche plus un D+ à 0. Le chiffre devient un tiret, la mention « Altitude GPS absente » apparaît, et le champ D+ est vide, en pleine largeur, pour une saisie à la main. Une altitude présente, y compris 0 m, garde le calcul d’avant.
- **C7, fermeture à l’accueil.** Une fermeture du jour de la prochaine sortie s’affiche sous les horaires. Non bloquante : une ligne teintée glacier. Bloquante : la même ligne en rose `#fecaca`.

## v44.8 — 7 décembre 2026

Correctifs visibles, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques (seul le numéro de cache du service worker passe de v44.6 à v44.8). `planHoraire` n’est pas modifié.

### Corrigé

- **C1, Soleil du mode Terrain.** L’onglet calculait toujours pour aujourd’hui. Si une date prévue est aujourd’hui ou plus tard, elle est passée à `planHoraire` et s’affiche à côté des heures, par exemple « jeu. 10/12 ». Sans date, ou avec une date passée, l’affichage reste celui d’aujourd’hui.
- **C2, viseur.** Plusieurs objectifs au même sommet (Muletiers, Chèvres, GR 441 ; les deux Sancy) n’écrivent plus leur nom au même pixel. Un seul libellé par coordonnée identique ou à moins de 50 m : l’objectif visé s’il fait partie du groupe, sinon le nom le plus court. Les fiches ne changent pas.
- **C3, titre de l’accueil.** À 320 px, « Aujourd’hui » n’est plus coupé en « Aujou… ». Le titre est entier de 320 à 430 px. À 407 px, l’en-tête garde le même retrait qu’avant.
- **C4, onglets de la fiche.** À 320 px, « Itinéraire » ne chevauche plus « Prépa » : le bandeau défile, chaque mot est entier, le texte reste en 16 px, les cibles restent d’au moins 44 px. À 407 px, les cinq onglets restent visibles ensemble.

## v44.6 — 7 décembre 2026

Style, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques octet pour octet (seul le numéro de cache du service worker passe de v44.5 à v44.6). Les couleurs de rôle passent par les variables déjà là ; les quatre tailles passent par `--fs-sec`, `--fs-txt`, `--fs-title` et `--fs-key`.

### Échelle (maquette A5)

- Quatre tailles dans toute l’appli : **13 px** pour le secondaire, **16 px** pour le texte et les boutons, **20 px** pour les titres, **28 px** pour le chiffre clé (horaires Départ / Demi-tour / Retour, et les autres grands chiffres). Les libellés de la barre restent en 13 px pour tenir à 320 px.

### Couleurs et icônes (maquette A6)

- Trois rôles : **glacier** pour l’info et les surtitres, **soleil** pour l’action, **rouge** pour le danger seulement. Le vert de réussite et les pastilles météo ne changent pas de sens.
- Le glacier `#7cc8ea` reste au-dessus de 4,5:1 sur le fond sombre et en Soleil nuit. En **Plein soleil**, l’info redevient l’encre sur l’ivoire : la palette ivoire / noir de la v44.4 reste en place.
- Les emoji des boutons (crayon, corbeille, Partir, sac d’équipement, calendrier, appareil photo, etc.) deviennent des icônes au trait, en SVG dans la page, le même geste que la barre. L’icône a `aria-hidden` ; le libellé du bouton reste.

### À vérifier sur le Xiaomi

- Accueil : les trois horaires se lisent en grand, le surtitre est bleu clair, Partir est orange avec une icône au trait. La date prévue a un calendrier, pas un emoji.
- Équipement : le crayon et la corbeille sont des traits, chacun ≥ 44 px, sans se prendre l’un l’autre.
- Fiche d’un sommet au nom long, en largeur étroite : le titre passe à la ligne, il n’est pas coupé.
- Terrain, Soleil nuit puis Plein soleil : les heures restent lisibles. Plein soleil est ivoire et noir, pas bleu clair sur blanc.
- Un dialogue (supprimer une séance) : le texte est en 16 px, le titre en 20 px, Annuler et Supprimer se touchent chacun.
- La barre : Accueil, Journal, Objectifs, Progrès, Plus entiers.
- Le jeton de synchro est toujours là après Données. Une séance ajoutée survit à un rechargement.

## v44.5 — 7 décembre 2026

Accessibilité, sans changer le carnet : `DATA_VERSION` reste 4, le jeton reste dans `suiviMontagne.v1.sync`, et les fonctions de la zone rouge sont identiques octet pour octet (seul le numéro de cache du service worker passe de v44.4 à v44.5).

### Corrigé

- **C3.** `sessionEmpty` n’était écrite deux fois, à l’identique. Une seule définition reste. Le résultat est le même : une séance vide, une musculation sans exercices, une corde sans sauts, un tapis sans durée ni distance.
- **A1, cibles tactiles.** À 407 px de large, les contrôles trop petits ont été agrandis à au moins 44 × 44 px. Les couleurs et la taille des lettres ne changent pas. Un écart d’au moins 8 px sépare les boutons ✏️ et 🗑️ pour qu’un doigt ne prenne pas le voisin.
  - Équipement : ✏️ / 🗑️ mesurés à 28 × 28 px, puis à 44 × 44 px. La case à cocher garde son dessin ; c’est son étiquette qui fait 44 px de côté.
  - Mode Sortie : le ✕ mesuré à 27 × 21 px, puis à 44 × 44 px, sans recouvrir le titre ni le bouton SOS.
  - Fiche : le retour ‹ passe de 36 px à 44 px.
  - Terrain : « Enregistrer » et « Garder l’écran allumé ».
  - Les autres boutons, champs et listes déroulantes des écrans principaux suivent la même hauteur minimale.
- **A2, focus.** Les dialogues qui ne piégeaient pas encore le clavier le font : Mode Sortie, confirmation d’enregistrement, trace interrompue, fiche RETOUR, date prévue, prévenir un proche. À la fermeture, le focus revient à l’élément qui avait ouvert le dialogue. Échap ferme, ou choisit l’action qui ne supprime rien (Continuer, la trace locale reste).
- **Tableaux qui défilent.** `#tblW`, `#tblM` et les autres tableaux horizontaux ont `tabindex="0"`, `role="region"` et un nom. Les volets du mode Terrain et le mode Sortie aussi, pour la règle « zone qui défile focusable ».
- **Annonces.** Le conteneur `#toast` a déjà `role="status"` et `aria-live="polite"`. `toast()` n’est pas modifié. Un test vérifie que l’appel ne retire pas ces attributs.

### Mesures à 407 px (contrôles sous 44 px)

Avant, sur la version en ligne v44.4 : Accueil 1, Séances 7, Objectifs 129 (surtout des liens de sources), Équipement 313, fiche 3, Sortie 1, Terrain 0 à 2 selon l’onglet.

Après : 0 bouton, champ ou liste sous 44 px sur Accueil, Séances, Objectifs, Équipement, fiche, Terrain, Sortie et les dialogues ouverts pour l’essai. Restent des liens dans le texte (crédits photo, sources des fiches) : ce sont des liens de phrase, pas des boutons.

### Non intégré (à choisir)

- **A5 / A6.** Deux maquettes seulement, images 407 px, pas dans l’application. A5 : quatre tailles de texte (13, 16, 20, 28). A6 : trois rôles de couleur et des icônes au trait à la place des emoji.
- **P2, renderAll.** Rien n’est codé. `renderAll` reste l’appel unique de toutes les sections. Mesure, CPU ralenti ×4, trois passages : 53 ms, 54 ms, 55 ms. Le temps se répartit ainsi : préparation 20 ms, objectifs 13 ms, progrès 7 ms, équipement 6 ms, journal 3 ms, accueil 2 ms. Environ 3 900 nœuds DOM au total (équipement 892, objectifs 681, préparation 659, fiche 501). Piste proposée, sans toucher à la ligne `renderAll` : chaque `render…` compare une signature des données (et la date du jour, et l’heure de la météo) et ne reconstruit pas le HTML si rien n’a changé. Sur une modification d’une seule séance, le coût retomberait vers la seule section touchée, soit de l’ordre de 3 à 20 ms au lieu d’environ 55 ms, sans réduire le nombre de nœuds. Risque : une dépendance oubliée dans la signature laisserait un écran périmé.

### À vérifier sur le Xiaomi

- Équipement : le crayon et la corbeille se touchent chacun sans prendre l’autre. La case coche encore l’article.
- Mode Sortie : le ✕ est facile à atteindre et ne prend pas le titre. Le bouton retour Android ferme et revient au bouton Partir.
- Une suppression : Tab tourne dans le dialogue, Échap annule, le focus revient au bouton qui avait ouvert.
- Date prévue et « Prévenir un proche » : le focus entre dans la feuille et en sort au bon endroit.
- Terrain, onglet Trace : « Enregistrer » et « Garder l’écran allumé ».
- TalkBack, si activé : une confirmation brève (« Catégorie ajoutée », « Séance créée ») est lue.
- Le jeton de synchro est toujours là après une visite de l’écran Données. Une séance ajoutée survit à un rechargement.
