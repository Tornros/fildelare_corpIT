# Uppgift 1

## 1. Klona VM
För att slippa installera 3 VM:ar från grunden valde jag att klona min tidigare existerande VM och justera denna baserat på denna uppgifts krav. Kloningen gjordes med verktyget _VBoxManager_, här med alias “vbox”.

```ruby
vbox clonevm DBA26-Linux-demo --name <linuxlab_nfs_server/ linuxlab_client_x> --register
```

Eftersom vi endast kommer köra respektive VM headless sänker jag respektive VM:s specifikationer.

```ruby
vbox modifyvm <vm-name> --memory 1024 --cpus 1 --vram 16
vbox modifyvm <vm-name> --graphicscontroller vmsvga --accelerate3d off
```

## 2. SSH-setup
Jag vill kunna SSH:a in i mina VM:ar för att arbeta med dem. Efter att ha kollat respektive VM:s IP-adress, genom att köra ```ip a``` i GUI-terminalen, upptäcker jag att varje VM har samma IP-adress. För att komma runt detta, I _Oracle VirtualBox Manager_: Settings → Expert → Network → Update MAC Address.

VM:ens nya MAC-adress genererar en ny IP-adress, då routern uppfattar den nya MAC-adressen som en ny enhet, och därför tilldelar denna en ny IP-adress.

I hostdatorn uppdaterar jag ~/.ssh/config och lägger till respektive VM. Jag ger även maskinerna enklare titlar, _nfsserver_, _client1_ och _client2_, för att slippa skriva ut hela namnet:

```ruby
Host <VM-name>
        HostName 192.168.1.<000>
        User nike
        Port 22
```

## 3. Krympa VM
De tre klonade VM:arna tar stor plats på min hostdator och därför valde jag att krympa dessa så gott som möjligt. Första steget var att ta bort Podman, då denna tar upp mycket plats. Jag SSH-ar headless in i respektive maskin och kör:

```ruby
podman system prune -a --volumes -f
```

VM:en tar fortfarande mycket plats eftersom den inte krymper av sig självt när filer raderas. Här tog jag delvis hjälp av AI-verktygt Claude, då jag aldrig gjort detta tidigare. Jag kör följande script i min host för att få en överblick av respektive maskins virtuella hårddisk.

För att hitta respektive VM:s hårddisk:
```ruby
vbox list hdds
```
För att visa information kring respektive disk:
```ruby
vbox showmediuminfo disk <UUID>
```

I respektive virtuell maskin kör jag följande, vilket skapar en fil fylld med nollor, vilken skriver över gamla skräpfiler och växer tills disken är full:

```ruby
sudo dd if=/dev/zero of=/zerofil bs=1M status=progress
```
Raderar “nollfilen” vi precis skapade och stänger ner maskinen:
```ruby
sudo rm /zerofil
sudo poweroff
```

I hostmaskinen körs följande, .vdi-filen gås igenom och alla block som bara innehåller nollor tas bort, vilket krymper filen i min host:
```ruby
vbox modifymedium disk "C:\Users\niket\VirtualBox VMs\linuxlab_<VM_name>\linuxlab_<VM_name>.vdi" --compact
```

## 4. Ändra username

För att undvika att det står “nike” överallt uppdaterar jag användarnamnen på respektive maskin. Här använde jag Claude för att dubbelkolla att mina commands stämde, innan jag körde dem. Inloggad som nike på respektive VM kör jag följande, vilket skapar en tillfällig användare, _tempadmin_, för att kunna göra ändringen. 
```ruby
sudo useradd -m -G wheel tempadmin
sudo passwd tempadmin
```

Loggar ut som nike, loggar in som tempadmin med SSH (tempadmin@192.168.1.<000>) och kör följande. Detta stoppar eventuella processer som “nike” kör, ändrar namn till “admin” i NFS_servern, och “bob” respektive “kevin” i klientmaskinerna, samt flyttar hemmappen:
```ruby
sudo pkill -u nike
sudo usermod -l <nytt_namn> nike
sudo groupmod -n <nytt_namn> nike
sudo usermod -d /home/admin -m <nytt_namn>
```

Inloggad som den nya användaren tas hjälpanvändaren bort:
```ruby
sudo userdel -r tempadmin
```

När jag startade VM:en med GUI upptäckte jag att det fortfarande stod "nike" på inloggningsskärmen. Usermod -l byter bara användarnamnet, så kommentarsfältet var oförändrat. För att fixa detta ändrade jag kommentarsfältet i ```/etc/passwd```:

```ruby
sudo usermod -c "admin" admin
sudo reboot
```

Slutligen uppdateras ```~/.ssh/config``` i hostdatorn för att spegla de nya användarnamnen. 

## 5. NFS installation

För att installera och mounta NFS-servern följde jag stegen presenterade i 09_NFS samt mina anteckningar från lektionstillfället. Här hade jag eventuellt kunnat göra hela installationen på client_1 och sedan klona VM:en för att slippa göra installationen igen på client_2, men i "verkliga livet" hade detta inte funkat då personalen redan har sin dator.

### Server
NFS-utils installeras och aktiveras på linuxlab_nfs_server:
```ruby
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```

En delad mapp skapas och ägarskapet ändras:
```ruby
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```

För att ge samtliga klienter tillgång till mappen läggs deras respektive IP-adress till i ```/etc/exports```:
```ruby
#Client 1
/srv/nfs/share 192.168.1.106/24(rw,sync,no_subtree_check)
#Client 2
/srv/nfs/share 192.168.1.247/24(rw,sync,no_subtree_check)
```

Ändringarna sparas genom att exportera med följande commands:
```ruby
sudo exportfs -ra
sudo exportfs -v
```

För att brandväggen inte ska stoppa överföringarna måste NFS tillåtas. Jag öppnar brandväggen för NFS:
```ruby
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
```

### Klient
Vi har två klienter, efter att ```nfs-utils``` har installerades görs följande steg på respektive VM:
```ruby
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs <server_ip>:/srv/nfs/share /mnt/nfs/share
```

För att göra våra ändringar permanenta lägger vi till vår NFS-servers IP-adress i /etc/fstab: 
```ruby
192.168.1.167:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0
```

### Group sharing
Vi vill undvika att ge alla filer 777-access, istället använder vi oss av en gemensam grupp. Våra användare läggs till i gruppen och får rätt att skriva filer. Personer som ej är med i gruppen får bara läsa. På både servern och respektive klient körs följande kommandon:
```ruby
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers <your-user>
```
*Notering: <your-user> = användaren på den aktiva maskinen.*

I servern kör vi följande kommandon. Detta skapar gruppen ```nfsusers```, lägger till gruppen i vår skapade mapp ```/srv/nfs/share``` och ger ägare och grupp fullständiga rättigheter (rwx). Övriga får endast läsrättigheter, (r-x). 

```ruby
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share    
sudo chmod g+s share
```

Vi kan nu ta del av filer som skapas eller flyttas in i vår delade mapp ```/srv/nfs/share```! 
