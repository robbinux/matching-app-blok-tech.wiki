## Data sets
Met behulp van JavaScript kan kan je data weergeven en toevoegen aan de hand van een array.

Voorbeeld: 

let listOfNumbers = [2, 3, 5, 7, 11]; 

console.log(listOfNumbers[2]);

// → 5

console.log(listOfNumbers[0]);

// → 2

console.log(listOfNumbers[2 - 1]);

// → 3

## Properties
Met properties kan je bepaalde soort waardes ophalen uit een string. Bijna alle waardes in Js hebben properties. Uitzonderingen zijn `null` en `undefined`. Als je op die "waardes" een property opvraagt krijg je een error:

null.length;
// → TypeError: null has no properties

Hoe je properties wel kan gebruiken is bijvoorbeeld bij het opvragen van de kleur uit een string.

`value.color`
// pink

## Methods
Elke string heeft een `toUpperCase` property. Wanneer je deze called geeft hij een copy van de string die geconverteerd is naar hoofdletters (uppercase). Dit kan ook andersom met `toLowerCase`.

let doh = "Doh";
console.log(typeof doh.toUpperCase);
// → function
console.log(doh.toUpperCase());
// → DOH

Je kan een sequence als volgt aanpassen:

let sequence = [1, 2, 3];
sequence.push(4);
sequence.push(5);
console.log(sequence);
// → [1, 2, 3, 4, 5]
console.log(sequence.pop());
// → 5
console.log(sequence);
// → [1, 2, 3, 4]

## Objects
Met objects kan je meer waarde toevoegen aan een waarde door objecten te grouperen en deze op te slaan naar een key. Een object aanmaken gaat als volgt:

let day1 = {
  squirrel: false,
  events: ["work", "touched tree", "pizza", "running"]
};
console.log(day1.squirrel);
// → false
console.log(day1.wolf);
// → undefined
day1.wolf = false;
console.log(day1.wolf);
// → false

Op deze manier kan je dus hele profielen opbouwen.
