# Uppgift 4 - Samba
## 1. Introduktion
I tidigare Uppgifter har vi konfigurerat en NFS-server som fungerar mellan två Linuxbaserade system. CorpIT har inte gått över till Linux, utan kör fortfarande med Windows. En Linuxklient nåt den delade mappen via NFS, men eftersom Windows ej förstår NFS utan använder protokollet SMB måste en alternativ lösning användas. Här använde jag Samba och LLM-verktyget Claude för att konfigurera fildelning mellan vår Linuxserver och min Win11-hostdator. 

Jag valde att kopiera ```vagrantfile```, ```nfs.yaml``` och ```inventory.ini``` från Uppgift 3, då dessa fungerar för mitt ändamål. Jag behöll IP-adresserna som demsamma, då mina maskiner från Uppgift 3 inte kommer köras samtidigt som maskinerna i Uppgift 4. Jag valde även att behålla klienterna, utifall att jag vill prova om fildelning fungerar mellan Linuxklient och Linuxserver.

## 2. Vagrant set-up
### 2.1 Vagrant och SSH-problem
Precis som tidigare körs ```vagrant up``` och ```ansible-playbook -i inventory.ini nfs.yaml```. Tre nya VM:ar skapas i Virtualbox. 
Här stötte jag på problem, Ansible hittar inte SSH-nyckeln som ```inventory.ini``` pekar på, och om vi kikar på ```~/.ssh/config``` ser vi att namnen inte stämmer. Jag är osäker på varför detta problem uppstod.

![ssh_issue](/uppgift_4/images/ssh_issue.png)

För att komma vidare döper jag om den gamla filen och ersätter den med en ny:
```bash
mv ~/.ssh/config ~/.ssh/config.old
```

Jag kan nu konfigurera mina SSH-nycklar på nytt, med samma metod som i Uppgift 3.

```bash
cp .vagrant/machines/fildelare-nfs-server/virtualbox/private_key ~/.ssh/nfs_server_key
cp .vagrant/machines/fildelare-client-1/virtualbox/private_key ~/.ssh/nfs_client_1_key
cp .vagrant/machines/fildelare-client-2/virtualbox/private_key ~/.ssh/nfs_client_2_ey
chmod 600 ~/.ssh/nfs_server_key ~/.ssh/nfs_client_1_key ~/.ssh/nfs_client_2_key
```
### 2.2 Playbook
Vi kör återigen ```ansible-playbook -i inventory.ini nfs.yaml``` och får nedan resultat efter slutförd konfiguration. 

![setup1](/uppgift_4/images/setup1.png)

## 3. Samba
### 3.1 Installation
För att installera Samba i servern SSH:ar jag in i den, precis som vi gjort tidigare. 

![setup2](/uppgift_4/images/setup2.png)

Väl inne i servern är vi redo att installera Samba. Här väljer jag även ett lösenord. 

```bash
sudo dnf install -y samba
sudo smbpasswd -a vagrant
```

### 3.2 Config
Vi måste ändra lite i Sambas konfigurationsfil för att skapa en delad mapp. Jag provar:

```sudo vim /etc/samba/smb.conf```

Men inser att vi inte har vim på vår väldigt basic VM! För att komma runt detta kör jag följande command, vilket stoppar in vår textrad längst ner i ```smb.conf```:

```bash
sudo tee -a /etc/samba/smb.conf > /dev/null <<'EOF'

[share]
   path = /srv/nfs/shared
   read only = no
   valid users = vagrant
EOF
```

-a = Raderna läggs till sist i filen, där de hör hemma. 

### 3.3 Brandvägg
Normalt behöver en brandvägg öppnas för att släppa igenom denna typ av trafik. Jag kör:
```bash
sudo setsebool -P samba_export_all_rw on
sudo firewall-cmd --permanent --add-service=samba
```

Här inser jag att brandväggen inte är enablad alls, och jag väljer att fortsätta utan djupare felsökning, då detta endast är en labb i en skolmiljö. 

### 3.4 Pingtest
Med ```ping``` kan vi i Powershell se att hostdatorn får kontakt med Linux-VM:en:

![setup3.png](/uppgift_4/images/setup3.png)

### 3.5 Ihopkoppling
För att komma åt mappen i min hostdators GUI skrivs ```\\192.168.56.90\share``` in i utforskaren. Här får jag dock ytterliggare problem med ihopkopplingen, se bild.

![connection_issue1](/uppgift_4/images/connection_issue1.png)

Jag kör ```systemctl status smb``` i servern och inser att Samba aldrig slogs igång. För att starta Samba:
```bash
sudo systemctl enable --now smb
```

När jag återigen provar ```\\192.168.56.90\share``` får hostdatorn kontakt med servern och inloggning sker med användarnamnet "vagrant" samt det lösenord vi skapade tidigare

![login1](/uppgift_4/images/login1.png)

Jag skapar filen ```test.txt```för att se över att allt fungerar som det ska. 

![server_showcase1](/uppgift_4/images/server_showcase1.png)

Vi kan även se att filen dyker upp, SSH:ad in i Linuxservern:

![server_showcase2](/uppgift_4/images/server_showcase2.png)

Vi kan även skapa en fil i Linuxservern, vilken dyker upp i vår hostdator.

![server_showcase3](/uppgift_4/images/server_showcase3.png)

## 4. Sammanfattning
Sammanfattat, vi har likt uppgift 3 spunnit upp VM:ar och konfigurerat en NFS-server med flera klienter. För att kunna dela servern till en Windowsmaskin krävs vidare konfiguration, vilket här gjordes med Samba. Efter konfiguration kan filer skapas och delas med både Windowsmaskiner och Linuxmaskiner.