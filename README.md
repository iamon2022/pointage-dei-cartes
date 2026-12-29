# Cartes hors connexion

Cartes vectorielles de 9 pays d'Afrique de l'Ouest (Bénin, Burkina Faso, Côte d'Ivoire, Ghana, Guinée, Libéria, Mali, Niger, Togo), au format PMTiles découpé en morceaux de 4 Mo. `cartes.json` donne la liste des morceaux et leur empreinte SHA-256.

Les fichiers `*-routes-*` contiennent le réseau routier de chaque pays (graphe compact, gzip), pour le calcul d'itinéraire sans réseau.

`appli.json` indique la dernière version de l'application Android DEI Survey terrain, dont l'APK est dans `appli/`. L'application le lit pour afficher « Nouvelle version disponible ». La page `appli/index.html` propose toujours cette dernière version.

Le manuel d'utilisation (PDF, Word et PowerPoint) est dans `manuel/`. Les noms de fichiers ne changent pas d'une version à l'autre, pour garder les mêmes liens.

Le dossier `plan-gps/` fait la même chose pour l'application DEI Plan GPS (ancien nom : Plan GPS) : `plan-gps/appli.json` (dernière version), l'APK, la page d'installation `plan-gps/index.html` et le manuel, dans `plan-gps/manuel/`.

Données : © contributeurs OpenStreetMap, Overture Maps Foundation, édition du 16/12/2026. Licence des données : [ODbL](https://opendatacommons.org/licenses/odbl/1-0/) ; lieux (places) d'Overture Maps : [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/).
