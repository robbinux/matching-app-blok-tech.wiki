Om mijn webapplicatie te kunnen deployen naar Heroku heb ik eerst wat onderzoek moeten doen.

## 1. Connect Heroku to Github
Als eerste stap is het belangrijk dat je een account aanmaakt op Heroku. Nadat dit is gelukt kan je een nieuwe app aanmaken.

In de Deploy tap van deze app kan je connecten met Github. Als je hierop klikt en op deploy klikt zal je merken dat de app nog niet gelijk werkt.
Om te achterhalen waarom de app nog niet werkt is het belangrijk om de Heroku CLI te installeren.

## 2. Install Heroku CLI (Windows)
Voor Windows is het installeren van de Heroku CLI vrij eenvoudig. Dit doe je simpelweg door de [installer](https://devcenter.heroku.com/articles/heroku-cli#uninstalling-the-legacy-heroku-gem) uit te voeren.

Als dit succesvol is gelukt kan je via de CLI inloggen op Heroku:

```
$ heroku login
```
Er opent zich automatisch een web venster waar je kan inloggen.

## 3. uitlezen issues Heroku
Met de volgend command kan je de foutmeldingen uitlezen.
```
$ heroku logs --tail --app <naam van je applicatie in heroku>
```

## 4. oplossen issues
Ik moest de volgende stappen ondernemen om mijn Heroku applicatie werkend te krijgen:

1. Nodemon uitzetten
Dit doe je door "start: nodemon index.js" te veranderen naar "start: node index.js" in package.json.

2. Variabele port aanmaken
Je moet Heroku de mogelijkheid geven om zelf een port te selecteren. Dit doe je door de "harde" port te wijzigen naar onderstaande:
```
const PORT = process.env.PORT || 3000;
```

en onderin je index.js naar:
```
app.listen(PORT, () => {
  console.log(`Gebruikte poort: ${PORT}!`)
});
```


***

## Bronnen

The Heroku CLI | Heroku Dev Center. (z.d.). Heroku. Geraadpleegd op 2 april 2021, van https://devcenter.heroku.com/articles/heroku-cli#uninstalling-the-legacy-heroku-gem

How to Deploy Node App to Heroku from GitHub - FREE in 2021. (2021, 1 januari). [Video]. YouTube. https://www.youtube.com/watch?v=gPOa0LvIwHQ


