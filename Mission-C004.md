# recapitulatif

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
C002|Strike sur ponts et FOB 	|STRIKE |	1 à 4| 	xxx |	oo 	|1h00


# parametrage 

Copier / coller dans le chat de DCS : 

Avant le début de la mission :
```
/alias U38TMN2703021480 -infantry, side red, size 10, defense 2, spacing 0.5, armor 1
/alias U38TMN2529820390 -infantry, side red, size 10, defense 2, spacing 0.5, armor 1
/alias U38TMN1520028060 -armor, side red, size 5, defense 5
/alias U38TMN1512028000 -transport, side red, size 5, defense 0, spacing 0.5
/alias U38TMN1845038290 -transport, side red, defense 4
/alias U38TMN2703021480 -transport, side red, dest U38TMN1644527965, patrol, size 7, defense 2
/alias U38TMN1845038290 -transport, side red, dest U38TMN2529820390, patrol, size 10, spacing 0.5
```



# briefing

## SITAC

Sur les derniers jours les forces ennemies viennent de déployer un nombre important de véhicules proche de la zone buffer.
La recce annonce des patrouilles équipées de AAA et menaces IR sur les axes principaux. 
Plusieurs incursions légères on eu lieu hier. Nous pensons qu'il s'agit juste d'un test avant une opération plus importante.
Il va falloir faire vite pour eviter un assaut ennemi.

Vous devez ralentir leur capacité de déploiement de notre côté du buffer en détruisant 2 ponts et neutralisant leur FOB.

/!\ ATTENTION : la zone est civile ! vérifiez bien vos cibles. 


![C004 SITAC](https://user-images.githubusercontent.com/9772437/115156473-b94eab80-a084-11eb-85cd-614b47927d37.png)



## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| 004-01 | ARCHER-1 | Strike (1 à 2 appareils)
| 004-01 | ARCHER-2 | Strike (1 à 2 appareils)



## MISSION FLOW

- T1 : Départ
- T2 : STRIKE sur les ponts 
- T3 : STRIKE sur les batiments de la FOB 
- T4 (T1+1h00) : RTB

Objectif facultatifs :
- neutraliser les troupes ennemies dans la zone.


## TARGET & OBJECTIVES


|MOA ZONE|DMPI|Valeur|coordonnées|alt (ft)|
|--|--|--|--|--|
|BUFFER-04|Pont routier 004-01 |Fort|N42°37.885 E044°05.430 // 38T MN25425 20280|6574
|BUFFER-04|Pont routier 004-02 |Fort|N42°38.536 E044°06.600 // 38T MN27036 21474|6628
|MOA M-04|HQ 004-03|Fort|N42°42.103 E043°57.780 // 38T MN15065 28210|6110
|MOA M-04|Depot 004-04 |Faible|N42°41.960 E043°57.875 // 38T MN15155 27978|5986
|MOA M-04|Depot 004-05 |Faible|N42°41.977 E043°57.846 // 38T MN15196 27947|6003


![C004 TARGET01](https://user-images.githubusercontent.com/9772437/115155552-d4b7b780-a080-11eb-8408-fceeb446bbab.png)
![C004 TARGET02](https://user-images.githubusercontent.com/9772437/115958439-d9a8bb00-a507-11eb-8f13-f5cebf0f7420.png)



Probabilité des défenses S/A : 
- Presence AAA :  Trés forte
- Présence de SAM IR : forte
- Présence de SAM SHORAD : faible



## MANDATORIES & LIMITATIONS

Armement : 
- Aucune restriction

Aéroports ouverts : 
- Aucune restriction

Nombre d'appareils : 
- 1 seul appareil par participant.



## FREQ PLAN

|NOM IDM|FREQ|
|--|--|
|ARCHER-1| V8 
|ARCHER-2| V9
|DIVERT | à determiner


## WHAT IF 

échec de mission :
- Vous mettez plus de 1h00 entre le passage cockpit et la neutralisation des MOA.
- Vous perdez tous les appareils.
- Vous touchez de bâtiments différents de ceux du brief (civils).

Neutralisation des MOA  : 
- plus de 50% des objectifs d'un MOA sont detruits.

