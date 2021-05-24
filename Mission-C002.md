# recapitulatif

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
C002| 	CAS |	2 à 3 |	xxx 	|oo 	|1h30


# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :
```
/alias U38TLM3120086100 -shell
/alias U38TLM3155087960 -shell
/alias U38TLM3167086723 -point C503-1
```

Avant le takeoff : 
```
/alias U38TLM3167086723 -transport, side red, size 5, defense 1, dest haristvala, patrol, spacing 0.5
/alias U38TLM3894597626 -transport, side red, size 7, defense 0, dest C503-1, patrol, spacing 0.5
/alias U38TLM3129085430 -infantry, side red, size 10, defense 0, spacing 0.5
/alias U38TLM3314088860 -zu23, side red, radius 1000
/alias U38TLM3342089320 -transport, side red, size 10, defense 0, spacing 0.5
```

Factultatif avant le takeoff (plus de defenses) : 
```
/alias U38TLM3314088860 -zu23, side red, radius 1000
/alias U38TLM3314088860 -zu23, side red, radius 1000
/alias U38TLM3129085430 -infantry, side red, size 10, defense 4, spacing 0.5
```


# briefing

## SITAC

Des forces hotiles tiennent la MOA de TSKIBULI. Ils viennent de recevoir un gros chargement de logistique par voix ferroviaire. 
Notre but est d'appuyer l'assaut des forces ami en neutralisant l’électricité dans la zone et détruisant les points de logistique.

![502 SITAC](https://user-images.githubusercontent.com/9772437/115033056-439ee000-9eca-11eb-8e38-382169588c01.png)


## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 502-01 | GREEN | Strike (2 à 4 appareils)


## MISSION FLOW

- T1 : Départ
- T2 : Strike simultané sur station nord et station sud
- T3 : Strike sur les 3 bâtiments de logistique de la Zone Gare.
- T4 : RTB

Objectif facultatifs :
- neutraliser les troupes ennemies dans le zone.
- neutraliser les convois entre les 2 lacs.

## TARGET & OBJECTIVES


|MOA ZONE|DMPI|Valeur|
|--|--|--|
|TSKIBULI|station nord |Fort|
|TSKIBULI|station sud |Fort|
|TSKIBULI|3 depots zone gare|Moyen|
|TSKIBULI|convois|Faible|


![502 Objectives](https://user-images.githubusercontent.com/9772437/115032804-04708f00-9eca-11eb-8a71-e2bc2770e616.png)

- SUD  - 42.17.650 / 042.57.475
- NORD - 42.22.675 / 043.02.190
- GARE - 38T LM 336 892

Temps 1 : Vous devez neutraliser station nord et station sud en simultané. 1min d’écart maximum

Temps 2 : vous devez détruire les bâtiments de la zone gare entouré en rouge. Attention, les autre bâtiments sont civils !

Probabilité des défenses S/A : 
- Presence AAA type ZU23 :  Trés forte
- Présence de manpadds : peu probable.



## MANDATORIES & LIMITATIONS

Armement : 
- Il est interdit d'utiliser un Radar Sol pour cette mission
- 1 seul TGP par flight au maximum (recommandé aucun TGP et ne faire que des attaques au visuel)

Aéroports ouverts : 
- Aucune restriction

Nombre d'appareils : 
- 1 seul appareil par participant.



## FREQ PLAN

|NOM FLIGHT|FREQ|
|--|--|
|GREEN | V8 
|DIVERT | à determiner


## WHAT IF 

- Vous perdez tous les appareils: échec de mission.
