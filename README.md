# Croissants pas à pas

Une petite appli web pour réussir des croissants maison à la main, étape par étape, façon Thermomix.
D'après la recette de Fabrice Cottez (Boulangerie Pas à pas) : https://www.youtube.com/watch?v=G5ScLaxpjII

## Ce que fait l'appli

- Liste de courses à cocher et à imprimer
- Ingrédients par étape (détrempe, tourage, dorure)
- Résumé de la recette
- Quantités et dimensions recalculées selon le nombre de croissants (4 à 40)
- Version 2 jours (nuit au frigo, sans sonnerie) ou 1 journée
- Planning horaire calculé automatiquement
- Recette suivie : une étape à la fois, objectif à atteindre, dimensions, minuteurs avec sonnerie pour les repos, la pousse, la cuisson et le refroidissement
- Sauvegarde automatique : tu peux fermer l'onglet et reprendre où tu en étais

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt sur GitHub, par exemple `croissants`.
2. Ajoute les fichiers `index.html` et `README.md` (bouton "Add file" puis "Upload files").
3. Va dans **Settings > Pages**.
4. Dans "Build and deployment", choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
5. Après une minute, ton site est en ligne à l'adresse `https://TON-PSEUDO.github.io/croissants/`.

Tu peux aussi simplement ouvrir `index.html` en double-cliquant dessus, sans rien mettre en ligne.

## Pendant la recette

- Clique sur **Commencer la recette** : ça active le son et demande l'autorisation des notifications. Accepte.
- Laisse l'onglet ouvert et l'ordinateur sans mise en veille.
- Si tu recharges la page, un bandeau te demande de cliquer pour réactiver le son. Le minuteur, lui, a continué.

## Ajuster la recette

Toutes les valeurs réglables sont en haut du script, dans l'objet `CONFIG` de `index.html` : quantités, dimensions des triangles, températures, durées des repos, de la pousse et de la cuisson, horaires par défaut.
