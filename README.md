# Fildelaren - CorpIT
Nike Törnros
DBAD26

Länk till [videogenomgång](https://youtu.be/TtJw2Vetiho)

## Inledning
Syftete med denna labb är att skapa och konfigurera en NFS-server samt dess klienter med olika arbetsmetoder.
##### Uppgift 1: NFS-server och Linuxklienter
##### Uppgift 2: Spinna VM:ar med Vagrant
##### Uppgift 3: NFS-server med Ansible
##### Uppgift 4: Fildelning Linux <--> Windows

## Struktur
I detta repo finner du 4 mappar, varje mapp tillhör respektive uppgift. I mapparna finns detaljerad dokumentation; ```uppgift_x.md``` samt dess relevanta filer.

### Uppgifterna
## Uppgift 1:
Tre VM:ar klonades från tidigare använt VM och begränsades till dess mest basala form, då dessa endast kördes headless utan GUI. Respektive VM konfigurerades så att det går att SSH:a in i maskinen. Varje maskin krymptes även, då dessa tog stor plats på hostdatorn, samt fick nya användarnamn tilldelade sig. 

Efter ovan set-up installerades NFS-utils på samtliga maskiner och brandväggen öppnades för denna. Servern konfigurerades och respektive klient fick den delade mappen mountad. Här ställde vi även in group sharing, istället för att ge alla filer 777-access. 

## Uppgift 2:
Tre maskiner spinnades upp med Vagrant, se ```Vagrantfile``` för fullständig kod. Även dessa maskiner begränsades i och med det basala användningsområdet. Efter konfiguration kan vi SSH:a in i maskinerna och använda dem precis som vilken VM som helst.

![vagrant_status](/uppgift_2/images/vagrant_status.png)

## Uppgift 3:
För att slippa manuellt installera NFS på varje maskin automatiserades denna process med hjälp av Ansible. Här skapade vi tre filer som installerar och konfigurerar våra VM:ar.

```Vagrantfile```: Skapar våra VM:ar, precis som i Uppgift 2.
```nfsl.yaml```: Playbook, listar vad som ska göras och i vilken ordning, här för att konfigurera NFS. 
```inventory.ini```: Informerar Ansible om hur VM:arna nås.

Då Ansible endat fungerar i Unix-baserade system användes WSL i PowerShell, då detta låter oss arbeta i en Linuxmiljö direkt i terminalen. 

![wslversion](/uppgift_3/images/wsl_version.png)

![playbook](/uppgift_3/images/playbook1.png)

## Uppgift 4:
CorpIT har inte helt gått över till Linux utan kör fortfarande delvis Windows. För att kunna dela filer mellan får Linuxserver och en Windowsenhet krävs programmet Samba. Här använde jag LLM-verktyget Claude för hjälp med att installera Samba på min Win11-hostdator. Sammanfattningsvis användes exakt samma Vagrant set-up som i Uppgift 3, varpå Samba installerades i servern. Efter konfiguration och mindre felsökning går det nu att dela filer mellan Linuxservern och Win11-datorn.

I Windows:

![servershowcase1](/uppgift_4/images/server_showcase1.png)

I NFS-server (Linux);

![servershowcase2](/uppgift_4/images/server_showcase2.png)
