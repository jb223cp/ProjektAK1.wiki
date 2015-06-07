#  Webshop Click
#### Ett projekt skapat i kurserna Individuellt Mjukvaruutvecklingsprojekt & Gränssnittsutveckling

#### Jasmin Bejtovic
#### 2015-06-05


## Abstrakt

Detta dokumentet beskriver utvecklingen av mitt projekt under de senaste 11 veckor. Min plan var att utveckla en webb-handel system med möjligheter att administrera innehålet och köpa produkterna. Efter 11 dynamiska veckor har jag insett betydelse av planering och testning. Slutprodukten motsvarar mina förväntningar (när det gäller funktionalitet) , även om jag förväntade mig implementera några extra funktioner. Produkten är en bra grund för vidareutveckling vilket var ett av mina mål med vision.
Detaljer om produktens funktionalitet finns på demonstration video:  

https://www.youtube.com/watch?v=MYZZKHTiqeQ  

Applikationen kan test köras:  

http://vhost9.lnu.se:20081/1dv430/jb223cp    

Tillgång till administration:  

**Användarnamn:** admin  

**Lösenord:** adminlnu (case sensitive)  

Tillgång till köpen:  

Det går att registrera en profil, eller använda utan registrerad profil, men för testens skull går det att använda konto:  

**Användarnamn:** Jasmin  

**Lösenordet:** jasminlnu (case sensitive)  



## Inledning och bakgrund

Webshop Click är en webbaserad applikation för webb handel gjort i asp.net webforms, C3 som programmeringsspråk och MS Sql Server som databas. Administrator av applikationen har möjlighet att styra inehållet genom att uppdatera, radera och lägga till nya produkter men finns möjlighet att anpassa hela processen genom att anpassa andra inställningar i programmet (egna status på beställningar, egna betalningssätt, kategorisering efter sina behov). Vanliga användare av programmet har möjlighet att skapa sina profiler och att genomföra beställningar på ett enkelt sätt.
En av huvud syfte med projektet var att fördjupa mina kunskaper i asp.net och C# .
Gränssnittet är utvecklad i html och css.
Min strategi var att utveckla alla funktioner från grunden, då jag upplevde projektet som en bra inlärning process.

## Positiva erfarenhet

Jag fick en känsla på att utveckla ett program från början till slut, och jag fick känslan för flexibilitet som man måste ha för att anpassa projektet under tiden. Betydelse av bra planering var något som är en av viktigaste slutsatser som jag har dragit. Genom att identifiera potentiella problem direkt i början, kunde man fokusera på viktiga delar i projektet rätt så tidigt. Jag tror att min kunskap i asp.net ökade i sista 11 veckor, och bra tecken på detta är att jag skulle göra många saker annorlunda i fall att jag får utveckla liknande projekt från början. Jag har lärt mig uppskatta tiden. Det visade sig att jag hann inte implementera allt på bästa möjliga sättet då jag var tvungen att leverera funktionalitet till nästa iteration. Implementation av inloggning system var något nytt för mig, och jag klarade implementera egen lösning (utan att använda asp.net login kontrol) med hashing och salting av lösenordet. Min “salting” implementation var inte optimalt, men jag tog medvetet beslut att genomföra salting utan att slumpa “salt”, eftersom det var sent i projektet och jag var inte redo att göra förändringar i min databas (om jag ska spara slumpad värde).. Ett bättre koll på asp.net kontroller och möjligheter som de ger är en av viktigaste positiv erfarenhet med projektet. Jag fick mycket djupare förståelse av html, vilket var inte alls mitt mål i början av projektet, men genom att analysera vad som ränderas i webbläsare varje gång när jag fick problem med CSS (och det var ofta) fick jag djupare förståelse av relation mellan asp.net kontroller och html taggar. Jag har inte haft jättestora problem under tiden med en massa små problem kom hela tiden. Jag skriver detta bland positiva erfarenhet eftersom jag tror att jag fick stort nyttja av detta.
Känslan är att jag strukturerade mitt program förhållandevis bra. Positiv erfarenhet är att jag lärde mig mest av dom delar som jag utvecklade från början och som jag inte kunde från asp.net webforms kursen. Slutsatsen är att jag måste våga utveckla något extra, och att det finns inga gränser att lära sig nya saker. Både, positiv och negativ erfarenhet är att jag jobbade åtminstone 50 timmar mer än inplanerade 240 timmar. Positivt är att jag fick mer erfarenhet och mer kod under mina fingrar, och negativt är min tidsbedömning och ineffektivt sätt att programmera.

## Negativa erfarenhet

Jag var riktig dåligt på testning. Under tiden har jag insett betydelse av testning, då en del funktionalitet fungerade som jag planerade som enhet, men fungerade inte på bästa sättet tillsammans med andra funktioner. testning är en av största prioriteten som jag kommer att jobba med under sommaren. Jag har insett väldigt sent i projektet att implementation av shoppingcart kommer att bli större risk än som jag trodde. Jag tappade nästan en hela iteration på detta och det påverkade projektet på så sätt att jag var tvungen implementera CSS relativt snabbt. Jag har inte haft tid att lära mig en css ramverk (och det var ett önskemål innan början) och jag var tvungen att inte implementera en av funktioner som jag har beskrivit i min vision (med ganska låg prioritet - statistisk del). Jag ser detta snarare som dålig planering än som brist på kunskap på hur kommer shopping cart att implementeras. Det tog helt enkelt mer tid en som jag trodde.
När projektet var nära avslutning, fick jag fixa många buggar genom att göra to-do listor och gå igenom programmet om och om igen, och då påmindes mitt arbetssätt om vattenfall model. De var inte det som jag ville, eftersom syftet var att arbeta efter SCRUM. Mitt önskemål var att implementera åtminstone en del av funktionaliteten på klienten i javascript, men det inte hände. Jag bryter mot principen DRY ganska ofta i mitt projekt, och jag var orolig att det kommer att skapa dålig vana. Det syns tydligast på navigation och sök funktion, som är kopierad på alla Webshop sidor (istället att stå i master page) bara för att jag var osäker hur ska jag implementera att sökfunktion från master page fungerar i kombination med filtrering på separat sida. Det lede att jag behandlade button_click på Hem(exempelvis) knappen på 5 sidor (istället på en). Jag tog flera liknande “kompromiss” beslut. En av negativa erfarenhet var att uppleva annorlunda bettende av mitt program i produktion gemfört med lokala version. Det handlade om några små problem som jag klarade fixa, men erfarenhet att uppleva en av viktigaste funktioner (urladdning av bilder) inte fungera näst sista helgen innan deadline var väldigt negativt. Slutsatsen är att jag skulle identifiera tidigare programmets beteende i olika miljö som potentiell risk i projektet.

## Sammanfattning

I helheten är jag nöjd med projektet, trotts att det finns jätte mycket utrymme för förbättringar. Antagligen att den positiva känslan kommer när jag ser en fungerande program framför mig och på min demonstration video. Något som jag ser positiv på är att jag klarade identifiera delar i mitt arbete som behöver förbättring. Webshop Click är produkten vilket ger mig möjlighet utveckla vidare. Innan jag påbörjar vidareutveckling planerar jag att förändra dom delar som jag identifierade som svaga i mitt program. Jag kan utveckla mina kunskaper i asp.net speciell när det gäller user controls, life cycle av asp.net webbapplikationer men för att skapa mer robusta lösningar, jag behöver breda mig i andra programmeringsspråk (javascript, css ramverk).