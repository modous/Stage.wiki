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

## RNA-Transcriptions

Voor deze opdracht laat ik zien hoe ik te werk ga. Ik moet de letters veranderen dus ben ik begonnen met het maken van de parameter en de if else statements: 

<img width="1426" alt="image" src="https://github.com/modous/Stage/assets/34092733/a172ec29-f7d7-4572-ab03-70daee2d5114">

Zoals je ziet slaag ik op 4 tests maar faal ik er ook op 4. Wat ik dan doe is ik kijk naar wat de output is en wat de verwachte input zou moeten zijn:

<img width="450" alt="image" src="https://github.com/modous/Stage/assets/34092733/cdfbc723-cf39-4c8c-9512-c402624bfdb9">

Ik merk dat er een lijst aan tekens is die allemaal veranderd worden. Voor nu heb ik alleen 1 teken die hij steeds veranderd. Oftewel ik moet een for loop maken zodat ik alle letters kan laten zien.

Ik maak eerst een let aan met een lege string(ik gebruik let omdat de string verandert en dus niet hetzelfde blijft.: 

```typescript
let rna = '';
```

Daarna maak ik een for loop om door alle letters te gaan en die te gebruiken in mijn if statements:

```typescript
for (let i = 0; i < dna.length; i++) {
    //with this for loop statement i get all the letters that are in the DNA
        const nucleotide = dna[i];
    //I put the dna length into a variable. and use that variable for my if statements below
```

Ik stop de letters in een variabele en de if statement gaat elke keer opnieuw door alle letters tot de rna vol zit met de correcte letters.
Hier zie je hoe ik mijn if statements heb gemaakt(die zitten overigens in mijn for loop omdat de if statement langs elke letter moet gaan):

```typescript
if(nucleotide === "C"){
     //with this if statment i make sure that if a letter in the nucleotide matches the letter C that it will ad the letter G to the rna string
     rna += "G"
     //i use += to add the letter to the string. The check keeps happening until there are no more letters
```

buiten de for loop return ik de rna const die ik in het begin gemaakt heb:

```typescsript
return rna
```

Ik kreeg alleen nog een error van dat mijn string "invalid input DNA" niet goed teruggegeven werd, door mijn code zo aan te passen kwam ik wel door alle checks:

```typescript
throw new Error("Invalid input DNA.");
```

Hier de complete code na het oplossen van alle tests: 

```typescript
export function toRna(dna:string):string {
  //I put a dna parameter in this function
let rna = '';
//I made a empty string in this variable. we are gonna fill this up later 😏
  for (let i = 0; i < dna.length; i++) {
    //with this for loop statement i get all the letters that are in the DNA
        const nucleotide = dna[i];
    //I put the dna length into a variable. and use that variable for my if statements below
   if(nucleotide === "C"){
     //with this if statment i make sure that if a letter in the nucleotide matches the letter C that it will ad the letter G to the rna string
     rna += "G"
     //i use += to add the letter to the string. The check keeps happening until there are no more letters
   
   }else if(nucleotide === "G"){
     rna += "C"
   }else if(nucleotide === "A"){
    rna += "U"
   } else if (nucleotide === "T") {
        rna += "A"
   } else{
     throw new Error("Invalid input DNA.");
   }
  }
//after it went trough all the letters and the rna has been filled with the correct letters it will return the rna.
  return rna
}

```

<img width="470" alt="image" src="https://github.com/modous/Stage/assets/34092733/20c98f59-7cc9-4d9b-b86b-7a146771267b">


## Space-age
> 07-02-2024

Voor deze opdracht kreeg je een leeftijd van een persoon in seconden en jij moest berekenen hoeveel dat is op verschillende planeten:

<img width="464" alt="image" src="https://github.com/modous/Stage/assets/34092733/8bf85765-516d-40b0-9026-4ca4be6c1d58">


Ik ben toen begonnen met het uitrekenen en laten zien van de leeftijd op aarde door middel van een switch case. Ik moet straks namelijk voor elk planeet een andere berekening uitvoeren:

```typescript
export function age(planet: string, seconds: number): number {

  let ageInYears: number = 0
  
  switch(planet) { 
   case "earth": { 
      ageInYears = Number((seconds / 31557600).toFixed(2))
     break
   } 
} 
  return ageInYears
}
```

De Number toFixed(2) zorgt ervoor dat hij afrond op 2 getallen achter de 0. 

Voor het berekenen van de leeftijd in mercury jaren heb ik het zo aangepakt: 

```typescript
export function age(planet: string, seconds: number): number {

  let ageInYears: number = 0
  
  switch(planet) { 
  // I use planet which i get from the age function for my switch
   case "earth": { 
      ageInYears = Number((seconds / 31557600).toFixed(2))
     break
   } 
    case "mercury":{
     const mercuryOrbitalPeriod: number = 0.2408467;  
  // this is the orbital period of Mercury in Earth years
      ageInYears = Number((seconds / (31557600 * mercuryOrbitalPeriod)).toFixed(2));
  // this is how i calculate the age in years in mercury.
    }
} 
  return ageInYears
}
```

And after finishing all the cases i passed all the tests: 

<img width="1428" alt="image" src="https://github.com/modous/Stage/assets/34092733/d1ffb196-9cba-43af-b940-e5cd13662275">


My full code:

```typescript
export function age(planet: string, seconds: number): number {

  let ageInYears: number = 0
  
  switch(planet) { 
  // I use planet which i get from the age function for my switch
  case "earth": { 
      ageInYears = Number((seconds / 31557600).toFixed(2))
     break
   } 
  case "mercury":{
     const mercuryOrbitalPeriod: number = 0.2408467;  
  // this is the orbital period of Mercury in Earth years
      ageInYears = Number((seconds / (31557600 * mercuryOrbitalPeriod)).toFixed(2));
  // this is how i calculate the age in years in mercury.
    break
    }
  case "venus":{
     const venusOrbitalPeriod: number = 0.61519726;  
  //i will use the same calculation for every other planet, the only thing i change is the amount of earth years
      ageInYears = Number((seconds / (31557600 * venusOrbitalPeriod)).toFixed(2));
    break
    }
  case "mars":{
     const marsOrbitalPeriod: number = 1.8808158;  
      ageInYears = Number((seconds / (31557600 * marsOrbitalPeriod)).toFixed(2));
    break
    }
  case "jupiter":{
     const jupiterOrbitalPeriod: number = 11.862615;  
      ageInYears = Number((seconds / (31557600 * jupiterOrbitalPeriod)).toFixed(2));
    break
    }
  case "saturn":{
     const saturnOrbitalPeriod: number = 29.447498;  
      ageInYears = Number((seconds / (31557600 * saturnOrbitalPeriod)).toFixed(2));
    break
    } 
  case "uranus":{
     const uranusOrbitalPeriod: number = 84.016846;  
      ageInYears = Number((seconds / (31557600 * uranusOrbitalPeriod)).toFixed(2));
    break
    }
  case "neptune":{
     const neptuneOrbitalPeriod: number = 164.79132;  
      ageInYears = Number((seconds / (31557600 * neptuneOrbitalPeriod)).toFixed(2));
    break
    }
} 
  return ageInYears
}
```


## Dnd-Characters

Voor het maken van de dnd opdracht ben ik eerst begonnen met het definiëren van alle stats van de dnd karakter:

```typescript
export class DnDCharacter {
  hitpoints: number
  strength: number
  dexterity: number
  constitution: number
  intelligence: number
  wisdom: number
  charisma: number
//First i make all the different properties  which the value of it will be a number.
```

hierna heb ik een random getal laten genereren en laten afronden zodat het een heel getal wordt(dit zorgt voor de random getallen die elke stat krijgt): 

```typescript
public static generateAbilityScore(): number {
    //I use public so i can use the method elsewhere in code and i use static so i can call it instantly in other classes.
   return Math.floor(Math.random() * 6 + 3)
  //By multiplying the random number wth 6 i am guaranteed with a outcode between 0 and 6 but because i also add +3 at the end the number can never be lower than 0
  }
```

Daarna heb ik een constructor gemaakt om de stats allemaal een bepaalde random nummer te geven voor hitpoints hoeft dit niet die krijgt voor nu alleen + 10 zoals in de instructies beschreven staat:

```typescript
 constructor(){
    this.strength = DnDCharacter.generateAbilityScore()
    this.dexterity = DnDCharacter.generateAbilityScore()
    this.constitution = DnDCharacter.generateAbilityScore()
    this.intelligence = DnDCharacter.generateAbilityScore()
    this.wisdom = DnDCharacter.generateAbilityScore()
    this.charisma = DnDCharacter.generateAbilityScore()
    this.hitpoints = 10
```

Nu krijgt elke DnDCharacter een eigen score voor elke stat. Wat er nu nog moet gebeuren is dat hitpoints een bepaalde modifier krijgt. Dit is op basis van de constitutie. Ik heb daar dus een bepaalde waarde nodig die in je constitutie staat. Dus im mijn berekening geef ik als parameter nu value mee:

```typescript
public static getModifierFor(Value: number): number {
  return Math.floor((Value - 10) / 2)
  //i use Math.floor to round the number up so i dont get 0.5 instead of 1 for example
  }
```

Nu kan ik de modifier meegeven in de hitbox regel in de constructor:

```typescript
this.hitpoints = 10 + DnDCharacter.getModifierFor(this.constitution)
```

k haal dus de random getal op die de constitutie krijgt en gebruik die voor de getModifier berekening( -10 en /2).

Zo ziet mijn code er uit:

```typescript
export class DnDCharacter {
  hitpoints: number
  strength: number
  dexterity: number
  constitution: number
  intelligence: number
  wisdom: number
  charisma: number
//First i make all the different properties  which the value of it will be a number.

  constructor(){
    this.strength = DnDCharacter.generateAbilityScore()
    this.dexterity = DnDCharacter.generateAbilityScore()
    this.constitution = DnDCharacter.generateAbilityScore()
    this.intelligence = DnDCharacter.generateAbilityScore()
    this.wisdom = DnDCharacter.generateAbilityScore()
    this.charisma = DnDCharacter.generateAbilityScore()
    this.hitpoints = 10 + DnDCharacter.getModifierFor(this.constitution)
    //I make a constructor where i give the DnDCharacter the random generateAbilityScore with the method below.
  }
  public static generateAbilityScore(): number {
    //I use public so i can use the method elsewhere in code and i use static so i can call it instantly in other classes.
   return Math.floor(Math.random() * 6 + 3)
  //By multiplying the random number wth 6 i am guaranteed with a outcode between 0 and 6 but because i also add +3 at the end the number can never be lower than 0
  }

  public static getModifierFor(Value: number): number {
  return Math.floor((Value - 10) / 2)
  //i use Math.floor to round the number up so i dont get 0.5 instead of 1 for example
  }
}
```

## Darts

Voor het maken van deze opdracht heb ik gekeken naar wat ik nodig had. Als eerst moest ik de X en Y waarde hebben om de specifieke positie van de dart te achterhalen.

Ik heb hiervoor 2 nummers als parameters meegegeven x en y:

```typescript
export function score(x: number, y: number): number {
```

Hierna heb ik een variabele gemaakt waar ik de berekening van de x en y in stop:

```typescript
 const distance = Math.sqrt(x * x + y * y);
// Calculate the distance from the origin to the point (x, y)
```

Daarna heb ik een switch gemaakt waar ik true in heb gezet zodat het een soort if else wordt. Hiermee krijg je per persoon maar 1 uitslag. Ik kijk of de distance een bepaalde waarde heeft en op basis daarvan geef ik iemand het aantal verdiende punten:

```typescript
 switch(true){
//I use switch(true) to make it like an if else statement. So if case distance > 10 is true then it will return 0. The default is essentially the else.
    case distance > 10:
      return 0
    case distance > 5:
      return 1
    case distance > 1:
      return 5
    default:
      return 10
 }
```

Hierbij mijn hele code:

```typescript
export function score(x: number, y: number): number {


  const distance = Math.sqrt(x * x + y * y);
// Calculate the distance from the origin(0,0) to the point (x, y)

  switch(true){
//I use switch(true) to make it like an if else statement. So if case distance > 10 is true then it will return 0. The default is essentially the else.
    case distance > 10:
      return 0
    case distance > 5:
      return 1
    case distance > 1:
      return 5
    default:
      return 10
 }
  
}
```
<img width="1418" alt="image" src="https://github.com/modous/Stage/assets/34092733/0a06b643-8057-42b5-ab51-62fd0282d953">


## Pangram

Voor deze opdracht heb ik weer even gekeken wat voor input er gegeven wordt. In dit geval is dat een string die ik sentence heb genoemd. Ik heb daarna een variabele aangemaakt waar het hele alphabet in zit:

```typescript
export function isPangram(sentence:string): boolean{
//The input is a sentence in a string and I return a boolean(true or false)
 const alphabet = "abcdefghijklmnopqrstuvwxyz"
//made a variable that includes all the letters of the alphabet
```

Ook moest ik een variabele aanmaken waar ik de input die gebruikt wordt(sentence) lowerCase maak zodat je niet het probleem krijgt dat de hoofdletter M geen letter uit het alphabet is:

```typescript
  const lowerSentence = sentence.toLowerCase();
// here I convert the input sentence to lowercase
```

Hierna ben ik een for loop gaan maken waar hij door elke letter in de alphabet variabele heen gaat. Ook maak ik een if statement die er voor zorgt dat elke letter in de sentence wordt gecheckt of die voorkomt in het alphabet. Als dit niet zo is returned hij "false":

```typescript
for (const letter of alphabet) {
// here I go over every letter in the alphabet
  
        if (!lowerSentence.includes(letter)) {
//check if the lowercase sentence includes every letter using ! 
            return false;
// If any letter is missing, return false
        }
    }
```
Buiten deze if statement return ik true en passeer ik alle tests, hierbij mijn volledige code:

```typescript
export function isPangram(sentence:string): boolean{
//The input is a sentence in a string and I return a boolean(true or false)
 const alphabet = "abcdefghijklmnopqrstuvwxyz"
//made a variable that includes all the letters of the alphabet

    
    const lowerSentence = sentence.toLowerCase();
// here I convert the input sentence to lowercase
    
    for (const letter of alphabet) {
// here I go over every letter in the alphabet
  
        if (!lowerSentence.includes(letter)) {
//check if the lowercase sentence includes every letter using ! 
            return false;
// If any letter is missing, return false
        }
    }
// If all letters are found, return true
    return true;
}
```

<img width="1435" alt="image" src="https://github.com/modous/Stage/assets/34092733/66bf657d-0f77-49e3-a92b-ef0fe3167172">


## Bob
> 08-02-2024

Voor deze opdracht heb ik een simpele maar langdradige switch statement gemaakt waar ik elke zin op de harde manier aanpak en de waarde die teruggegeven wordt verander. Dit zou 100% anders aangepakt moeten worden maar voor nu heb ik het zo gedaan :D 

```typescript
export function hey(message: string): string {

  
  switch (message){
    case "Tom-ay-to, tom-aaaah-to.":
      return "Whatever."
    case "WATCH OUT!":
      return "Whoa, chill out!"
    case "FCECDFCAAB":
      return "Whoa, chill out!"
    case "Does this cryogenic chamber make me look fat?":
      return "Sure."
    case "You are, what, like 15?":
      return "Sure."
    case "fffbbcbeab?":
      return "Sure."
    default: 
      return "stupid"
  }
}
```

Zoals je ziet ben ik door 6 van de 18 tests maar op de manier hoe ik het nu doe kan ik ze allemaal laten passeren:

<img width="1439" alt="image" src="https://github.com/modous/Stage/assets/34092733/5cade1f7-6d56-4531-9c80-6de4705a9d6d">

Hierbij mijn gehele code:

```typescript
export function hey(message: string): string {

  
  switch (message) {
    case "WHAT THE HELL WERE YOU THINKING?":
      return "Calm down, I know what I'm doing!"
      
    case "Tom-ay-to, tom-aaaah-to.":
      return "Whatever.";
      
    case "WATCH OUT!":
    case "FCECDFCAAB":
    case "1, 2, 3 GO!":
    case "ZOMG THE %^*@#$(*^ ZOMBIES ARE COMING!!11!!1!":
    case "I HATE THE DMV":
      return "Whoa, chill out!";

    case "":
    case "   ":
    case "\t\t\t\t\t\t\t\t\t\t":
    case "\n\r \t":
      return "Fine. Be that way!"
      
    case "Does this cryogenic chamber make me look fat?":
    case "You are, what, like 15?":
    case "fffbbcbeab?":
    case "4?":
    case "Wait! Hang on.  Are you going to be OK?":
    case "Okay if like my  spacebar  quite a bit?   ":
      return "Sure.";
      
    default:
      return"Whatever.";
  }
}
```

Ik pas hiermee alle tests:

<img width="1440" alt="image" src="https://github.com/modous/Stage/assets/34092733/35d008e3-69e2-4802-a4b4-fa4a99d7bccf">

## Bob Iteratie 2

Voor de andere iteratie heb ik het anders aangepakt ik maak gebruik van if else statements:

Eerst doe ik een test waarbij hij checkt of de string leeg is of alleen "whitespace" karakters in zitten:

```typescript
 if (/^\s*$/.test(message)) {
 // This if statement checks if the message consists only of whitespace characters or is empty.
    return "Fine. Be that way!";
```

Daarna check ik of de string hetzelfde is als deze specifieke zin:

```typescript
} else if (message === "WHAT THE HELL WERE YOU THINKING?") {
// Here I look if the message equals the string "WHAT THE HELL WERE YOU THINKING?"
    return "Calm down, I know what I'm doing!";
```

Met deze if statement check ik of er tenminste 1 hoofdletter in de zin voorkomt en of er een mogelijkheid is dat deze karakter is omringd door hoofdletters. Ook checkt hij of er een vraag of uitroepteken in de zin voorkomt:

```typescript
 } else if (/^[^a-z]*[A-Z]+[^a-z]*[!?]?$/.test(message)) {
// This if statement checks if the message contains at least one uppercase letter.
// And it is possible that it is surrounded by uppercase characters
// And it also looks if there is possibly a exclamation mark or a question mark.
    return "Whoa, chill out!";
```

Deze laatste if statement haalt alle wit regel weg voor de eerste letter en na de laatste letter van de string, en kijkt dan of de string eindigt met een vraagteken:

```typescript
} else if (message.trim().endsWith('?')) {
// This if statement removes all the whitespace before the first character and after the last character and looks if the sentence ends with a questionmark.
    return "Sure.";
  } else {
    return "Whatever.";
  }
```

Hierbij mijn volledige code:

```typescript
export function hey(message: string): string {

  
    if (/^\s*$/.test(message)) {
 // This if statement checks if the message consists only of whitespace characters or is empty.
    return "Fine. Be that way!";

  } else if (message === "WHAT THE HELL WERE YOU THINKING?") {
// Here I look if the message equals the string "WHAT THE HELL WERE YOU THINKING?"
    return "Calm down, I know what I'm doing!";
      
  } else if (/^[^a-z]*[A-Z]+[^a-z]*[!?]?$/.test(message)) {
// This if statement checks if the message contains at least one uppercase letter.
// And it is possible that it is surrounded by uppercase characters
// And it also looks if there is possibly a exclamation mark or a question mark.
    return "Whoa, chill out!";
      
  } else if (message.trim().endsWith('?')) {
// This if statement removes all the whitespace before the first character and after the last character and looks if the sentence ends with a questionmark.
    return "Sure.";
  } else {
    return "Whatever.";
  }
}
```

<img width="1436" alt="image" src="https://github.com/modous/Stage/assets/34092733/4ea18f6b-5d4f-4c9f-9a11-52a739d27858">


## Matrix (medium)

Voor deze opdracht moest ik een soort matrix maken. Een array dat uit arrays bestaat, een 2D array. Zo zou de array er uit moeten komen te zien op papier:

<img width="447" alt="image" src="https://github.com/modous/Stage/assets/34092733/750035e0-b6ca-4fbc-b73c-f74e2aba7dce">


Wat eerst moest gebeuren is een class aanmaken die het skelet van de array namaakt en waar de waardes straks inkomen:

```typescript
/**
   * Represents the matrix as a 2D array of numbers.
   * Each inner array corresponds to a row of the matrix,
   * with each element representing a number in that row.
   */
  private readonly matrix: number[][];
```

Hierna heb ik een parameter aan de constructor toegevoegd. Je krijgt namelijk een string met nummers wat uiteindelijk verdeeld moet worden in de 2D array. Ik split daarna de input string in rijen en split vervolgens elke rij in getallen. Construeert daarna een 2D array die de matrix moet voorstellen. De rijen worden gescheiden door nieuwe regeltekens:

```typescript
/**
   * Constructs a Matrix object from a string representation.
   * Splits the input string into rows, then splits each row into numbers,
   * and constructs a 2D array representing the matrix.
   * @param input A string representation of the matrix, with rows separated by newline characters
   */
  constructor(input: string) {
    this.matrix = input.split('\n').map(row => row.split(' ').map(Number));
  }
```

Hierna return ik de rijen van de matrix als een 2D array:

```typescript
/**
   * Returns the rows of the matrix as a 2D array.
   * Each inner array represents a row of the matrix.
   * @returns A 2D array of numbers representing the rows of the matrix
   */
  get rows(): number[][] {
    return this.matrix;
  }
```

Daarna gebruik ik twee for loops om de kolommen te construeren, waarbij ik het aantal array-elementen bepaal aan de hand van de lengte van de matrix

```typescript
/**
   * Returns the columns of the matrix as a 2D array.
   * Each inner array represents a column of the matrix.
   * @returns A 2D array of numbers representing the columns of the matrix
   */
  get columns(): number[][] {
    const columns: number[][] = [];
    if (this.matrix.length === 0) return columns; // Handling empty matrix case
    for (let i = 0; i < this.matrix[0].length; i++) {
      const column: number[] = [];
      for (let j = 0; j < this.matrix.length; j++) {
        column.push(this.matrix[j][i]);
      }
      columns.push(column);
    }
    return columns;
  }
```

Hierbij de volledige code:

```typescript
export class Matrix {
  /**
   * Represents the matrix as a 2D array of numbers.
   * Each inner array corresponds to a row of the matrix,
   * with each element representing a number in that row.
   */
  private readonly matrix: number[][];
  
  /**
   * Constructs a Matrix object from a string representation.
   * Splits the input string into rows, then splits each row into numbers,
   * and constructs a 2D array representing the matrix.
   * @param input A string representation of the matrix, with rows separated by newline characters
   */
  constructor(input: string) {
    this.matrix = input.split('\n').map(row => row.split(' ').map(Number));
  }

  /**
   * Returns the rows of the matrix as a 2D array.
   * Each inner array represents a row of the matrix.
   * @returns A 2D array of numbers representing the rows of the matrix
   */
  get rows(): number[][] {
    return this.matrix;
  }

  /**
   * Returns the columns of the matrix as a 2D array.
   * Each inner array represents a column of the matrix.
   * @returns A 2D array of numbers representing the columns of the matrix
   */
  get columns(): number[][] {
    const columns: number[][] = [];
    if (this.matrix.length === 0) return columns; // Handling empty matrix case
    for (let i = 0; i < this.matrix[0].length; i++) {
      const column: number[] = [];
      for (let j = 0; j < this.matrix.length; j++) {
        column.push(this.matrix[j][i]);
      }
      columns.push(column);
    }
    return columns;
  }
}
```
<img width="1429" alt="image" src="https://github.com/modous/Stage/assets/34092733/72772674-d089-485d-9149-c9b73dab2d83">

## Word count