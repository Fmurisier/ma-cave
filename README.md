# Ma cave à vin (application installable, hors ligne)

Les vins sont enregistrés **dans le téléphone** (fonctionne sans réseau). Le bouton **Maj** envoie une copie dans un dépôt GitHub privé et récupère ce que Claude y a complété.

## 1. Mettre l'application en ligne (GitHub Pages, une seule fois)

1. Sur github.com, crée un dépôt **public** `ma-cave`.
2. « Add file » → « Upload files » : glisse les 5 fichiers (index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png) → « Commit changes ».
3. « Settings » → « Pages » → « Deploy from a branch » → `main` / `(root)` → « Save ».
4. Après ~1 minute : `https://TON-PSEUDO.github.io/ma-cave/`. Le code est public, pas tes vins.

## 2. L'installer sur le téléphone

Ouvre l'adresse une première fois avec du réseau, puis :
- iPhone (Safari) : Partager → « Sur l'écran d'accueil ».
- Android (Chrome) : menu ⋮ → « Installer l'application ».

Pour récupérer tes 11 vins actuels : ⚙ → « Importer un fichier » → `ma-cave-import.json`.

## 3. Le dépôt privé de données et le jeton

1. Crée un second dépôt, **privé**, `ma-cave-data`, avec l'option « Add a README ».
2. github.com → ton avatar → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → « Generate new token ».
3. « Repository access » : *Only select repositories* → `ma-cave-data` uniquement.
4. « Permissions » → Repository permissions → **Contents : Read and write**. Durée au choix (ex. 1 an).
5. Copie le jeton (`github_pat_…`), ouvre l'application → ⚙ → dépôt `ton-pseudo/ma-cave-data` + jeton → « Enregistrer et synchroniser ».

Le jeton reste dans ton téléphone. Ne l'enregistre pas sur un téléphone prêté.

## 4. Utilisation

- Hors ligne : photo + nom (ou photo seule), la fiche passe dans « À compléter ».
- Avec réseau : touche **Maj**. L'application indique « N fiches à lire par Claude ».
- Dans une conversation avec Claude, écris **« maj »** (en donnant le nom du dépôt privé). Claude lit les photos, complète les fiches et les enregistre dans `cave.json`.
- Retouche **Maj** : les fiches complétées arrivent dans l'application.

## Format de `cave.json` (pour Claude)

`{"v":1,"wines":[{id,name,type,producer,region,vintage,qty,pairing,apero,drinkFrom,drinkTo,estimated,origin,price,priceCur,location,rating,grapes,notes,photo(data URL JPEG),todo,log,createdAt,updatedAt}]}`
Pour compléter une fiche : renseigner les champs lus sur l'étiquette, `todo:false`, `estimated:true` si la période est estimée, et mettre `updatedAt` à l'heure actuelle en millisecondes (la plus récente gagne). Ne jamais toucher `qty` ni `log`.

## Limites

- La lecture d'étiquette se fait par Claude à la demande, pas automatiquement à l'ouverture.
- Si tu vides les données du navigateur ou désinstalles l'application, les vins non synchronisés disparaissent : touche Maj ou exporte de temps en temps.
- Si deux appareils modifient le même vin, la modification la plus récente gagne.
