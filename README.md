# Site One Page avec Tailwind CSS

## Présentation
Site web d'une seule page (wireframes), réalisé avec HTML et Tailwind CSS.

**Thème du site :** Wireframes sur les flexbox
**Chef de projet :** Mahamadou Fallou NDIAYE

## Répartition des sections

| Membre | Sections | Branche | commit |
|---|---|---|---|
| Mahamadou Fallou NDIAYE (chef de projet) | Body | `feature/fallou` | `Style body` |
| Assane GUEYE | section 3 et 5 | `feature/assane` | `Section 3 (Ajout 6 rectangles)`, `Section 5 (Ajout 4 cercles)` |
| Warren SOULTON| 6 et 7 | `feature/warren` | `Section 6 (Ajout 2 rectangles)`, `Section 7 (Ajout 4 cercles et deux rectangles)` |
| Fary THIOYE | section 1, 2 et 4 | `feature/fary` | `Section 1 (Ajout 2 rectangles)`, `Section 2 (Ajout 1 petit rectangle)`,`Section 4 (Ajout 1 grand rectangle)` |


## Rôle du chef de projet
- Suivre l'avancement de chaque membre
- Vérifier le code avant chaque fusion dans `develop`

## Workflow Git
1. `main` contient uniquement la version stable. On ne travaille jamais directement dessus.
2. `develop` est créée à partir de `main` et sécurisée par le chef de projet qui seul peut merger.
3. Chaque membre crée sa branche à partir de `develop` :
   ```bash
   git swich develop
   git pull origin develop
   git switch -c feature/nom-du-membre
   ```
4. Après le travail, il envoie sa branche :
   ```bash
   git add .
   git commit -m "Section numéro-section (Ajout ...)"
   git push -u origin feature/nom-du-membre
   ```
5. Il ouvre une Pull Request vers `develop`, que le chef de projet vérifie.

## Règles communes
- Utiliser les classes Tailwind (flex, rounded, w, h, m, border ...)
- Utiliser les mêmes couleurs (white)
- Ne modifier que ses propres sections, pour éviter les conflits
