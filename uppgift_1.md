# Uppgift 1

## 1. Klona VM
För att slippa installera 3 VM:ar från grunden valde jag att klona min tidigare existerande VM och justera denna baserat på denna uppgifts krav. Kloningen gjordes med verktyget *VBoxManage*, här med alias “vbox”.

```
vbox clonevm DBA26-Linux-demo --name <linuxlab_nfs_server/ linuxlab_client_x> --register
```

Eftersom vi endast kommer köra respektive VM headless sänker jag respektive VM:s specifikationer.

```
vbox modifyvm <vm-name> --memory 1024 --cpus 1 --vram 16
```

## 2. SSH-setup
Jag vill kunna SSH:a in i mina VM:ar för att arbeta med labben. Efter att ha kollat respektive VM:s IP-adress, genom att köra ```ip``` a i GUI-terminalen, upptäcker jag att varje VM har samma IP-adress. För att komma runt detta, I Oracle VirtualBox Manager: Settings → Exptert → Network → Update MAC Address.

VM:ens nya MAC-adress genererar också en ny IP-adress, då routern uppfattar den nya MAC-adressen som en ny enhet, och därför tilldelar denna en ny IP-adress.

I hostdatorn uppdaterar jag ~/.ssh/config och lägger till respektive VM i följande modell. Jag ger även maskinerna enklare titlar, nfsserver, client1 och client2, för att slippa skriva ut hela namnet:

```
Host <VM-name>
        HostName 192.168.1.<000>
        User nike
        Port 22
```

## 3. Krympa VM
De tre klonade VM:arna tar stor plats på min hostdator och därför valde jag att krympa dessa så gott som möjligt. Första steget var att ta bort Podman, då denna tar upp mycket plats. Jag SSH-ar headless in i respektive maskin och kör:

```
podman system prune -a --volumes -f
```

VM:en tar fortfarande mycket plats eftersom den inte krymper av sig självt när filer raderas. Här tog jag delvis hjälp av AI-verktygt Claude, då jag aldrig gjort detta tidigare. Jag kör följande script i min host för att få en överblick av respektive maskins virtuella hårddisk.
```
VBoxManage list hdds
VBoxManage showmediuminfo disk <UUID>
```
I respektive virtuell maskin kör jag:

```
sudo dd if=/dev/zero of=/zerofil bs=1M status=progress
```
Skapar en fil fylld med nollor, vilken skriver över gamla skräpfiler och växer tills disken är full.

```
sudo rm /zerofil
sudo poweroff
```
Raderar “nollfilen” vi precis skapade och stänger ner maskinen.

I hostmaskinen:
```
VBoxManage modifymedium disk "C:\Users\niket\VirtualBox VMs\linuxlab_<VM_name>\linuxlab_<VM_name>.vdi" --compact
```
.vdi-filen gås igenom och alla block som bara innehåller nollor tas bort, vilket krymper filen i min host.

## 4. Ändra username

För att undvika att det står “nike” överallt uppdaterar jag användarnamnen på respektive maskin. Här använde jag Claude för att dubbelkolla att mina commands stämde, innan jag körde dem. Inloggad som nike:
```
sudo useradd -m -G wheel tempadmin
sudo passwd tempadmin
```
Skapar tillfällig användare, tempadmin, för att kunna föra ändringen. Loggar ut som nike, loggar in som tempadmin med SSH.

```
sudo pkill -u nike
sudo usermod -l <nytt_namn> nike
sudo groupmod -n <nytt_namn> nike
sudo usermod -d /home/admin -m <nytt_namn>
```
Stoppar eventuella processer som “nike” kör, ändrar namn till “admin” i NFS_servern, och “bob” respektive “kevin” i clientmaskinerna, samt flyttar hemmappen. 
```
sudo userdel -r tempadmin
```
Inloggad som den nya användaren tas hjälpanvändaren bort. 

