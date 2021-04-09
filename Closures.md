Een closure is een combinatie van een functie die samengebundeld is met referenties uit zijn omliggende omgeving (the lexical environment). Een closure geeft je toegang tot de scope van van de functie binnen een externe functie. In JavaScript worden closures gemaakt elke keer dat je een functie is aangemaakt.

Een voorbeeld:
```js
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
De reden dat deze code werkt in JavaScript komt door closures. `myFunc` is een referentie naar de instantie van de functie `displayName` die aangemaakt is bij het runnen van `makeFunc`. `displayName` houdt een referentie met zijn lexical environment (waarin de variabele `name` bestaat). Om deze reden blijft de variabele `name` nog steeds beschikbaar voor gebruik.

Een wat ander voorbeeld van hoe dit in de praktijk handig gebruikt kan worden:
```js
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```
Aan de hand van de closures wordt het mogelijk gemaakt om gebruik te maken van variabelen en functies binnen een andere scope. 

## Bronnen

Closures - JavaScript | MDN. (2021, 19 februari). MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures


