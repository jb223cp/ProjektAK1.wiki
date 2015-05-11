####Analys av föregående iteration

I den iteration implementerade jag resten av jobbet med produkterna. Nu finns paging på båda två delar av systemet (shop och admin). Min plan var att fortsätta med beställningar, men jag förstod att jag måste ha implementerad filtrering om jag vill effektivt jobba med beställningar. Jag implementerade filtrering på kategori på produkterna (fungerar bra). Filtrering var en av högrisk krav i mitt projekt, så det blev skönt att få stryka det. Efter detta, fick jag bra idéer hur kan jag implementera sök-funktion, och efter några timmar arbetet implementerade jag sök-funktion (andra högrisk krav som är färdigt). Jag implementerade kombinerad sök-funktion med filtrering och paging (dock, jag har några idéer hur kan jag förbättra min lösning, men är nöjd för tillfället). Då var det dags att jobba med beställningar. Jag började implementera i admin-delen. Alla classer i BLL och DAL är färdiga, och alla lagrade procedurer är färdiga. Jag har fått några buggar på presentationsläger. Jag är väldigt nöjd med den iteration. Det ända som kunde varit bättre är att jag kunde lägga lite tid på att dokumentera mina tester.

####Mål för nästa iteration
Jag ska göra klart allt med beställningar, göra lite mer struktur på systemet med CSS, skriva test dokumentation och påbörja "Login" och "Users".

####Tidsrapport

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|0 |Handledarmöte med leverans och presentation av förra veckans arbete; vision, implementation, iterationsplan och tidsrapport.|---|1|40 min|
|1 |Lagrade procedurer|Färdigt|1|1|
|1.1 |BLL,DAL och code behind|Färdigt|4|3|	
|1.1 |Presentations läger|Färdigt|2|2|	
|4|Lagrade procedurer|Färdigt|1|1|
|4.1 |BLL,DAL och code behind|Färdigt|4|6|	
|4.1 |Presentations läger|Färdigt|2|1|	
|7.1 |BLL,DAL och code behind|Färdigt|3|4|
|7.2 |Detaljer(Produkt detaljer, validering på klient,paging)|Färdigt|2|6|
|7   |Dokumentation|Färdigt|2|1|
|7.2 |Inläsning om filtrering|Färdigt|--|20 min.|	
|6 |Lagrade procedurer|färdigt|4|2|	
|6.1 |BLL,DAL och code behind|färdigt|5|3|	
|6.1 |Presentations läger|påbörjad|5|1|
|6.2 |BLL,DAL och code behind| färdigt|3|2|	
|6.2 |Presentations läger|påbörjad|3|1||	
|…|…|…|…|…|	
|||Summa|24|36|
|||Tid sedan föregående iteration|164|176|
|||Tid totalt i projektet|168|176|

###Mål
Syftet med denna iteration är att en användaren (nivå kund) ska kunna göra en beställning och att en användare (nivå admin) ska kunna behandla beställningar.

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|	
|6.1 |Presentations läger|Ej påbörjad|5||
|6.1 |Code Behind|Ej påbörjad|5||	
|6.2 |Presentations läger| påbörjad|5||
|2   |Login, inläsning|Ej påbörjad|2||
|9   |Dokumentation, tester|Ej påbörjad|5||	
|…|…|…|…|…|
|||Summa|22||
|||Tid sedan föregående iteration|168|176|
|||Tid totalt i projektet|176||