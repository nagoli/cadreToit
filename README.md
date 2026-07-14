# Charpente 3D

Outil statique pour explorer la géométrie d’une charpente à partir d’un contour au sol irrégulier.

## Lancer le projet

Il n’y a aucune dépendance à installer. Ouvrir `index.html` dans un navigateur suffit. Pour bénéficier d’une origine locale stable lors des essais, on peut aussi lancer :

```sh
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.

## Ce que calcule l’outil

- la longueur horizontale de chaque côté du contour ;
- l’angle intérieur entre deux côtés successifs, en vue plan ;
- la hauteur théorique de chaque poteau pour une toiture monopente ou bipente ;
- la hauteur du faîtage et son décalage pour une bipente.

Les angles et les longueurs sont des mesures en plan. Ce ne sont donc ni les angles des pans de toiture, ni les longueurs inclinées des chevrons.

## Saisir une cote

Sélectionner un sommet dans le plan. Les deux champs associés permettent de modifier :

- la distance de ce sommet au suivant ; le sommet suivant se déplace dans le relèvement actuel ;
- l’angle intérieur au sommet sélectionné ; le sommet suivant pivote en conservant cette distance.

Valider avec `Entrée` ou en quittant le champ. `Échap` restaure la valeur précédente. Une modification qui rendrait le contour auto-croisé est refusée. Cette saisie est locale : elle ne résout pas simultanément toutes les cotes du polygone comme le ferait un solveur de contraintes.

## Repère géographique

Le haut du plan est le Nord (`+Y`) et la droite est l’Est (`+X`). La flèche `N` de la vue 3D est la projection de ce même axe Nord : elle tourne donc avec la caméra, sans inverser la géométrie du plan.

## Mémoire locale

Après chaque modification, le contour et les paramètres de toiture sont enregistrés automatiquement dans le stockage local du navigateur. La dernière configuration est restaurée à la prochaine ouverture avec le même navigateur et le même appareil. Elle n’est pas synchronisée avec un compte ni envoyée sur un serveur.

## Limite importante

Les cotes affichées sont géométriques : elles ne constituent pas un dimensionnement de structure. Avant fabrication, il faut notamment intégrer les sections de bois, platines, assemblages, charges, contreventements, règles locales et la validation d’un professionnel compétent.
