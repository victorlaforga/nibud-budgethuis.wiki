## De Maandelijkse Bon

Voor de maandelijkse bon heb ik alle waardes van de sliders bij elkaar opgeteld, dit heb ik in de volgende functie gedaan.
```javascript
document.querySelector('#myRange').onchange = calculateAll;
document.querySelector('#myRange2').onchange = calculateAll;
document.querySelector('#myRange3').onchange = calculateAll;
document.querySelector('#myRange4').onchange = calculateAll;
document.querySelector('#myRange5').onchange = calculateAll;
document.querySelector('#myRange6').onchange = calculateAll;
document.querySelector('#myRange7').onchange = calculateAll;
document.querySelector('#myRange8').onchange = calculateAll;
document.querySelector('#myRange9').onchange = calculateAll;
document.querySelector("#maandelijksinkomen").onchange = calculateAll;
document.querySelector("#maandelijksekosten").onchange = calculateAll;


function calculateAll(){
    const inkomen = +document.querySelector("#maandelijksinkomen").value;
    const huur = +document.querySelector("#maandelijksekosten").value;
    const x = +document.querySelector('#myRange').value;
    const x2 = +document.querySelector('#myRange2').value;
    const x3 = +document.querySelector('#myRange3').value;
    const x4 = +document.querySelector('#myRange4').value;
    const x5 = +document.querySelector('#myRange5').value;
    const x6 = +document.querySelector('#myRange6').value;
    const x7 = +document.querySelector('#myRange7').value;
    const x8 = +document.querySelector('#myRange8').value;
    const x9 = +document.querySelector('#myRange9').value;
    
    let totaal = inkomen - huur - x - x2 - x3 - x4 - x5 - x6 -x7 -x8 -x9;
    document.getElementById("totaalBon").innerHTML = totaal;

        if(totaal > 0) {
                    totaalBon.style.color = "green";
                    totaalTitel.style.color = "green";
                }
                else {
                    totaalBon.style.color = "red";
                    totaalTitel.style.color = "red";
                }
    
}
```

Hierbij pak ik alle waardes van elke slider & de inputs van de huur en inkomen. Deze tel ik vervolgens op, en vervolgens laat ik de kleur bepalen door het totaal, als deze waarde boven 0 is, dan is de kleur groen, en als die eronder is dat is de kleur rood. Aan t begin was t voor mij even zoeken hoe ik dit moest aanpakken want ik had te moeilijk gedacht, met de hulp van Laurens kwam ik er vervolgens wel uit.

## Slider per categorie
```javascript
const slider2 = document.getElementById("myRange2");
const output2 = document.getElementById("demo2");
const voedingValueBon = document.getElementById("bon5");

output2.innerHTML = slider2.value;
const test2 = output2.innerHTML;

slider2.oninput = function() {
  output2.innerHTML = this.value;
  voedingValueBon.innerHTML = this.value;
  if(this.value < 160) {
    document.getElementById("voedingTips").style.display = "none";
    document.getElementById("koelkast").src="./images/meubeuls/meubels-28.png";
  }
  if(this.value > 161 && this.value < 321) {
    document.getElementById("voedingTips").style.display = "none";
    document.getElementById("koelkast").src="./images/meubeuls/meubels-27.png";
  }
  if(this.value > 322 && this.value < 481) {
    document.getElementById("voedingTips").style.display = "block";
    document.getElementById("koelkast").src="./images/meubeuls/meubels-26.png";
  }
  if(this.value > 482) {
    document.getElementById("voedingTips").style.display = "block";
    document.getElementById("koelkast").src="./images/meubeuls/meubels-25.png";
  }
  
 
};
```

Per categorie in het huis is er een div. Deze div komt alleen tevoorschijn als je op het bijbehorende object klikt  of op de bijbehorende tekst in de maandelijkse bon.

Zoals je in deze functie hierboven kan zien zijn er 4 verschillende states van meubels per categorie, een groene, neutrale, licht rode en een donker rode. Afhankelijk van de waarde van de slider, verandert de kleur van de meubel. Op deze manier willen we de gebruiker duidelijk maken in welke staat zijn kosten bevinden. Als deze donkerrood is dan willen we de gebruiker confronteren met het feit dat hij of zij ver boven het gemiddelde zit en dus moet gaan bezuinigen.

De tips bevinden zich in dezelfde functie. De bijbehorende tips komen pas tevoorschijn als de waarde van de slider boven 50% zit (dat is iets meer dan het gemiddelde, het gemiddelde is 30%).

# Show/Hide div

In de laatste week liepen we tegen het probleem op dat je alle divs kon openen, hierdoor kwamen sommige divs over elkaar heen waardoor er geen overzicht meer was. Dit probleem heb ik opgelost doormiddel van de volgende functie.

```javascript
function closeOnderwijs() {
  vervoerInfo.style.display = "none";
  kledingInfo.style.display = "none";
  ewlInfo.style.display = "none";
  vrijeTijdInfo.style.display = "none";
  overigeInfo.style.display = "none";
  abbonementenInfo.style.display = "none";
  verzekeringenInfo.style.display = "none";
  voedingInfo.style.display = "none";
}

onderwijs.addEventListener("click", closeOnderwijs);

```
Deze functie heb ik geschreven voor elke bijbehorende div.
