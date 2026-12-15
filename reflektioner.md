# Reflektioner

## Uppgift 1
Uppgift 1 innebär att installera en NFS-server samt ge två klienter tillgång till denna, för att dessa ska kunna dela filer med varandra, vilket kräver tre individuella VM:ar. En tanke var att endast skapa en klient-VM, göra hela setupen och sedan klona Klient 1 som Klient 2, för att slippa göra setupen från "scratch" igen. Dock hade detta inte fungerat på en riktig arbetsplats, där ansätllda redan har en dator med alla dess filer. Installationen hade alltså behövt göras individuellt på varje anställds dator. Jag valde alltså att individuellt skapa VM:ar och göra all set-up på respektive VM, för att simulera en riktig situation.

## Uppgift 2
Uppgift 2 skedde i stort sett precis som när vi övade under lektionstillfället. Värt att tänka på här var att de tilldelade IP-adresserna inte fick vara "192.168.56.1", då "1" är min hostdator. 

## Uppgift 3
För labben valde jag att skriva ```nfs_client_net=192.168.56.0/24``` i ```inventory.ini``` för att underlätta arbetet. I en verklig arbetsmiljö skulle detta antagligen vara för öppet och osäkert, och istället hade antagligen hela IP-adresser skrivits in i filen, ur en säkerhetssynpunkt. 

## Uppgift 4
#### 1. Klienter
När jag kopierade ```vagrantfile``` valde jag att behålla de två klienterna. Detta är egentligen onödigt i och med att uppgiften endast innebar att skapa fildelning mellan en Linuxbaserat NFS-server och en Windowsmaskin, men min tanke var att kunna prova om Linux till Linux-delningen fortfarande fungerade.

#### 2. Brandvägg
I en normal arbetssituation finns det alltid en brandvägg att jobba kring, men i denna labb valde jag att behålla brandväggen ```disabled``` då detta endast är en övning. I verkliga livet ska brandväggen vara ```enabled```, och vi bör släppa igenom varje tjänst vi arbetar med. Hade vi gjort detta för Uppgift 4 hade det sett ut som följande:

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
sudo systemctl enable --now smb
```