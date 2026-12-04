# Ouvrir l'itinéraire dans le GPS

RoadsPlanner ne guide pas lui-même : il **ouvre le trajet dans l'application GPS de votre choix**, sans recopier l'adresse.

## Où trouver le bouton ?

| Où | Bouton | Destination |
|---|---|---|
| Tableau de bord, sous la carte **Trajet** | <span class="ui">Itinéraire vers Chamonix</span> | Les étapes qui restent, à partir de votre position |
| Panneau **En cours** de « Mes roadtrips » | <span class="ui">Itinéraire vers Brest</span> | Les étapes qui restent |
| Klaxon reçu | <span class="ui">Y aller</span> | Le point de rendez-vous |

Le bouton n'apparaît pas si le roadtrip est déjà fait.

## Choisir l'application

La première fois, une fenêtre **« Ouvrir l'itinéraire avec… »** vous propose :

- **Google Maps** ;
- **Waze** ;
- **Plans (Apple)** ;
- **Autre appli GPS…** : sur Android, la liste des applications installées.

![La fenêtre « Ouvrir l'itinéraire avec… »](../images/captures/itineraire-gps.png){ .capture loading=lazy }

L'application GPS s'ouvre dans un **nouvel onglet**. Le départ est votre **position actuelle** : c'est le GPS qui la connaît.

!!! tip "Se souvenir de mon choix"
    Laissez cochée la case **Se souvenir de mon choix** : le bouton devient alors <span class="ui">Y aller avec Google Maps</span> (ou l'application choisie) et ouvre directement le trajet. Pour changer, cliquez sur le lien <span class="ui">Changer d'appli</span> sous le bouton.

## Un trajet en plusieurs étapes

Avec **Google Maps** et **Plans**, l'itinéraire enchaîne **toutes les étapes qui restent**, dans l'ordre, jusqu'à 10 étapes. Les étapes déjà passées sont retirées.

**Waze** et **Autre appli GPS** ne savent aller qu'à **une seule destination** : ils ouvrent la prochaine étape.

!!! info "Quelle adresse est envoyée ?"
    Pour chaque étape, l'application envoie l'adresse de l'**hôtel ou du camping** s'il y en a un, sinon celle de la **famille**, sinon la **ville** de l'étape.
