
# DOCKER


## Inleiding tot Docker

- Docker is een programma waarmee je applicaties met andere kan delen. Stel, een applicatie werkt op jouw computer maar niet op de computer van je vriend. Met Docker kan je een bepaalde ‘versie’ creëren van deze applicatie dat de nodige ‘dependenties’ verzamelt op de kunnen werken. Deze versie kan je dan delen met je vriend zodat de applicatie ook op zijn computer werkt!

-	Images:
Dit is softwarepakket/softwarebundel dat alles bevat om een applicatie uit te voeren. Deze image zegt hoe een Docker container moet worden aangemaakt en bepaalt welke softwarecomponenten er worden uitgevoerd en hoe.

-	Containers:
Nadat een image is  aangemaakt, kan deze worden verpakt in een container. Deze container bevat de applicatie en kan gedeeld worden met andere.

-	Dockerfile:
Deze file dien je aan te maken in de applicatie waarvan je wenst een image te maken. Deze file moet geen extension hebben.

Een voorbeeld van de inhoud van een Dockerfile is:

>FROM node:18-alpine
>WORKDIR /app
>COPY . .
>RUN yarn install --production
>CMD ["node", "src/index.js"]


>FROM node:18-alpine
--> Dit slaagt op de basisimage die wordt gebruikt om de Docker container aan te maken. Hier wordt de image van Node.js versie 18 gebruikt dat gebaseerd is op de Alpine Linux. 

>WORKDIR /app
--> Hiermee wordt de working directory binnen de container waaruit je zal werken ingesteld. In dit voorbeeld wordt de map 'app' gebruikt als standaard werkmap.

>COPY . .
--> Deze regel kopieert alle bestanden en mappen uit je huidige directory op je computer naar de werkmap (/app) binnen de container. Het gebruik van . op beide kanten betekent dat de bron- en doelmap gelijk zijn, wat in dit geval betekent dat alles naar /app wordt gekopieerd.

>RUN yarn install --production
-->  Dit installeert de dependencies van je applicatie met Yarn, een package manager voor JavaScript. Door '--' toe te voegen, wordt ervoor gezorgd dat alleen de pakketten die nuttig worden beschouwd worden geïnstalleerd. Dit zorgt ervoor dat je inhoud van je container niet te groot is.

>CMD ["node", "src/index.js"]
--> Dit specificeert het startcommando dat wordt uitgevoerd wanneer je de container wordt opstart. In dit geval zal de container proberen de applicatie te starten door node src/index.js uit te voeren. Dit betekent dat het bestand van de applicatie zich bevindt in src/index.js.

-	Docker Hub:

Docker Hub is een platform waarop je makkelijk containers kan delen met anderen! Zo kan je andere makkelijk uit de bres helpen door hun een versie ter beschikking te stellen van een applicatie die wel werkt op hun computer.



1.	Installatie-instructies:

- Ga naar https://www.docker.com/products/docker-desktop/
- Klik op het dropdown menu en selecteer voor welk besturingssysteem je Docker wilt downloaden.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/6f914a02-6b03-459f-afb1-d08400ac4416)


- Vervolgens wordt Docker Installer.exe gedownload. Open deze en volg de verdere instructies die in deze file staan.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/3a1f2f97-310d-4931-a1ed-729e9990b5e9)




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



1.	Docker Compose:
•	Introductie tot Docker Compose en hoe het wordt gebruikt om meerdere Docker-containers te beheren.
•	Voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services. Je mag hiervoor het docker-compose.yml bestand gebruiken van het voorbeeldproject.

Hier is een voorbeeld van een Docker Compose file dat wordt gebruikt voor het beheren van een database van MongoDB.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/a740dfc4-0c82-41ec-a97a-c1a67c16d3b5)

Zoals je kan zijn worden er services, netwerken, volume version, etc... bepaald binnen een Docker Compose file. Het handige hieraan is dat deze informatie kan worden geplaatst in slechts een file. Dit vereenvoudigd het beheer van je applicatie aanzienlijk.



EIGEN ERVARING MET DOCKER

