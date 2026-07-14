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
- la répartition et les longueurs inclinées des cadres transversaux.

Les angles et les longueurs du contour sont des mesures en plan. Les seules longueurs inclinées sont celles calculées séparément dans le tableau des cadres.

## Vue cadres

La vue cadres répartit les cadres sur les façades longitudinales qui bordent les pans. Une façade est considérée longitudinale lorsque sa projection dans la direction du faîtage est au moins aussi importante que sa projection transversale. Plusieurs segments successifs peuvent donc former le même côté de référence sur un contour irrégulier.

Le côté dont la longueur cumulée est la plus grande fixe le nombre de travées. Les cadres y sont espacés de 0,60 m depuis la première extrémité ; le dernier intervalle absorbe le reste et peut donc être plus court. Le même nombre de cadres est ensuite réparti régulièrement sur le côté plus court ; son entraxe est donc calculé et peut être différent.

Pour une toiture bipente, les deux poteaux portant le même numéro et leur point de faîtage sont strictement alignés en vue plan. Le point de faîtage est calculé comme l’intersection de la droite reliant les deux poteaux avec la ligne de faîtage. Les cadres peuvent donc être obliques par rapport au faîtage et leurs intersections sur celui-ci ne sont pas nécessairement espacées régulièrement. Chaque moitié du cadre reste dans le plan de son pan de toiture. Le tableau donne, du poteau le plus au nord vers le poteau opposé :

- la hauteur du premier poteau ;
- son écart en plan avec le poteau correspondant du cadre suivant ;
- la longueur inclinée jusqu’au faîtage ;
- la longueur inclinée depuis le faîtage ;
- la hauteur du poteau opposé.
- l’écart en plan entre ce poteau opposé et celui du cadre suivant.

Le dernier cadre affiche un tiret pour les deux écarts, puisqu’il ne possède pas de cadre suivant.

En monopente, une seule longueur inclinée relie les deux poteaux. Dans le vocabulaire de charpente, cette pièce inclinée correspond plutôt à un chevron ou à un arbalétrier ; une panne est normalement longitudinale et parallèle au faîtage.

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
