
FUNCTIONALITEITEN DOCKER


1.	Inleiding tot Docker:
•	Korte uitleg over wat Docker is en waarom het wordt gebruikt.
•	Belangrijkste concepten van Docker, zoals containers, images, Dockerfile en Docker Hub.

- Docker is een programma waarmee je applicaties met andere kan delen. Stel, een applicatie werkt op jouw computer maar niet op de computer van je vriend. Met Docker kan je een bepaalde ‘versie’ creëren van deze applicatie dat de nodige ‘dependenties’ verzamelt op de kunnen werken. Deze versie kan je dan delen met je vriend zodat de applicatie ook op zijn computer werkt!

-	Images:
Dit is een template dat bepaalt welke dependecies er nodig zijn om de applicatie op een andere computer te laten draaien.

-	Containers:
Nadat een image is  aangemaakt, kan deze worden verpakt in een container. Deze container bevat de applicatie en kan gedeeld worden met andere.

-	Dockerfile:
Deze file doen je aan te maken in de applicatie waarvan je wenst een image te maken. Deze file moet geen extension hebben.

Een voorbeeld van de inhoud van een Dockerfile is:

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]

***UITLEGGEN***


-	Docker Hub:

Docker Hub is een platform waarop je makkelijk containers kan delen met anderen! Zo kan je andere makkelijk uit de bres helpen door hun een versie ter beschikking te stellen van een applicatie die wel werkt op hun computer.






1.	Installatie-instructies:
•	Stapsgewijze instructies voor het installeren van Docker op verschillende besturingssystemen (Windows, macOS, Linux).
•	Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het installatieproces.

1.	Basiscommando's:
•	Overzicht van enkele basiscommando's voor Docker, zoals: 

•	docker run  Wordt gebruikt om container aan te maken
Voorbeeld: docker run -dp 80:80 docker/getting-started
In dit voorbeeld wordt er een container aangemaakt met als naam ‘getting-started’. Deze wordt opgezet op poort 80 van je computer.

•	docker build  Wordt gebruikt voor het aanmaken van een image
	   Voorbeeld: docker build -t getting-started.
	In dit voorbeeld wordt er een image aangemaakt met de naam ‘getting started’.

•	docker ps  Toont alle containers die je hebt aangemaakt/hebt binnengehaald 
met bijhorende informatie zoals container ID, naam van de gebruikte image, wanneer container is aangemaakt, hoe lang deze actief is, de gebruikte poort en de naam van de container.

•	docker images  Geeft een overzicht van alle images die zijn aangemaakt/binnengehaald op je computer met bijhorende info zoals de naam van de image, de tag, de image ID, wanneer deze is aangemaakt en de grootte.

•	Korte uitleg van de functie van elk commando en hoe het te gebruiken.

1.	Dockerfile:
•	Uitleg over wat een Dockerfile is en hoe het wordt gebruikt om Docker-images aan te maken.
•	Voorbeeld Dockerfile met eenvoudige instructies, zoals het bouwen van een image met een eenvoudige webserver. Je mag hiervoor de Dockerfile van het voorbeeldproject gebruiken.

1.	Docker Compose:
•	Introductie tot Docker Compose en hoe het wordt gebruikt om meerdere Docker-containers te beheren.
•	Voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services. Je mag hiervoor het docker-compose.yml bestand gebruiken van het voorbeeldproject.


EIGEN ERVARING MET DOCKER

-	(Zéér) handige tool voor het pushes/verspreiden van softwarepakketten zoals een SaaS (Software as a Service)
-	Gebruiksvriendelijke UI/UX (Docker Desktop)
-	Handige integraties (MySQL)
-	Lage learning curve
-	Intuïtieve SaaS.


Inleiding tot jouw gekozen CMS:

•	Korte uitleg over welk CMS je gekozen hebt, en waarom.

	Ik heb voor WordPress gekozen. In het verleden heb ik hier al reeds mee gewerkt en vond het een gebruiksvriendelijke CMS.

Het is compatibel met een groot aantal plug-ins wat je ervaring met het bouwen van een website een unieke touch kan geven.


•	Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.

De editor die wordt gebruikt voor WordPress is de standaard editor (Classic editor) en de Gutenberg editor. De worden gebruikt voor wijzigingen aan te brengen op je webstie.

WordPress is voornamelijk geprogrammeerd met PHP en JS. Als gebruiker kan je zelf wijzigingen aanbrengen via code met HTML, CSS en JS.

Enkele populaire websites die gebruik maken van WordPress zijn de websites van Time Magazine, NASA en New York Post.




Opstart-instructies:

•	Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.

1.	Pull de image voor Wordpress via https://hub.docker.com/_/wordpress  met het commando ‘docker pull wordpress’.

2.	Maak een container aan met het commando: ‘docker run --name wordpress-docker -p 8080:80 -d wordpress’. Dit zorgt ervoor dat de container op poort 8080:80 van je computer zal draaien.

•	Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.



Jouw cv pagina:

•	Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.


•	Voeg screenshots toe waarbij je de stappen aantoont.


•	Voeg ook een screenshot toe met het eindresultaat
