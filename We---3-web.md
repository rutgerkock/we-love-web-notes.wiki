## Tim Borst - Stu Stu studio
- Focus op wat je leuk vindt
- Prijzen zijn moeilijk, probeer altijd een uurprijs te krijgen
- Duidelijke afspraken rondom content voor op de pagina

## Ischa Gast - Schiphol  
- Internet is voor iedereen, zorg ervoor dat dingen toegankelijk zijn.
- Iedereen heeft (tijdelijk) een beperking, genoeg om rekening mee te houden
    - Omgevingsgeluid, zon, 2 dingen tegelijk doen
    - Visueel, cognitief, motorisch
- Gebruik correcte html
    - Koppen structuur (h1/h2)
    - Voeg onzichtbare tekst toe bij “Meer lezen” links, en andere links
    - Focus styles
    - Contrast!
        - Probleem kleuren: lichter blauw/groen en oranje
        - Komt voor op veel grote websites
    - Werk samen met gehandicapten voor de beste resultaten
    - Zorg dat pagina’s rondom assistentie in de navigatie zit
    - Voeg punten toe op pagina’s waar de screenreader verder kan
- Toegankelijkheid niet optioneel maar vereist, veel testen
- Tools:
    - Web-developer tool bar
    - PageSpeed Insights
    - Tpgi Colour Contrast Analyzer
    - Tanaguru contrast finder

Vragen:
- Beschrijving eronder? -> alt overbodig -> afbeelding decoratief
- Werkt 2 kanten op, toegankelijkheid zorgt ervoor dat het ook duidelijker is voor mensen zonder beperking, en Google begrijpt je pagina beter “SEO?
- Gebruik duidelijke teksten ivm Analfabetisme, icoontjes ook grote plus


## Yolijn van der Kolk
- NL Design System
- Wat is een Design System?
    - Design kit voor UX-ontwerpers
    - Componentenbibliotheek voor ontwikkelaars
    - Richtlijnen teksten en microcopy
    - Gedeelde inzichten uit gebruiksonderzoeken

- Voorbeelden:
    - Zie: https://sonamalearning.design.
    - Zie: https://lion-web.netlify.net
    - Zie: https://nldesignsystem.nl


- Wat is NL Design System?
    - Een community van 600+ leden
    - Samenwerking tussen overheidsorganisaties
    - Gedeelde ambitie om niet telkens het wiel opnieuw uit te vinden.
    - Kernteam
    - Estafette model
        - Help wanted -> Community -> Candidate -> Hall of Fame
        - Voorbeeld: Iemand maakt wat, wordt eventueel aangepast, wordt getest, iemand verbeterd iets, wordt overal toegepast. 
        - Voorbeeld: https://denhaag.nl -> Volledig gemaakt met herbruikbare componenten. 

- Waar we rekening mee houden:
    - Elke organisatie heeft een eigen huisstijl
    - Elke organisatie laat eigen digitale producten maken
    - Open source voor iedereen te gebruiken, componenten en documentatie

- Architectuur (Onze tech-stack)
    - CSS componenten met voorspelbare namen
    - Design Tokens in JSON (Design keuzes worden variabelen, als de property iets zegt over design keuze wordt het een design token.)
        - Design Tokens werken in Figma, Custom properties voorspelbare namen geven, volgens bestaande conventies
    - Webcomponenten waar mogelijk
    - Framework componenten waar handig
    - Documentatie in Markdown
    - Storybooks met visuele regressie tests (Denk aan padding, werk met pull requests!)

- CSS met BEM
    - Voorbeelden: Utrecht-alert, Utrecht-heading-2, Utrecht-paragraph
    - Samenwerken: Vendor prefix voor class name -> voorbedachte class namen om ervoor te zorgen dat je altijd nog componenten kan toevoegen met duidelijke namen
    - Kies namen uit bestaande webstandaarden
    - Met conventies voor logische namen werk je makkelijker aan dezelfde componenten. 

- Design Tokens verdieping 
    - Configuratie met design tokens (Kan met alleen het aanpassen van de custom properties verschillende huisstijlen toepassen)
    - Verschillende thema's testen met dezelfde componenten.
    - Design tokens in lagen
        - Huisstijl tokens (Brand tokens)
            - Kleurenpalet
            - Lettertypes
            - Tekst opmaak
        - Algemene tokens (Common tokens)
            - Kleuren (Bijv. Invalid color is altijd bepaalde rood.)
            - Kleuren voor interactie
            - Kleuren voor feedback
            - Kopteksten fonts
            - Maten knoppen (Grotere knoppen i.v.m. invalide.)
            - Focus kleur!
        - Component tokens
            - In plaats van background color: #FFFFFF -> .invalid.border-color
            - #FA5757 -> Color.red.500 -> feedback.invalid.color -> textbox.invalid.border-color
            - Denk aan: achtergrondkleur van een button, border kleur van een textbox, tekstkleur van een card
    - Tokens zetten we in JSON
        - JSON kan overal gebruikt worden (Figma, CSS, enz.)
        - Nu in Style Dictionary -> Wordt nieuwe manier ontwikkeld
        - Voorbeeld: Figma -> GitHub -> Style Dictionary (designer past iets aan in Figma, dat gaat naar GitHub, wat in JSON de Style Dictionary aanpast)
        - Design tokens als API!
        - Properietary uitgesloten met EUPL licentie (Je mag alles bekijken, niet alles gebruiken)

- Webcompontens
    - Super handig, complexe componenten hergebruiken
    - Webstandaard in ontwikkeling
    - Toegankelijke componenten, na gebruikersonderzoek bijv. alleen component aanpassen, niet complexe HTML.

- Toegankelijkheid
    - Testing Library
    - Accessibility tree testing met @Testing-library/jest-dom
    - Forced colors mode -> CSS system colours -> testen in storybooks
    - Lokalisatie -> Google translate -> Logical CSS properties (Left to right/Right to left) (Geen left/right/top/bottom)
