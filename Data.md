In deze applicatie hebben we weinig gebruik gemaakt van de data, dit omdat we de gebruiker zelf de data lieten invullen en op basis daarvan onze applicatie te werk ging. De enige data die we gebruikt hebben zijn de gemiddelde's. Deze hebben we verwerkt in onze slider. 

### De dataset

![](https://user-images.githubusercontent.com/37700441/73071071-28eddf00-3eb2-11ea-8a62-194af0048eba.png)

De dataset hebben wij gekregen in een csv bestand, Nibud had graag gewild dat we vanuit tableau werkten omdat zij dit ook deden. Het csv bestand was dus ready voor in tableau.
Het csv bestand heb ik omgezet in een json.

![](https://user-images.githubusercontent.com/37700441/73071107-4327bd00-3eb2-11ea-952f-787081a6fe73.png)


```javascript
import results from "../begrotingen.js";
const dataBegrotingen = results;
const dataAlleenstaand = dataBegrotingen.filter(element => {
    if(element.Huishouden === "Alleenstaand") {
        return element;
    }
});
```
Vervolgens heb ik op alleenstaand gefiltered, omdat dit onze doelgroep was aan te begin.



