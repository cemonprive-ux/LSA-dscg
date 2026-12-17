# LSA DSCG — consignes de mise à jour

- Site statique (GitHub Pages) utilisé aussi comme application sur l'écran d'accueil.
- L'écran « Nouvelle version disponible » (assets/app-nav.js) s'affiche quand `version.json` change.
- **À chaque modification livrée sur main, lancer `scripts/bump-version.sh "Phrase courte pour les étudiants"`** et inclure `version.json` dans le commit. La note est affichée dans la bannière : une phrase claire, sans jargon.
- Filet de sécurité : le workflow `.github/workflows/bump-version.yml` incrémente la version (note générique) si un push sur main n'a pas touché `version.json`.

## Écran de mise à jour obligatoire (règle de l'auteur)

L'écran « Nouvelle version disponible » (`assets/app-nav.js`) occupe tout l'écran du téléphone et bloque l'accès au site
tant que l'élève n'a pas touché « Mettre à jour ». Ne jamais réintroduire de bouton « Plus tard », de croix de fermeture
ni de bandeau réduit : c'est un choix volontaire pour forcer la mise à jour.

## Tests en ligne : surveillance renforcée (règle de l'auteur, 17/12/2026)

Tout test ou évaluation en ligne proposé aux élèves depuis cette application (carte de la rubrique Tests qui ouvre un
serveur de test Cloudflare, ou évaluation intégrée à une page du site) applique la surveillance renforcée, sans la redemander :

- module unique `surveillance.js` (référence : projet claude.ai « Web-app BTS SIO », `sio-server/src/surveillance.js`
  et `SURVEILLANCE.md` ; aussi dans les compétences « test-anglais-en-ligne-sio » et « test-co-en-ligne »,
  dossier `references/`), inclus avant le script de la page élève ;
- plein écran demandé au clic « Commencer le test » ;
- quatre incidents enregistrés (heure, durée, nature) et envoyés aussitôt à l'enseignant : page quittée, perte de focus
  (autre fenêtre ou application touchée), fenêtre réduite (écran partagé, fenêtre flottante), sortie du plein écran ;
- question masquée par l'écran « Test en pause » pendant l'incident ;
- à chaque incident, message **en rouge** : « … ce problème vient d'être signalé à votre enseignant », puis bandeau rouge
  permanent « Incident signalé à l'enseignant : <nature> · N incidents au total » ;
- écran maintenu allumé, filigrane au nom de l'élève ; console enseignant : natures, durées, incident en cours, alerte
  au-delà de 2 incidents ;
- console enseignant : alerte sonore à chaque nouvel incident (module `alerte-console.js`, même référence : trois bips,
  bandeau rouge « Nouvel incident : NOM (nature) », 🔔 dans le titre de l'onglet, bouton « Alerte sonore »,
  actualisation toutes les 5 s pendant le test) ; pas de sirène sur le téléphone de l'élève ;
- rappeler à l'enseignant l'essai réel avant un test noté (Android dont Samsung, iPhone, ordinateur).

Modifier ce fichier ne change pas le site : ne pas toucher à `version.json` pour cela.
