De scope in JavaScript definieert tot welke variabele je toegang hebt.
Er zijn twee soorten scopes:

* Global scope
* Local scope

## Global scope
Een variable met een global scope is beschikbaar door je hele code. Zowel binnen als buiten functies. Als je nou wilt dat een variabele ook beschikbaar is buiten je scope zal je de variabele buiten je functies moeten definiëren.

Een voorbeeld:
```
const globalScopeVariable = 'This value has a global scope';
const someFunction = () => {
    console.log(globalScopeVariable);
}

console.log(globalScopeVariable);
// This value has a global scope

someFunction();
// This value has a global scope
```
Op deze manier kan je de variable overal gebruiken in je code.

## Local scope
Als een je de variabele een local scope geeft is deze alleen zichtbaar voor een specifiek deel van je code. Je hebt twee soorten local scopes:

* Function scope
* Block scope

### Function scope
De function scope definieert de scope van een variabele binnen de functie waarin deze is geschreven. Als je dus een variabele aanmaakt in een functie is deze alleen te gebruiken binnen diezelfde functie.

Een voorbeeld:
```
const someFunction = () => {
    const localScopeVariable = 'This value has a local scope';
    console.log(localScopeVariable);
}
console.log(localScopeVariable);
// Error: localScopeVariable is not defined
someFunction();
// This value has a local scope
```
Zoals je ziet lukt het niet om de variabele te loggen buiten de functie.

### Block scope
Een block scope is de scope die je krijgt bij het definiëren van een variable binnen een block. Wanneer je dit doet zal de variabele alleen beschikbaar zijn binnen dat blok.

Een voorbeeld:
```
const someFunction = () => {
    const constVariable = 'const variable';
    let letVariable = 'let variable';
    var varVariable = 'var variable';
}

console.log(constVariable);
// Error: constVariable is not defined
console.log(letVariable);
// Error: letVariable is not defined
console.log(varVariable);
// var variabl
```

## Bronnen

JavaScript Scope. (z.d.). W3schools. Geraadpleegd op 7 maart 2021, van https://www.w3schools.com/js/js_scope.asp

Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript

Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/