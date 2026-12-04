# Accommodation cost, dates and attachment

Since version 2, the **Hébergement** (*Accommodation*) form (hotel, gîte, campsite) also lets you note **how much the stay costs**, **correct the dates** and **attach a file**. The rest of the form is described in [Choose where to sleep](hebergement.md).

![The « Hébergement » form with the cost of the stay](../images/captures/hebergement-cout.png){ .capture loading=lazy }

## The name fills in the rest

In **Nom de l'hébergement** (*Accommodation name*), type the name of the hotel or campsite, then pick a suggestion. The **address**, **postcode**, **town**, **country** and, if OpenStreetMap knows it, the **phone number** fill in by themselves. You can change them.

## Correct the dates

In **Votre séjour** (*Your stay*):

- **Arrivée** (*Arrival*): pick the date in the calendar. It cannot be **before today**.
- **Nombre de jours** (*Number of days*): use the **−** and **+** buttons.
- **Départ** (*Departure*): it is calculated for you.

The new dates are saved with the accommodation.

## The cost of the stay

The **Coût du séjour** (*Cost of the stay*) field is optional. Enter the total price.

- Next to it, the app works out the **price per night**, for example: « soit ≈ 190 € / nuit · 2 nuits ».
- A green banner reminds you that this amount will be **added to the budget automatically** (Accommodation category).
- Your answer to **« L'hébergement est-il déjà payé ? »** (*Is the accommodation already paid?*) decides whether it counts in **Déjà payé** (*Already paid*) or **À payer sur place** (*To pay on site*).

See [View the budget](../budget/consulter.md).

## Attach a file

At the bottom of the form, **Ajoutez un visuel (facultatif)** (*Add an attachment, optional*): drag a file or click <span class="ui">parcourir</span> (*browse*).

- Formats: **JPG, PNG or PDF**, 10 MB at most.
- One file per accommodation.
- Handy for the **access map**, the **gate code** or the **booking confirmation**.

The file then shows on the stop page.

## The payment reminder

If the accommodation is **to pay on site**, the stop page shows a **Rappel de paiement** (*Payment reminder*) line, for example: « Alarme le jeu. 15 oct. à 18:00 · 380 € à régler sur place ».

- The reminder time is set on the [Notifications](../voyage/notifications.md) page: on arrival day at 9:00, the evening before at 18:00 (default) or 2 days before at 18:00.
- The **switch** on the right turns the reminder off for this accommodation.
- When the time comes, you get the **« Rappel de paiement »** notification.

## Mark as paid

On the stop page, click <span class="ui">Marquer comme payé</span> (*Mark as paid*).

- The line becomes **« Payé · 380 € »** and the reminder disappears.
- In the budget, the amount moves from **À payer sur place** to **Déjà payé**.
- A **« Paiement enregistré »** (*Payment recorded*) message appears with an <span class="ui">Annuler</span> (*Undo*) button, in case you clicked by mistake.
