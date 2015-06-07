### 1. Testfall

#### 1.1	Test av användningsfall #01 

| TestId |01_01 |
|----|----------|
| Rubrik  | Varukorg uppdatering - positiv utfall | 
| Teststeg| Navigera till varukorgen, Uppdatera antalet med ett heltal större än 0, Trycka på knappen uppdatera|
| Förväntat resultat | Uppdatering lyckades och sidan visas med meddelandet “Avtal uppdaterades!” | 

| TestId |01_02 |
|----|----------|
| Rubrik  | Varukorg uppdatering - negativ utfall | 
| Teststeg| Navigera till varukorgen, Uppdatera antalet med felaktigt värde, Trycka på knappen uppdatera|
| Förväntat resultat |Felmeddelande visas som talar om att inmatad värde är felaktigt. | 

#### 1.2	Test av användningsfall #02 

| TestId |02_01 |
|----|----------|
| Rubrik  | Ny produkt i varukorgen - positiv utfall | 
| Teststeg| Navigera till index sida, tryck köp vid slumpmässigt produkt|
| Förväntat resultat | Uppdatering lyckades och varukorgen visas med en ny rad med vald produkt| 

| TestId |02_02 |
|----|----------|
| Rubrik  | Ny produkt i varukorgen - positiv utfall | 
| Teststeg| Navigera till index sida, tryck köp på produkt som redan finns i varukorgen|
| Förväntat resultat |Uppdatering lyckades och varukorgen visas med produkten och antalet ökade med ett | 

| TestId |02_03 |
|----|----------|
| Rubrik  | Ny produkt i varukorgen - negativ utfall | 
| Teststeg| Navigera till index sida, tryck köp på produkt som redan finns i varukorgen|
| Förväntat resultat |Ett fel sida visas | 

#### 1.3	Test av användningsfall #03 

| TestId |03_01 |
|----|----------|
| Rubrik  | Status uppdatering - positiv utfall | 
| Teststeg| Navigera till sida med beställningar, trycka på knappen "uppdatera status" på vald beställning, välj ny status, Trycka på knappen "spara"|
| Förväntat resultat | Uppdatering lyckades och sidan visas med beställningar med uppdaterad status | 

| TestId |03_02 |
|----|----------|
| Rubrik  | Varukorg uppdatering - negativ utfall | 
| Teststeg| Navigera till sida med beställningar, trycka på knappen "uppdatera status" på vald beställning, välj ny status, Trycka på knappen "spara"|
| Förväntat resultat |Felmeddelande visas som talar om att uppdatering var felaktigt. | 

#### 1.4	Test av användningsfall #04 

| TestId |04_01 |
|----|----------|
| Rubrik  | Bekräfta lösenordet - positiv utfall | 
| Teststeg| Navigera till logga in sida, trycka på knappen spara ny konto, skriva in lösenordet i motsvarande fältet, repetera samma lösenord i nästa fält. Gå vidare i formuläret|
| Förväntat resultat | ingenting händer | 

| TestId |04_02 |
|----|----------|
| Rubrik  | Bekräfta lösenordet - negativ utfall | 
| Teststeg| Navigera till logga in sida, trycka på knappen spara ny konto, skriva in lösenordet i motsvarande fältet, skriva nytt lösenord i nästa fält. Gå vidare i formuläret|
| Förväntat resultat | visas meddelandet vilket talar om att man inte har angett identiskt lösenord | 

#### 1.5	Test av användningsfall #05 

| TestId |05_01 |
|----|----------|
| Rubrik  | Inte registrera samma användarnamn - Negativ utfall | 
| Teststeg| Navigera till logga in sida, trycka på knappen spara ny konto, skriva in önskad användarnamn, trycka på knappen för kontrollering av användarnamn|
| Förväntat resultat | Visas ett meddelande vilken säger att användarnamnet är upptagen | 

| TestId |05_02 |
|----|----------|
| Rubrik  | Inte registrera samma användarnamn - Positiv utfall | 
| Teststeg| Navigera till logga in sida, trycka på knappen spara ny konto, skriva in önskad användarnamn, trycka på knappen för kontrollering av användarnamn|
| Förväntat resultat | visas meddelandet vilket talar om att man kan registrera användarnamnet | 

#### 1.6	Test av användningsfall #06 

| TestId |06_01 |
|----|----------|
| Rubrik  | Man loggar in, varukorgen produkter finns kvar - Positiv utfall | 
| Teststeg| Navigera till logga in sida, skriva sina uppgifter, gå till varukorgen igen som inloggad användare|
| Förväntat resultat | Produkterna som var redan i varukorgen, finns kvar | 

#### 1.7	Test av användningsfall #07 

| TestId |07_01 |
|----|----------|
| Rubrik  | Man loggar ut, varukorgen töms - Positiv utfall | 
| Teststeg| Navigera till logga in sida, trycka på logga ut knapp, gå till varukorgen|
| Förväntat resultat | Produkterna som var i varukorgen raderades | 