-	(Zéér) handige tool voor het pushes/verspreiden van softwarepakketten zoals een SaaS (Software as a Service)
-	Gebruiksvriendelijke UI/UX (Docker Desktop)
-	Handige integraties (MySQL)
-	Lage learning curve
-	Intuïtieve SaaS.





# CMS

CMS staat voor 'Content Management System'. Dit is een software waarmee mensen makkelijk een website kunnen opzetten en beheren. Mensen zonder enige kennis van coderen kunnen al dit doen zonder enige technische kennis te hebben. Er bestaan verschillende soorten CMS software. De CMS waarvoor ik heb gekozen is Drupal.

Ik heb voor Drupal gekozen omdat dit een CMS is die mij nog niet bekend was. Ik hoop met de opdracht meer kennis en inzicht te krijgen over Drupal.
Drupal is ontwikkeld door Dries Buytaert in 2001. Origineel was Drupal een bulletin board system.


EDITORS:
Voor Drupal zijn er heel wat editors. Enkele voorbeelden zijn PhpStorm en Sublime Text.

ACHTERLIGGENDE PROGRAMMEERTAAL:
De achterliggende programmeertaal voor Drupal is PHP. Deze programmeertaal wordt gebruikt voor het aanmaken van dynamische websites.

POPULAIRE WEBSITES:
Enkele populaire website die gebruik maken van deze CMS zijn Tesla Motors, Nokia en de website van de Universiteit van Oxford.



Opstart-instructies:


1) Haal de recentste versie van de MySQL image binnen. Open je terminal en type in:
> docker run -d --name (naam van je container) -e MYSQL_ROOT_PASSWORD=(je wachtoord) mysql:latest

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/b55df3da-0ed6-4922-b34b-62a190101df5)


2) Haal de recentste versie van de Drupal image binnen. Type in je terminal:
> docker run -d --name (naam van je container) -p 8080:80 --link (naam van je database) -e MYSQL_ROOT_USERNAME=root -e MYSQL_ROOT_PASSWORD (je wachtoord) drupal:latest


![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/616b3994-3e62-4d04-afa9-f5f4ee1f170e)

3) Open je webbrowser en geef het volgende in je URL-balk:
localhost:8080 en vervoledig de configuratie van je website.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/61fccf67-ff75-49e8-af49-ac351229e2c4)


4) Kies voor MySQL bij Database type. Geef de database naam, username en password op dat je hebt gebruikt om deze aan te maken.

5) Bij advanced options, geef de naam van de container naam van MySQL.

6) Installeer vervolgens Drupal  en kies voor een e-mailadres, username en password voor je site.
Je kan ook je regionale instellingen aanpassen (land en tijdzone).

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/49e1d9d1-ab68-49d1-8ef9-5b59ee9d64c0)




BRON(NEN):
https://www.youtube.com/watch?v=33K78rUWX0o&ab_channel=D4Drupal 



## CV PAGINA

1. Klik op 'Inhoud'.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/109e4907-eb82-4344-8172-f89a2ae8590c)


2. Klik op 'Inhoud toevoegen'.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/b8d729e1-b53b-417b-8608-a69b92b26517)


3. Klik op 'Eenvoudige pagina'.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/6ab02385-a1db-4112-a587-bf48c5ee4856)


4. Geef je pagina een gepaste titel en voeg inhoud toe aan je pagina. Als je een voorbeeld wilt van je website, kan je klikken op de knop 'Voorbeeldweergave' onderaan. Als je klaar bent met je pagina, klik je op opslaan.


![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/5607e339-a76f-4e80-bbcd-c3f7dea545de)


5. Als je vanboven op 'Inhoud' klikt, vind je allerhande info over ja pagina. Hierin kan je navigeren naar ja pagina door op de titel te klikken. Ook kan je eventuele bewerkingen uitvoeren.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/a0b3a99c-d18f-4634-87e6-0ec408929df3)


Enkel de stappen voor het aanmaken van een CV konden worden gedocumenteerd. Men zou hier een thema voor kunnen gebruiken in plaats van deze zelf aan te maken. Jammer genoeg heeft Drupal een zeer beperkt aantal thema's voor een CV. De enkele die beschikbaar zijn draaien alleen maar op verouderde versies van Drupal.




# MONGODB

## Inleiding tot MongoDB:

MongoDB is een populaire non-relational document database.
Informatie wordt opgeslagen in documenten. Enkele voorbeelden van deze formaten zijn JSON, YAML, BSON
Ieder object wordt geplaatst in een apart document. In tegenstelling tot een realtionele database waar elk object in  dezelfde tafel wordt geplaatst.

MongoDB is zeer flexibel. Bij de wijziging van een veldnaam wordt niet de gehele relationele integriteit van de database verpest. Dit is wel het geval bij een relationele database.

Een instantie van een MongoDB databse bevat collection. Dit zijn documents die de informatie van een record bijhouden in bv. een JSON-formaat. Dit maakt gebruik van key-value/field-value pairs om de data op te slaan. De fields zijn uniek binnen document maar kunnen ook voorkomen in andere documenten (bv. name, age, city, etc..) een value is de waarde dat wordt gegeven aan deze field (bv. lars, 23, aarschot). Deze kunnen ook voorkomen in een ander document maar zijn bedoeld voor een bepaalde record te karakteriseren.


## Opzetten van een MongoDB database

1) Open je terminal op je computer

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/2c885e29-e1b7-417b-be0b-350c75ece218)



2) Geef de volgende command in om een container te runnen met de MongoDB image:
> docker run -d --name (naam van je database) \
> -e MONGO_INITDB_ROOT_USERNAME=(je username) \
> -e MONGO_INITDB_ROOT_PASSWORD=(je wachtwoord) \
> -p 27017:27017 -v (naam van je volume):/data/db  \
> mongo:7.0


De reden waarom er hier een volume wordt toegevoegd is omdat je data anders verloren gaat als je je database sluit. Door het toevoegen van een volume blijft deze info bewaart en kan je deze opvragen als je je database herstart.


![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/50df5a49-31d0-4c41-8558-bea0a3f7a003)



3) Kijk na of de container aan het runnen is door 'docker ps' in te geven in je terminal.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/12243cc1-e8bc-4012-8168-331f9baacb36)


4) Open Visual Studio Code en installeer en activeer de MongoDB for VS Code extension

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/eb298bcf-ac04-4fb8-be71-195ca1d8d931)


5) Het logo van MongoDB zal verschijnen langs de zijkant, klik hierop en selecteer 'Add Connection'. Indien je al reeds een connection hebt gemaakt in een vorig project, kan je op het plusteken klikken.


6) Hier kan je kiezen om te connecteren met een connection string of met een open form.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/f705123a-69d3-4024-87ad-10de9afec64c)

7) Als je kiest voor open form, zorg ervoor dat in de tab 'General' de hostnaam 'localhost' is en de poort overeenkomst met diegene voor de Docker container (in dit geval, 27017)

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/573c5138-dcb7-43af-b93a-4cc1530eeab8)


8) In de tab 'Authentication', geef de username en password op dat je hebt gekozen voor de container. Klik daarna op 'Save & Connect'.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/0ee37776-a4ca-437a-bafd-ea9b78765408)




9) Als je dit hebt gedaan, verschijnen er drie databases langs de zijkant: 'admin','condif' en 'local'.

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/bd7d30eb-940c-4eaf-b51f-6e0103674947)


10) Open een nieuwe file binnen Visual Studio Code en maak een docker-compose.yml file aan.

11) Plaats deze code in de docker-compose.yml file:

>version: "3.8"
>services:
>  mongo:
>    image: mongo:7.0
>    environment:
>      MONGO_INITDB_ROOT_USERNAME: mongoadmin
>      MONGO_INITDB_ROOT_PASSWORD: root
>    ports:
>      - 27017:27017
>    volumes:
>      - mongodata:/data/db
>volumes:
>  mongodata:
>    driver: local

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/82bb0fe0-4c45-40ef-bc27-018547273dbc)



12) In je terminal, navigeer naar de folder waarin de docker-compose.yml zich bevindt en voer de volgende command uit:
docker compose up -d

![afbeelding](https://github.com/Lars19772000/it-landscape/assets/55390608/54eedb5c-8fcb-4b38-b7c1-bb8c11bd857d)


BRON(NEN):
https://www.youtube.com/watch?v=gFjpv-nZO0U&ab_channel=ScriptBytes


