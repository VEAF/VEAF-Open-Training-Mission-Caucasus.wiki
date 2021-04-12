# sommaire

* [récapitulatif](#recapitulatif)
* [paramétrage](#parametrage )
* [briefing](#briefing)
  * [SITAC](#SITAC)
  * [ATO](#ATO)
    * [Avions en CAS](avions-en-cas)
    * [Hélicos en CAS](helicos-en-cas)
  * [Réstrictions et limitations](mandatories--limitations)
  * [FREQ PLAN](#freq-plan)
  * [WHAT IF](#what-if)

# recapitulatif

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
| C502 | Escorte / CAS | 1 à 4 Strike + 1 à 4 Helicoptères | xxx | oo | 1h 30 min

![image](https://user-images.githubusercontent.com/10455897/114435356-5c567f80-9bc4-11eb-9249-e5e2f109a118.png)

# parametrage (mission maker)

Copier / coller dans le chat de DCS ligne par ligne : 

Avant de décoller
```
/alias U37TEJ78702220 -infantry, armor 0, defense 0, multiplier 3, side red
/alias U37TEJ81432718 -infantry, defense 0, multiplier 3, side red
/alias U37TEJ84873017 -infantry, defense 0, multiplier 3, side red
/alias U37TEJ87673163 -infantry, defense 1, armor 2, multiplier 2, side red
/alias U37TEJ90003260 -armor, defense 1, side red
/alias U37TEJ90003260 -infantry, side red
/alias U37TEJ74911126 -convoy, side blue, armor 0, defense 0, dest FARP KRASNAYA EJ93
```

Aides possibles (pour training):
```
/alias U37TEJ78702220 -smoke, color red
/alias U37TEJ81432718 -smoke, color red
/alias U37TEJ84873017 -smoke, color red
/alias U37TEJ87673163 -smoke, color red
/alias U37TEJ90003260 -smoke, color red
```

# briefing

## SITAC

Un convoi de logistique (NEPTUNE) au départ de [Sochi](Sochi) doit approvisionner le [FARP KRASNAYA EJ93](FARP-Krasnaya). 
Les troupes au sol ne sont pas disponibles pour escorter ce convoi, et les éclaireurs ont repéré plusieurs groupes le long de la route.

Vous devez escorter NEPTUNE de [Sochi](Sochi) jusqu'au [FARP KRASNAYA EJ93](FARP-Krasnaya).
NEPTUNE sera en attente de vos ordres pour arrêter / continuer (via F10 / Combined Arms).

![502 SITAC](https://user-images.githubusercontent.com/10455897/114431000-4c886c80-9bbf-11eb-898d-80712de7466f.png)

| Waypoint | Coordonnées | Menaces | Description |
|----|----------------|--|--|
| W1 | U37TEJ78702220 | Infanterie | Entre 2 hameaux, sur une colline côté Ouest de la rivière |
| W2 | U37TEJ81432718 | Infanterie, Blindés légers | à l'entrée des Gorges |
| W3 | U37TEJ84873017 | Infanterie, Blindés légers | Premier pont |
| W4 | U37TEJ87673163 | Infanterie, Blindés lourds, Manpads | Deuxième pont |
| W5 | U37TEJ90003260 | Infanterie, Blindés lourds, Manpads | Avant l'entrée de la dernière forêt avant le FARP |

## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| PAC01 | ARCHER | CAS (1 à 4 A-10C II)
| PAC01 | BLADE  | EVASAN (1 à 4 UH-1H )

## MISSION FLOW

- T1 : Scramble pour les flights + démarrage NEPTUNE
- T2 : Recherche de cible et nettoyage des checkpoints (W1 à W5)
- T3 : Posé des hélicos sur [FARP Krasnaya](FARP Krasnaya) et RTB à [Sochi](Sochi) pour les avions
- T4 : Fin de mission

## TARGET & OBJECTIVES

Escorter le convoi logistique NEPTUNE en lui ouvrant la route (en libérant tous les points W1 à W5, voir [SITAC](#SITAC)

### AVIONS EN CAS

** à compléter **

### HELICOS EN CAS

** à compléter **

## MANDATORIES & LIMITATIONS

Aéroports ouvert : 
- [Sochi](Sochi)

FARP ouvert : 
- [KRASNAYA EJ93](FARP-Krasnaya)

## FREQ PLAN

|NOM FLIGHT|FREQ|
|--|--|
|ARCHER | V002  
|BLADE | V10
|Commune | F31

## WHAT IF 

Echec de mission si : 
- Le convoi NEPTUNE n'atteint pas le [FARP KRASNAYA EJ93](FARP-Krasnaya)
- 2h00 aprés le debut de mission si NEPTUNE n'a pas atteint [FARP KRASNAYA EJ93](FARP-Krasnaya)
