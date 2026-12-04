# Open the route in your GPS

RoadsPlanner does not guide you itself: it **opens the route in the GPS app of your choice**, without copying the address.

## Where is the button?

| Where | Button | Destination |
|---|---|---|
| Dashboard, below the **Trajet** (*Route*) map | <span class="ui">Itinéraire vers Chamonix</span> (*Route to Chamonix*) | The remaining stops, from your current position |
| **En cours** panel of « Mes roadtrips » | <span class="ui">Itinéraire vers Brest</span> | The remaining stops |
| Klaxon received | <span class="ui">Y aller</span> (*Go there*) | The meeting point |

The button is not shown if the road trip is already done.

## Choose the app

The first time, an **« Ouvrir l'itinéraire avec… »** (*Open the route with…*) window offers:

- **Google Maps**;
- **Waze**;
- **Plans (Apple)** (*Apple Maps*);
- **Autre appli GPS…** (*Other GPS app…*): on Android, the list of installed apps.

![The « Ouvrir l'itinéraire avec… » window](../images/captures/itineraire-gps.png){ .capture loading=lazy }

The GPS app opens in a **new tab**. The starting point is your **current position**: the GPS knows it.

!!! tip "Remember my choice"
    Leave **Se souvenir de mon choix** (*Remember my choice*) ticked: the button then becomes <span class="ui">Y aller avec Google Maps</span> (*Go there with Google Maps*, or the app you chose) and opens the route directly. To switch, click the <span class="ui">Changer d'appli</span> (*Change app*) link below the button.

## A route with several stops

With **Google Maps** and **Apple Maps**, the route chains **all the remaining stops**, in order, up to 10 stops. Stops already passed are left out.

**Waze** and **Other GPS app** can only go to **one destination**: they open the next stop.

!!! info "Which address is sent?"
    For each stop, the app sends the address of the **hotel or campsite** if there is one, otherwise the **family's** address, otherwise the stop's **town**.
