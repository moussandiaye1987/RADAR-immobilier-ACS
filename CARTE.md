# Carte interactive (Leaflet + OpenStreetMap)

Sur ordinateur (≥ 1024 px), la liste et la carte sont affichées côte à côte ; la carte est chargée à l'ouverture de la page.
Sur téléphone et tablette, un bouton flottant **Liste / Carte** bascule entre les deux vues en conservant les filtres et la position dans la liste ; la carte est chargée à sa première ouverture.
Synchronisation : « Localiser » sur une fiche ouvre le repère sur la carte ; un clic sur un repère sélectionne la fiche, et « Voir la fiche » dans la bulle y revient.

- **Bibliothèques** : Leaflet 1.9.4 et Leaflet.markercluster 1.5.3, copiées dans `vendor/` (aucun CDN, licences incluses).
- **Fond de carte** : tuiles OpenStreetMap (gratuites, sans clé ; attribution affichée). Aucune API payante.
- **Position** : si une annonce porte `lat` et `lng` dans `annonces.json` (en Île-de-France), ce point est utilisé. Sinon, la carte place le repère au **centre approximatif de la commune** (`data/communes_idf.json`, 1 278 entrées), et la fiche l'indique : ce n'est jamais l'adresse du bien. Pour Paris, tous les arrondissements partent du centre de Paris. Une commune introuvable n'apparaît pas sur la carte ; le compteur sous la carte le signale.
- **Filtres** : la carte affiche exactement les annonces de la liste (tous les filtres s'appliquent, y compris « Profil du bien » et « Afficher les annonces archivées »).
- **Couleur des repères** : vert = Type V confirmé, orange = Potentiel Type V — à vérifier, bleu = Salle Type L existante. La fiche indique aussi le profil du bien.
- **Regroupement** : les repères proches sont regroupés en grappes ; un clic zoome, au zoom maximal les repères superposés s'écartent.
- **Données des communes** : `python3 scripts/generer_communes.py` (centres calculés à partir des contours IGN Admin Express, licence ouverte). À relancer seulement si des communes fusionnent.
- **Tests** : `python3 scripts/test_carte_donnees.py` et `NODE_PATH=$(npm root -g) node scripts/test_filtres.js` (bouton, repères, synchronisation avec les filtres, fiche, regroupement, coordonnées exactes, mobile).
