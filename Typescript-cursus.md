Welcome to the Stage wiki!

# Verschillen javascript & typescript
> 06-02-2024

Ik heb even een kleine onderzoek gedaan naar wat de verschillen zijn tussen javascript en typescript. Ik heb hier een lijst met voorbeelden van hoe je code definieert in beide gevallen:

## Static typing

Javascript:
```javascript
let num = 10;
```

Typescript:
```typescript
let num: number = 10;
```

## Type Annotations

Javascript:
```javascript
function greet(name) {
    return "Hello, " + name;
}
```

Typescript:
```typescript
function greet(name: string): string {
    return "Hello, " + name;
}
```

## Interfaces and Classes

Javascript:
```javascript
let shape = {
    area() {
        throw new Error("Method 'area' must be implemented.");
    }
};

class Circle {
    constructor(radius) {
        this.radius = radius;
    }

    area() {
        return Math.PI * this.radius ** 2;
    }
}
```

Typescript:
```typescript
interface Shape {
    area(): number;
}

class Circle implements Shape {
    radius: number;

    constructor(radius: number) {
        this.radius = radius;
    }

    area(): number {
        return Math.PI * this.radius ** 2;
    }
}
```

## Enums

Javascript:
```javascript
const Color = {
    Red: 0,
    Green: 1,
    Blue: 2
};

let myColor = Color.Green;
console.log(myColor); // Output: 1
```

Typescript:
```typescript
enum Color {
    Red,
    Green,
    Blue
}

let myColor: Color = Color.Green;
console.log(myColor); // Output: 1
```

## Access Modifiers

Javascript:
```javascript

function Car(speed) {
    let _speed = speed;

    this.accelerate = function() {
        _speed += 10;
    };
}

```

Typescript:
```typescript
class Car {
    private speed: number;

    constructor(speed: number) {
        this.speed = speed;
    }

    accelerate() {
        this.speed += 10;
    }
}
```

# Typescript cursus 
> 05-02-2024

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

## Resistor colour trio
> 06-02-2024

Voor deze opdracht heb ik weer code mee kunnen nemen van de opdracht. Maar nu moest ik ook gebruik maken van math.pow die ervoor zorgt dat je in machten kan berekenen. dit gebruik ik om zo op de nullen achter de basis getal te zetten. waarna ik met if else statements ervoor zorg dat ik de juiste uitput krijg van de "ohms". Ik leg in de code duidelijk uit met behulp van comments wat wat doet en hoe het werkt met voorbeelden:

```typescript

const COLORS = ["black", "brown", "red", "orange", "yellow", "green", "blue", "violet", "grey", "white"]
//array with all the colors

const colorCode = (color: string): number => COLORS.indexOf(color)
//variable that gives all the colors in the array a number

export function decodedResistorValue([color1, color2, color3]: string[]) {
  //add 3 variables in the parameters for the 3 different colors that we are going to need.
  
  const mainValue = colorCode(color1) * 10 + colorCode(color2);
    const zeros = Math.pow(10, colorCode(color3)); // Calculate the number of zeros
  //Math.pow static method returns value of a base raised in value
  // example: Math.pow(10, 3) = 10 * 10 * 10

    let value = mainValue * zeros;
  //example: 31 * 10000 = 310000
    let unit = "ohms";
  //define ohms
  
    if (value >= 1000000000) {
        value /= 1000000000;
        unit = "gigaohms";
  //if the value is the same or higher than 1000000000 we divide by 1000000000 so that you get 31 instead of 31000000000 gigaohms
      
    } else if (value >= 1000000) {
        value /= 1000000;
        unit = "megaohms";
  //we use the same check here    
    } else if (value >= 1000) {
        value /= 1000;
        unit = "kiloohms";
  //we use the same check here   
    } else {
        unit = "ohms";
  //if the value is under a 1000 we just use ohms
    }

    return `${value} ${unit}`;
  
}
```
 
<img width="724" alt="image" src="https://github.com/modous/Stage/assets/34092733/215146c7-e59e-434e-9632-2e74a8b26672">


## Leap

Voor de opdracht om het schrikkeljaar te berekenen heb ik gebruik gemaakt van een if else statement. Ik gebruik % om de restwaarde na verdeling te berekenen. Als dit getal 0 is en het jaargetal gedeeld door 100 wordt gedaan en erna niet 0 terug geeft dan is het een schrikkeljaar. Ook moet er rekening worden gehouden dat als het jaargetal gedeeld door 400 gedaan wordt en het getal 0 terug geeft dan krijg je true terug. Het is even een breinbreker maak wel te doen.

Hier onder mijn uitgewerkte code die op alle tests slaagd:

<img width="1418" alt="image" src="https://github.com/modous/Stage/assets/34092733/c3865aaa-644b-43f9-88c8-4f1a8e144920">
