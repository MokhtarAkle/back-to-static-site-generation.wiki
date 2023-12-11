# Analyseren

## SSR Server Side Rendering
>Mohamed 

Voordelen:

- Snelheid: De laadtijd voor gebruikers is snel omdat de pagina al op de server wordt gegenereerd voordat deze naar de gebruiker wordt verzonden.
- SEO-vriendelijk: Deze methode is gunstig voor zoekmachineoptimalisatie (SEO) omdat zoekmachines de inhoud gemakkelijker kunnen lezen.

Nadelen:

- Serverbelasting: De server wordt zwaarder belast omdat deze elke aanvraag moet afhandelen door de pagina te genereren. Hierdoor kan je vertraging krijgen in de pagina laad prestaties.
- Traagheid tussen pagina's: Door de toegenomen belasting van de server kan de reactietijd tussen pagina's in traag worden, wat de algehele gebruikerservaring kan beïnvloeden.

## Client-side-rendering 
>Ryan

- Nadelen
Laadtijd 

SEO-problemen 

Toegankelijkheid (Lage internetsnelheid gebruikers) 

+ Voordelen 
Server hoeft minder te genereren 

Makkelijk live zetten

Goede performance 

Schaalbaarheid 

## ISR Incremental Static Generation
>David

**Voordelen: **
SG zorgt voor snellere bouwtijden door alleen de inhoud bij te werken die sinds de laatste build is gewijzigd. Dit kan vooral handig zijn voor sites met een grote inhoud die regelmatig veranderen.

**Nadelen: **
Hoewel ISG de bouwtijden voor het wijzigen van code kan versnellen, kan het ook de bouwtijden verlengen als er veel soorten verschillende dynamische inhoud zijn die moeten worden bijgewerkt.
