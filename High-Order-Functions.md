## Abstractions
Code kan vaak compacter worden weergegeven:

let total = 0, count = 1;

while (count <= 10) {

  total += count;

  count += 1;

}

console.log(total);

\/ \/ \/

**console.log(sum(range(1, 10)));**

De compactere versie heeft minder kans op fouten. Dit noemen we een abstractie, abstracties laten details weg en geven ons de mogelijkheid om op een hoger abstracter niveau over problemen te praten zodat deze makkelijker te begrijpen zijn.

Tijdens het programmeren met je opletten of je niet op een te laag leven van abstractie zit.

## Higher-order Functions
Functies die opereren op andere functies door ze te gebruiken als argumenten of door er op terug te haken noemen we higher-order functions. 
Je kan bijvoorbeeld met een functie een nieuwe functie maken:

function greaterThan(n) {

  return m => m > n;

}

let greaterThan10 = greaterThan(10);

console.log(greaterThan10(11));

// → true


of een andere functie aanpassen:

function noisy(f) {

  return (...args) => {

    console.log("calling with", args);

    let result = f(...args);

    console.log("called with", args, ", returned", result);

    return result;

  };

}

noisy(Math.min)(3, 2, 1);

// → calling with [3, 2, 1]

// → called with [3, 2, 1] , returned 1




