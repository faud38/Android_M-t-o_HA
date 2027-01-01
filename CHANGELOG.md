# Historique des versions

Le numéro de version de l'application est le numéro de compilation GitHub (v1, v2, v3…).

| Date | Modifications |
|---|---|
| 14/11/2026 | Première version : widget 7 jours (mêmes règles que la carte Home Assistant v11), détail heure par heure, réglages, vigilance et pluie dans l'heure via Home Assistant, mise à jour automatique |
| 14/11/2026 | Calculs lus dans le fichier partagé `meteo-calculs.js` de Home Assistant (même fichier que la carte), règles intégrées gardées en secours, source des calculs affichée dans l'application |
| 14/11/2026 | Six formats de widget : Grand, Mini, Carré, Bandeau, Moyen, Horloge. Copie de secours des règles mise à jour (version 2 : pluie le soir ou la nuit seulement → icône de tendance) |
| 14/11/2026 | Recherche de mise à jour : secours par la page web GitHub si l'API répond en erreur ; message d'erreur complet affiché |
| 15/11/2026 | Écran de détail : barre des 7 jours en haut, détail heure par heure du jour choisi en dessous (ouvert sur le jour touché) |
| 15/11/2026 | Écran de détail : indice de fiabilité (5 points de couleur) sous chaque jour |
| 15/11/2026 | Bandeau et Moyen : toucher la météo du jour ouvre son détail (au lieu d'actualiser) ; bouton « Actualiser » dans l'écran de détail |
| 15/11/2026 | Écran de détail : glisser le doigt à gauche ou à droite pour passer au jour suivant ou précédent |
| 15/11/2026 | Notification de mise à jour avec la liste des nouveautés depuis la version installée ; vérification toutes les 3 h, une seule notification par version |
| 15/11/2026 | Écran de détail : les jours défilent en suivant le doigt (pages), plus fluide |
| 15/11/2026 | Nuages bas demandés à Open-Meteo ; liste des données horaires lue dans meteo-calculs.js (plus de nouvelle version de l'appli pour en ajouter) ; copie de secours des règles en version 3 |
| 16/11/2026 | Sécurité : si Home Assistant refuse le jeton (401/403), l'appli arrête aussitôt ses appels jusqu'au prochain enregistrement des réglages, pour ne plus provoquer de bannissement d'adresse IP |
| 16/11/2026 | Vigilance (jaune, orange, rouge) affichée aussi sur les widgets Mini, Bandeau et Moyen |
| 16/11/2026 | Écran de détail : bandeau de vigilance (jaune, orange, rouge) avec les phénomènes concernés |
| 22/11/2026 | Heure de la dernière mise à jour affichée en petit sur tous les widgets et dans l'écran de détail ; une réponse d'erreur d'Open-Meteo n'efface plus les dernières prévisions |
| 23/11/2026 | Qualité de l'air (indice européen) : Horloge, Moyen et Grand en permanence, Carré si rien de plus urgent, Mini et Bandeau seulement si l'air est dégradé ; écran de détail avec polluants et évolution sur 24 h |
| 23/11/2026 | Écran de détail : qualité de l'air expliquée (conseil selon l'indice, 4 polluants en français avec leur niveau et leur origine) |
| 23/11/2026 | Qualité de l'air : niveau de chaque polluant = son indice européen (moyenne 24 h pour les particules), cohérent avec l'indice global |
| 23/11/2026 | Écran de détail : bloc qualité de l'air plié par défaut (une ligne), un toucher le déplie |
| 27/11/2026 | Risque de grisaille (mer de nuages) : mention « grisaille ? » sur le Grand widget et dans le détail ; humidité demandée à Open-Meteo ; copie de secours des règles en version 10 |
| 27/11/2026 | Écran de détail : repère « grisaille ? » dans la barre des jours et bandeau « Risque de grisaille » pour le jour concerné |
| 16/12/2026 | Vigilance de nouveau affichée : Home Assistant donne désormais le niveau en anglais (yellow, orange, red) |
| 16/12/2026 | Qualité de l'air masquée quand Open-Meteo renvoie des valeurs toutes à zéro (trou de données) au lieu d'un faux « Bon · 0 » |
| 01/01/2027 | Écran de détail : bandeau de vigilance plus coloré, l'orange se distingue mieux du jaune |
