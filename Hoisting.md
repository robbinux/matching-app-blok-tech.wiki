Hoisting in JavaScript betekend dat je variabelen en functies naar de top van de scope haalt zodat ze als eerste gelezen worden. Dit gebeurd niet letterlijk maar tijdens het lezen van je code (compiling) worden deze opgeslagen in de memory. Alle variablen die var gebruiken worden gelift naar de top van hun local scope of de global scope (als deze buiten een functie is gedefinieerd).

Let wel op. Alleen de declaratie van de variabele gaat omhoog in de scope. Niet de waarde:
```
console.log(myName);
// undefined
var myName = ‘Robbin’;
```

Een manier hoe je dit kan oplossen is als volgt:
```
var myName;
console.log(myName);
// Robbin
myName = ‘Robbin’;
```

Niet alleen de variabelen worden gehoist ook de functies.

Een voorbeeld:
```
function hey() {
console.log('hey ' + myName);
};
var myName;
hey();
myName = 'Robbin';
```

## Bronnen

Sandhu, S. (2020, 18 oktober). What is Hoisting in JavaScript? - JavaScript in Plain English. Medium. https://javascript.plainenglish.io/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript