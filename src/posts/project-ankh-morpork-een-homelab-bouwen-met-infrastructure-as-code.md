---
title: Project Ankh-Morpork een homelab bouwen met Infrastructure as Code
date: 2026-12-30
layout: post.njk
tags: posts
excerpt: Het begon allemaal vrij onschuldig. Met een nieuwe SSD voor mijn homeserver.
image: /images/posts/Ankh-Morpork-op-een-moederbord.png?v=2
---

# Project Ankh-Morpork: een homelab bouwen met Infrastructure as Code

_Of hoe mijn homeserver langzaam veranderde in een Infrastructure as Code-platform._

Het begon allemaal vrij onschuldig. Met een nieuwe SSD voor mijn homeserver. Een HP EliteDesk 800 G3 Mini, waarop Ubuntu draaide met een inmiddels behoorlijk uit de hand gelopen verzameling Docker-containers.

Home Assistant, fotobeheer, documentmanagement, mijn boeken- en platenverzameling, een identityprovider, een reverse proxy en allerlei andere applicaties. Allemaal bijzonder nuttig natuurlijk. Althans, dat houd ik mezelf voor.

Het werkte allemaal prima. Maar als morgen mijn SSD zou overlijden, had ik een serieus probleem. Niet alleen vanwege de data, maar vooral omdat een aanzienlijk deel van de kennis over de inrichting van mijn server zich op een nogal onbetrouwbare locatie bevond: in mijn hoofd.

Een nieuwe SSD leek me een mooie aanleiding om dat eens anders aan te pakken.

## Welkom in Ankh-Morpork

In plaats van opnieuw Ubuntu te installeren, koos ik voor Proxmox. Daarmee kon ik mijn fysieke server opdelen in verschillende virtuele machines en containers, ieder met een eigen verantwoordelijkheid.

En omdat een beetje infrastructuur natuurlijk ook een naam nodig heeft, werd het Project Ankh-Morpork. Vernoemd naar de stad uit de Discworld-boeken van Terry Pratchett.

Hex, de enigszins merkwaardige computer van de Unseen University, werd mijn Docker-platform. Ridcully kreeg de verantwoordelijkheid voor Home Assistant. Voor toekomstige onderdelen reserveerde ik alvast de namen Librarian, Vimes en Vetinari.

Een naming convention is tenslotte ook een vorm van architectuur.

```mermaid
flowchart TB
    HW["HP EliteDesk 800 G3 Mini"]
    P["Ankh-Morpork<br/>Proxmox"]
    HW --> P

    P --> H["Hex<br/>Ubuntu VM"]
    P --> R["Ridcully<br/>Home Assistant OS"]
    P -.-> L["Librarian<br/>Backup"]
    P -.-> V["Vimes<br/>Observability"]
    P -.-> K["Vetinari<br/>Kubernetes"]

    H --> D["Docker + Komodo"]
    D --> A["26 applicatiestacks"]
    R --> I["Zigbee / Matter / IoT"]

    classDef future stroke-dasharray: 5 5,fill:#eeeeee,color:#555555
    class L,V,K future
```

## GitHub: van geheugen naar geweten

Een van de belangrijkste uitgangspunten van het project werd dat de inrichting van mijn infrastructuur niet langer uitsluitend op de server zelf mocht staan.

Daarvoor maakte ik een private repository op GitHub.

Hierin komen de configuratie van mijn infrastructuur, de installatie van de virtuele machines, de Docker Compose-bestanden, de applicatieconfiguratie en de documentatie samen.

Wijzigingen doe ik via branches en pull requests. Niet omdat er thuis een Change Advisory Board op me zit te wachten, maar omdat ik wil kunnen zien wat ik verander, waarom ik het verander en hoe ik eventueel terug kan.

Bovendien blijkt een pull request een uitstekend middel om jezelf nog even te laten nadenken voordat je iets stukmaakt.

## SOPS en age: geheimen in Git

Er is natuurlijk een goede reden waarom je niet zomaar je volledige configuratie in Git zet: wachtwoorden, API-keys, tokens en andere secrets.

Daarvoor gebruik ik SOPS, in combinatie met age.

SOPS versleutelt mijn secrets voordat ze in Git terechtkomen. Age verzorgt de onderliggende encryptie. Met de juiste private key kan ik de secrets tijdens het uitrollen van mijn infrastructuur weer ontsleutelen.

Daarmee kan ik ook mijn secrets versiebeheer geven, zonder ze leesbaar in mijn repository op te slaan.

Die private key moet ik uiteraard wel ergens anders veilig bewaren. Een sleutel die uitsluitend op de server staat die je ermee wilt herstellen, is een vrij waardeloze sleutel.

## OpenTofu: de infrastructuur beschrijven

Met OpenTofu beschrijf ik de gewenste inrichting van mijn infrastructuur.

Niet meer inloggen op Proxmox, wat vinkjes zetten, een virtuele machine aanmaken en vervolgens vergeten welke instellingen ik precies heb gebruikt.

Het idee is dat ik in code vastleg welke virtuele machines en containers ik nodig heb, hoeveel geheugen ze krijgen, welke opslag ze gebruiken en hoe ze worden aangesloten op het netwerk.

OpenTofu houdt bij welke infrastructuur het beheert en kan bepalen welke wijzigingen nodig zijn om de gewenste situatie te bereiken.

De remote state wordt opgeslagen in Cloudflare R2, buiten mijn eigen fysieke server.

Ook hier geldt dat de volledige reproduceerbaarheid nog moet worden aangetoond. Maar het fundament ligt er.

## Ansible: van een lege machine naar een platform

Een virtuele machine is natuurlijk nog geen bruikbare server.

Daar komt Ansible om de hoek kijken. Met Ansible beschrijf ik hoe mijn machines moeten worden ingericht.

Denk aan packages, firewallregels, Docker, directories, rechten, configuratiebestanden en het beschikbaar stellen van ontsleutelde secrets.

Waar OpenTofu zich bezighoudt met de infrastructuur, houdt Ansible zich bezig met de inrichting ervan.

Uiteindelijk wil ik een lege Ubuntu-machine kunnen aanwijzen, Ansible draaien en daar een volledig ingericht Docker-platform aan overhouden.

Zonder een avond lang commando's uit oude notities of ChatGPT-gesprekken te hoeven vissen.

## Komodo: de applicatielaag

Voor het beheer van mijn Docker-containers gebruik ik Komodo.

Komodo geeft me inzicht in mijn applicaties, de status van containers, logs en beschikbare updates. Maar het interessante gedeelte is Resource Sync.

Daarmee kan ik ook de configuratie van Komodo zelf, voor zover het de beheerde applicaties betreft, declaratief vastleggen in Git.

Inmiddels staan alle 26 applicatiestacks en drie geplande Actions in Git. Ook de geïnventariseerde secrets zijn versleuteld opgeslagen.

Een wijziging aan een applicatie begint daarmee in principe in mijn repository, niet meer met wat geklik in een webinterface.

Dat betekent overigens niet dat iedere merge automatisch tot een deployment leidt. Ik wil voorlopig zelf bepalen wanneer een wijziging daadwerkelijk wordt uitgerold.

Er wonen hier meer mensen dan alleen de beheerder van de infrastructuur. Die hebben over het algemeen weinig belangstelling voor de technische elegantie van een deployment als daardoor de verlichting niet meer werkt.

```mermaid
flowchart TB
    M["Martin"]
    M --> PR["Branch & Pull Request"]
    PR --> G["GitHub Repository"]

    G --> T["OpenTofu"]
    G --> A["Ansible"]
    G --> K["Komodo Resource Sync"]
    G --> S["SOPS + age<br/>Encrypted secrets"]

    T --> P["Proxmox<br/>Virtuele infrastructuur"]
    T --> R2["Cloudflare R2<br/>Remote state"]

    P --> A
    S --> A

    A --> H["Ingericht Ubuntu-platform"]
    H --> C["Komodo"]
    K --> C
    C --> D["Docker Compose"]
    D --> AP["Applicaties"]
```

## Wie beheert de beheerder?

Na 32 pull requests waren alle 26 stacks declaratief vastgelegd.

Allemaal?

Nou ja, bijna.

Komodo zelf moet natuurlijk ook ergens draaien. En Komodo verantwoordelijk maken voor de installatie van Komodo lijkt me een recept voor een interessant kip-eiprobleem.

Daarom wordt de installatie van Komodo uiteindelijk onderdeel van mijn Ansible-configuratie.

OpenTofu maakt de machine aan. Ansible richt de machine in en installeert Komodo. Komodo leest vervolgens de applicatieconfiguratie uit Git en kan de applicaties uitrollen.

Iedere laag heeft daarmee een eigen, duidelijk afgebakende verantwoordelijkheid.

## En nu?

Het platform draait. De applicaties werken. Home Assistant doet zijn ding. De grootste migratie is achter de rug.

Maar er is nog genoeg te doen.

De komende tijd wil ik de resterende hostconfiguratie declaratief maken, mijn backupstrategie verbeteren en vooral daadwerkelijk testen of ik de volledige omgeving opnieuw kan opbouwen.

Daarna volgen centrale monitoring, verdere automatisering van security en updates en, als ik voldoende geheugen heb, een kleine Kubernetes-omgeving om mee te experimenteren.

Niet omdat ik Kubernetes thuis nodig heb. Maar omdat ik het leuk vind.

```mermaid
flowchart LR
    G["GitHub<br/>Configuratie"]
    S["SOPS<br/>Encrypted secrets"]
    B["Librarian<br/>Data backups"]
    K["Recovery keys<br/>Veilig buiten de server"]

    G --> R["Recovery"]
    S --> R
    B --> R
    K --> R

    R --> N["Nieuwe server"]
    N --> A["Hersteld Ankh-Morpork"]
```

## Waarom eigenlijk?

Voor een homeserver is dit allemaal natuurlijk behoorlijk overdreven.

Ik had ook gewoon Ubuntu op die nieuwe SSD kunnen installeren, Docker erop kunnen zetten en verder kunnen gaan met mijn leven.

Maar het leuke van een homelab is dat je dingen kunt uitproberen zonder businesscase, stuurgroep of projectbudget. Je kunt experimenteren, fouten maken en ontdekken hoe verschillende technieken elkaar aanvullen.

En ondertussen bouw je iets waar je daadwerkelijk iedere dag gebruik van maakt.

Het begon met een SSD.

Inmiddels ben ik stadsarchitect van Ankh-Morpork.

GNU Terry Pratchett.