# Journal des versions

## v44.7 — 7 décembre 2026

Gain de vitesse sur les rendus, sans changer le carnet. `DATA_VERSION` reste 4. Le jeton reste dans `suiviMontagne.v1.sync`. `renderAll()` et le reste de la zone rouge sont identiques octet pour octet. Le style v44.6 (tailles, glacier, icônes au trait) est conservé. Seul le numéro de cache du service worker passe de v44.6 à v44.7.

### Ce qui change

Chaque fonction `render…` appelée par `renderAll` reconstruit son HTML seulement si une empreinte de ses données a changé. L’empreinte est calculée dans ces fonctions, pas dans `renderAll`. En cas de doute (empreinte illisible, conteneur encore vide), l’écran est redessiné.

`renderFresh()` oublie les empreintes. Il est appelé après un import, une synchro, une restauration, une écriture venue d’un autre onglet, et au chargement. Un passage à minuit (`memoDayWatch`, au retour dans l’appli ou dans la minute) oublie aussi les empreintes et redessine.

### Dépendances surveillées

- **Journal** : date du jour, Plein soleil, séances, objectifs, activité, préférences, rappel d’écart, bandeau « hier », filtre (type, recherche, période), mois ouverts.
- **Objectifs** : minute, Plein soleil, page affichée (pour l’animation du bandeau), séances, objectifs, météo des feux.
- **Préparation** : minute, Plein soleil, séances, objectifs, équipement, activité, préférences.
- **Progrès** : date du jour, Plein soleil, séances, objectifs, activité, préférences, trace Terrain, volet Quotidien affiché.
- **Poids** : Plein soleil, pesées, nombre de semaines des graphiques.
- **Équipement** : Plein soleil, articles, liste de sac, sortie et modèle choisis, sac du Jour J, sommet du mode Sortie ou Terrain.
- **Accueil** : minute, Plein soleil, séances, objectifs, météo des feux.
- **Fiche** : numéro, onglet, page, minute, Plein soleil, hors-ligne, texte du catalogue (« Vérifié le »), séances, objectifs, équipement, activité, préférences, météo en cache, préparation hors-ligne, feux. Si une trace doit s’afficher et que la carte n’est plus là, la fiche est reconstruite (la carte Leaflet est libérée comme avant).

Plein soleil est une classe sur `body`. Un rendu sauté ne l’enlève pas : l’écran Terrain / Sortie change par le CSS.

### Mesures (CPU ralenti ×4, 1 échauffement non compté, 5 passes, médiane)

Machine de l’agent, journal fictif de 24 séances. Avant = v44.5. Après = cette branche.

| Scénario | Avant (ms) | Après (ms) | Écart |
| --- | ---: | ---: | ---: |
| Premier rendu | 92 (85, 90, 92, 107, 115) | 103 (95, 102, 103, 109, 115) | pas de gain |
| Modifier une séance | 86 (74, 82, 86, 114, 121) | 75 (65, 70, 75, 75, 107) | environ 13 % |
| Cocher le plan | 83 (75, 82, 83, 102, 134) | 76 (55, 71, 76, 76, 115) | environ 8 % |
| Changer d’onglet (Préparation) | 69 (48, 66, 69, 79, 97) | 54 (35, 46, 54, 70, 80) | environ 22 % |
| Changer d’onglet (Objectifs) | 67 (51, 66, 67, 69, 82) | 15 (13, 14, 15, 16, 17) | environ 78 % |
| `renderAll` sans rien changer | 127 (65, 83, 127, 130, 134) | 0 (0, 0, 0, 1, 2) | le temps tombe à une empreinte |

Le gain demandé (30 % sur une modification) n’est pas là. Une séance ou une case du plan change la préparation, les objectifs, le progrès, le journal et l’accueil : ces sections sont quand même redessinées. On économise surtout l’équipement et le poids, et le coût de l’empreinte mange une partie de cette économie. Les passes bougent beaucoup (une médiane de 7 passes, un autre jour de mesure, montrait plutôt 30 à 40 % sur la séance et le plan). Ce qui est stable : un `renderAll` qui se répète sans donnée nouvelle ne reconstruit plus les ~3 900 nœuds, et l’onglet Objectifs s’ouvre nettement plus vite.

Le premier affichage ne peut pas être plus court : il faut bien construire le HTML une fois.

### À vérifier sur le Xiaomi

- Ajouter une séance : le journal, l’accueil, la préparation et les progrès montrent la séance. L’équipement ne clignote pas.
- Cocher puis décocher p0, p1, p2, p3 et p4 sur une fiche : le compteur du plan et le pourcentage de préparation suivent.
- Changer d’onglet plusieurs fois (Accueil, Journal, Objectifs, Préparation, Progrès, Équipement) : rien ne reste à l’ancienne séance.
- Plein soleil : Terrain et Sortie passent en ivoire. Les autres écrans ne perdent pas leur contenu.
- Fiche : les onglets Aperçu, Itinéraire, Prépa, Sortie, Infos montrent le bon volet. Une trace GPX s’affiche encore.
- Import ou synchro : tout l’écran se met à jour, y compris une séance arrivée de l’autre appareil.
- Laisser l’appli ouverte jusqu’au lendemain, ou la rouvrir le matin : la date du jour a changé.
- Le jeton est toujours là après Données. Une séance ajoutée survit à un rechargement.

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
