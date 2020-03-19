Vad har du gjort?
Idag har jag brainstormat min ide och kommit fram till att jag ska göra ett sorts träningsforum. 
Jag har börjat med min min planbeskrivning och håller på med mitt ER-diagram. 

Vad var svårt?
Att hitta tillräckligt många element till ER-diagramet var lite svårt?

Nästa gång?
Nästa gång ska jag göra klart mitt ER-diagram och börja skissa på hur min sida ska se ut. Förhoppningsvis
ska jag även börja på de så snart som möjligt.

2020-01-23
Vad har du gjort?
Idag blev jag hyfsat klar med mitt ER-diagram och började med lite kodning. Jag skapade en regestrerings funktion och en huvudsida för när man loggar in. Jag har inte designat något men bara gjort det funktionella. 

vad gick bra? 
Jag han klart med min registreringssida och vet hur jag ska göra min login funktion också Jag han även börja lite på min create a workout sida

Nästa gång?
nästa gång ska jag försöka göra klart min create a workout sida. Jag ska försöka lösa en funktion så jag kan ladda in en färdig lista till min select/option button istället för att fysiskt skriva in varje option.

2020-01-30
Vad har du gjort?
Idag påbörjade jag att koda min create a workout delsida där det är meningen att kunden ska kunna skapa en workout genom att välja mellan olika moves och kunna välja själv antal reps och sets. Jag löste hur man gör en select knapp från en lista istället för att manuellt skriva in allt.

vad gick bra? 
Jag lyckades med att kunna göra en select från en lista och lyckades loopa den select taben så man kan välja flera saker.

vad gick mindre bra?
Jag har inte lyckats skapa ett sätt att spara all denna informationen in i databasen från min form action. Det är ganska svårt. Jag har försökt med att spara in allt genom insert, men då det är en repeat av select taggar i min form så kanske den inte sparar allt. 

Nästa gång?
Nästa gång ska jag försöka hitta ett sätt att få varje move, rep och set att hänga ihop genom att antingen skapa platser för de i database och på något sätt få in de där eller försöka få in det i en lista. Påbörjade lösningen med databasen lite och får se hur det går.

2020-03-05
Vad har du gjort?
Nu har jag inte uppdaterat min dagbok på 2 veckor då jag varit sjuk men har ändå kommit en del. Jag har lyckats få varje move set och rep att hänga ihop i min workout table. Jag har även löst det så att varje enskild workout sitter ihop med andra workouts som tillhör med hjälp av en ny table kallad program. Jag har även löst det så att när man DELETE element från en workout så försvinner även programet om alla workout delar försvinner. Alltså har  workout och program en 1 till många ratio.

vad gick bra?
Jag lyckades att uppdatera min DELETE del i CRUD-elementen och även så att INSERT delen insertar i både program och workouts så att de hänger ihop genom hela programmet.

Nästa gång?
Nästa gång ska jag försöka fixa i min slimfil hur mina workouts visas till användaren. Alltså så att namnet på workouten kommer först och därefter alla komponeneter och så repeteras det för varje workut. Sedan ska jag göra så man själv kan skapa ytterligare moves som man vill läga till i sina workouts samt så man kan uppdatera sina workouts. Alltså implementera INSERT samt UPDATE elementet av CRUD.

2020-03-19
Vad har du gjort?
Idag har jag inte skrivit så mycket fysisk kod men istället funderat på mer teoretisk kod. Jag snackade även med Emil idag och gik igenom vad jag behövde lägga till. Jag ska fokusera mer på att ha restful routs och försöka dela upp mina mappar i user och workouts med dedikerade slim-filer. JAg ska även försöka implementera Update ifrån CRUD elementet.

Vad gick bra? 
Jag fick en ide om hur jag ska skriva min kod så att när jag visar skapade workouts blir det bättre. Jag ska då länga ifrån min en sida till en annan sida för varje workout man har skapat. Den länken leder till en ny slimfil som visar all information om just den workouten.

Nästa gång? 
Det jag skrev i "vad har jag gjort" + försöka implementera ett kategori system för att kunna kategorisera varje workout.