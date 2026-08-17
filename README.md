# Déclaration d'entrée au port de plaisance — maquette

Maquette interactive (front-end uniquement, un seul fichier `index.html`) du parcours de
déclaration d'entrée pour les plaisanciers, avec espace de vérification pour l'autorité
portuaire. Basée sur le décret n° 2026-753 du 8 août 2026 (article R.232-24 du code de la
sécurité intérieure).

## Déployer sur GitHub Pages

Dans ton dépôt GitHub Pages existant :

```bash
# depuis la racine de ton dépôt local
cp -r /chemin/vers/declaration-port-plaisance ./declaration-port-plaisance
git add declaration-port-plaisance
git commit -m "Ajout de la maquette déclaration d'entrée port de plaisance"
git push
```

L'URL sera ensuite :
- `https://<ton-pseudo>.github.io/<nom-du-depot>/declaration-port-plaisance/`
  si ton dépôt sert plusieurs projets, ou
- `https://<ton-pseudo>.github.io/declaration-port-plaisance/`
  si ton dépôt est celui qui sert `https://<ton-pseudo>.github.io/` à la racine.

Aucune configuration supplémentaire n'est nécessaire : GitHub Pages sert le fichier
`index.html` tel quel dès qu'il détecte le dossier.

## ⚠️ Ce que cette maquette n'est PAS

Cette version est un **prototype de démonstration** pour valider l'ergonomie et le
parcours métier avec les équipes du port. Elle ne doit pas être utilisée pour traiter de
vraies déclarations, pour trois raisons :

### 1. Aucun stockage réel — tout disparaît à la fermeture de l'onglet

GitHub Pages ne sert que des fichiers statiques : il n'y a ni base de données, ni serveur,
ni disque de stockage. Tout ce que fait la maquette (déclarations créées, statuts de
vérification, documents déposés) vit uniquement dans la mémoire du navigateur pendant la
session en cours :

- Les documents déposés (papiers du navire, assurance, pièces d'identité) sont lus
  localement par le navigateur pour en afficher un aperçu, mais **ne sont jamais envoyés
  nulle part** — ils ne quittent pas l'ordinateur de la personne qui les dépose.
- Dès que l'onglet est fermé ou la page rechargée, absolument tout est perdu : les
  déclarations créées pendant la session, les décisions de l'autorité portuaire, les
  documents.
- Il n'y a donc, dans cette version, aucune conservation de 2 ans (données) ni de 3 ans
  (journaux d'accès) comme l'exige l'article R.232-24 — c'est un point bloquant pour une
  mise en production.

### 2. Aucune sécurité réelle

- Le mot de passe de l'espace autorité portuaire est écrit en clair dans le code source de
  la page : n'importe qui peut l'ouvrir avec les outils de développement du navigateur et
  le lire, ou même contourner entièrement la vérification. Ça décourage un accès
  occasionnel, ce n'est pas une protection.
- Il n'y a pas de compte nominatif par agent, donc pas moyen de savoir réellement "qui a
  fait quoi" — pourtant exigé par le VI de l'article R.232-24 (journalisation avec
  identifiant de l'auteur).

### 3. Emails uniquement simulés

Les notifications au déclarant (acceptation, refus avec motifs, modification) s'affichent
à l'écran mais ne sont pas réellement envoyées. Pas de configuration à faire pour l'instant
puisqu'aucun email n'est demandé dans cette version.

## Pour une vraie mise en production

Il faudra, indépendamment de cette maquette :

- un **back-end** avec une vraie base de données (les déclarations, statuts, journaux
  d'accès) ;
- un **espace de stockage de fichiers** sécurisé et chiffré pour les documents déposés
  (pièces d'identité, papiers du navire), avec purge automatique après le délai légal de
  conservation (2 ans) et conservation séparée des journaux d'accès (3 ans) ;
- une **authentification réelle** : compte nominatif et habilité pour chaque agent portuaire
  (le décret l'exige explicitement), et une vérification d'identité adaptée côté
  déclarant ;
- un hébergement compatible avec la sensibilité des données traitées (identité, documents
  officiels, transmission possible à la police/gendarmerie/douanes) — à envisager auprès
  d'un hébergeur souverain ou qualifié plutôt qu'un hébergement statique grand public.

Ces points sont détaillés dans le cahier des charges du projet (section « Points à
clarifier / suivre »).
