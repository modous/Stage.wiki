Welcome to the Stage wiki!

# Kick-off
> 25-09-2023 · `Mohamed

Vandaag op de eerste dag van mijn stage heb ik eerst kennis gemaakt met Carianne van Zoest die mij en de andere stagiares een korte beschrijving gaf over Move en hoe het bedrijfsstructuur in elkaar zat. Hierna hebben een rondleiding gekregen van het gebouw waarna we onszelf aan iedereen hebben voorgesteld. Ook werden wij tijdens de rondleiding voorgesteld aan onze buddy's en kregen we ook te zien wat onze werkplek zou zijn de aankomende periode. Iedereen kreeg ook een tas met merch en een laptop met een muis en toetsenbord. 

Ik heb een half uur de tijd gekregen om mijn applicaties te installeren die ik nodig zou gaan moeten hebben en ging daarna met mijn buddy in gesprek die vertelde wat ik vandaag kon gaan doen en wat er voor me te wachten staat. Ik heb als eerst de taak gekregen om een typescript cursus te volgen, hierna kon ik aan de slag met een kleine opdracht die ik in nextJS moet gaan maken. Mijn buddy moest om aangenomen te worden bij Move deze opdracht ook maken 4 maanden geleden. 


# Typescript cursus 
> 25-09-2023 · `Mohamed

Ik heb deze link gekregen om te beginnen aan de typescript cursus: https://exercism.org/tracks/typescript
Ik heb geen tijdslimiet en kan hier ook gelijk mee aan de slag.

Ik heb vandaag deze opdrachten weten te kunnen voltooien:

## Hello world

De klassieke hello world opdracht waarbij ik hello world moet tonen in typescript:

<img width="510" alt="image" src="https://github.com/modous/Stage/assets/34092733/c29bbb7c-b250-43e3-856a-7764b5c14dae">


## Two Fer 

Voor de 2e opdracht werd het gelijk al stukken moeilijker: https://exercism.org/tracks/typescript/exercises/two-fer

<img width="1434" alt="image" src="https://github.com/modous/Stage/assets/34092733/c50b801e-644a-4439-bbc5-41e86351094e">

Voor deze opdracht moest je de parameter in de functie aanpassen naar (name:string) Hierna heb ik de "name" meegegeven in de if statement en return ik deze. Als er geen parameter of te wel een naam wordt meegegeven dan heb ik een else die een standaard zin returned. 

Ik heb voor deze opdracht 2 iteraties waarvan ze allebij werken alleen had ik extra code op de eerste iteratie naast mijn parameters: 

<img width="883" alt="image" src="https://github.com/modous/Stage/assets/34092733/133621f0-e27f-447b-b55e-7a5323a6b6d4">

## Resistor color

Voor deze opdracht moest ik een array met een lijst aan kleuren laten zien. Ook moest ik bij elke aparte kleur een cijfer meegeven. Dit deed ik zo:

<img width="1440" alt="image" src="https://github.com/modous/Stage/assets/34092733/78522671-d316-4a02-a5ee-9ac9296795e0">

Voor de array met kleuren laat ik een lijst aan kleuren zien in een string wat niet zo ingewikkeld was.

Voor de colorCode variabele gebruik ik color als een string in mijn parameter waarna ik van de COLORS query de nummer pak van elk object dat er in zit. Door de (color) parameter mee te geven pak geef ik dus elke kleur een bepaalde cijfer.

```typescript
export const colorCode = (color: string) => {

  return COLORS.indexOf(color)

}
```

## Resistor colour duo

Voor deze opdracht heb ik code meegenomen van de vorige opdracht en extra dingen toegevoegd. Hier kan je zien hoe ik de opdracht heb gemaakt:

<img width="1436" alt="image" src="https://github.com/modous/Stage/assets/34092733/c38c71bc-5ccc-4ea6-a6dc-f9f36b8bf583">

Zoals je ziet heb ik ook in comments uitgelegd wat ik precies doe en waarom. Ik maak een array van de parameters omdat ik 2 kleuren nodig heb. Als ik maar 1 kleur nodig zou hebben zou ik geen array hoeven te maken op lijn 6. Ik doe X10 om op het juiste cijfer te komen. 
