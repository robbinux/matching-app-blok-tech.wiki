Voor het schrijven van nette code heb ik onderzoek gedaan naar Linters en Formatters.
Linters helpen je met het zien en oplossen van syntax errors. Voorbeelden zijn ESlint en Markdownlint.
Formatters helpen je met het formatteren van je code. Een voorbeeld is Prettier.

Voor mijn eigen applicatie heb ik onderzoek gedaan naar ESlint en Prettier gezien dit veelgebruikte tools zijn.

## ESlint
Je kan ESlint met de onderstaande commands gebruiken.

1. Install ESlint:
```
npm install eslint --save-dev
```
2. Configuration file:
```
npx eslint --init
```
3. Run ESlint:
```
npx eslint yourfile.js
```
4. Fix yourfile:
```
npx eslint yourfile.js --fix
```

## Prettier
Met de volgende commands kun je Prettier gebruiken:

1. Install prettier:
```
npm install --save-dev --save-exact prettier
```
2. Maak een prettier json file aan:
```
echo {}> .prettierrc.json
```
3. Maak een prettier ignore file aan:
```
.prettierignore
```
4. Gebruik prettier:
```
npx prettier --write
```

## Toepassing
Binnen UpStart heb ik alleen gebruik gemaakt van ESLint. Ik heb even geprobeerd te werken met prettier maar ik vond het hierbij te risicovol dat mijn code zomaar werd gewijzigd. Wel heb ik erop gelet dat mijn code zoveel mogelijk voldoet aan de [codestandaarden](https://github.com/robbinux/matching-app-blok-tech/wiki/Code-Standards)

***
## Bronnen

Getting Started with ESLint. (z.d.). ESLint - Pluggable JavaScript Linter. Geraadpleegd op 14 maart 2021, van https://eslint.org/docs/user-guide/getting-started

Install · Prettier. (z.d.). Prettier.Io. Geraadpleegd op 16 maart 2021, van https://prettier.io/docs/en/install.html