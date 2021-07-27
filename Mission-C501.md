# recapitulatif

|Numero|Type|Nombre d’aéronefs |menace|difficulté|durée estimée
|--|--|--|--|--|--|
| C501 | Interdiction / Extraction | 1 à 2 Strike + 1 à 2 Helicoptères | xxx | oo | 1h 15 min


# parametrage 

Copier / coller dans le chat de DCS ligne par ligne : 

Avant de décoller
```
/alias U38TLM1300041700 -longsmoke, repeat 10, color blue
/alias U38TLM1301041710 -infantry, side blue, size 5
/alias U38TLM2040053930 -convoy, side red, size 7, defense 2, dest kursairme
/alias U38TLM2738549911 -convoy, side red, size 5, defense 1, dest kursairme
```

# briefing

## SITAC

Les troupes de ULYSSE42 ont été touchées par des tirs d'artillerie ennemie et se sont repliés sur la zone d'EVAC de Kur Sairme (N41°54'18" E042°44'43" // 38T LM 13000 41700)
Deux convois de véhicules contenant des menaces sol/air sont en progression à moins de 25min de leur position. Faites vite !

Vous devez interdire la zone et permettre l'extraction des troupes puis les amener au MASH le plus proche (Kutaisi Air Base).

Vous avez au maximum 2h pour cette mission sinon les troupes seront considérées comme DCD.

![501 SITAC](https://user-images.githubusercontent.com/9772437/114318464-5baee200-9b0d-11eb-93d7-c41003734a3a.png)


## ATO

|PACKAGE|NOM FLIGHT|MISSION|
|--|--|--|
| PAC01 | PERSEE-1 | Interdiction (1 à 2 avions )
| PAC01 | PENELOPE-1 | EVASAN (1 à 2 helicos )

## MISSION FLOW

- T1 : Scramble sur les mission pour tous
- T2 : Chargement de Ulysse 42 (5 min au sol obligatoires)
- T3 : Evacuation vers le MASH de KUTASI AB.
- T4 : Fin de mission

## TARGET & OBJECTIVES

![SITAC 501](https://user-images.githubusercontent.com/9772437/114317294-a62d6000-9b07-11eb-9cda-7143070a9fdb.png)

### AVIONS EN STRIKE : 

- Vous devez interdire le village  et engager tout groupe de déplaçant vers le sud sur l'axe 18.
- Le village de Kur Sairme doit être protégé jusqu'à l'extraction par PENELOPE-1.

- Optionnel : search & destroy des deux convois. 


### HELICOS EN EVASAN

![501 TARGET EVAC](https://user-images.githubusercontent.com/9772437/114319045-104a0300-9b10-11eb-85b7-387aa6729d52.png)

- ETAPE 1 : Vous devez extraire les troupes de ULYSSE 42 sur Kur Sairme (fumée bleue possible s'ils ne sont pas trop bléssés)
- ETAPE 2 : Puis vous devez les amenez en urgence sur le MASH de Kutasi Air Base (477 Khz)

## MANDATORIES & LIMITATIONS

Aéroports ouvert : 
- Batumi 

FARP ouvert : 
- Casimir

HELICOS : Pour extraire les troupes, vous devez rester au moins 3 min au sol à côté du groupe (le groupe ne disparaitra pas mais vous pouvez les compter comme embarqués)

TOUS : 1 seul appareil par participant.

## FREQ PLAN

|NOM FLIGHT|FREQ|
|--|--|
|PENELOPE-1 | V5  
|PERSEE-1 | V6 
|Commune | FM 51

## WHAT IF 

Echec de mission si : 
- tous les hélicos sont détruits
- les helicos ne peuvent pas se poser au moins 3 min sur la zone EVAC
- 2h00 aprés le debut de mission, les blessés sont considérés comme morts.

