# Uppgift 3 - Ansible

## 1. Introduktion
Vi har tidigare installerat virtuella maskiner med vagrant, men vi vill även kunna konfigurera NFS med IaC, Infrastructure as Code och slippa manuellt göra installationen på varje maskin.

## 2. Set-up
### 2.1 Vagrantfile
För uppgift 3 används återigen Vagrant för att skapa och installera våra virtuella maskiner. Eftersom vi redan har en fullt fungerande Vagrantfile från Uppgift 2, återanvänder jag denna kod, med mindre justeringar. Det som ändras här är: 

```ruby
   config.vm.define "fildelare-nfs-server" do |s|
        s.vm.hostname = "fildelare-nfs-server"
        s.vm.network "private_network", ip: "192.168.56.90"
```

Respektive VM:s namn samt IP-adresser uppdateras. 

Övriga inställningar såsom VM:arnas begränsade kapacitet förblir samma, då dessa fortfarande fungerar väl för ändamålet. 

### 2.2 WSL i Powershell
Programmet Ansible fungerar bara i Unixbaserade system, såsom MacOS, Android och Linux, alltså inte i min Windows 11-hostdator. För att komma runt detta installerar vi WSL (Windows Subsystem for Linux) med Ubuntu i Powershell, vilket låter oss arbeta i en Linuxmiljö direkt i vår terminal, här Powershell. 

Detta gjordes snabbt i Powershell med följande steg:

```wsl --install```

För att arbeta i WSL skriver vi helt enkelt ```wsl```. Vi är nu redo att köra Ansible. 

![wsl_version](/uppgift_3/images/wsl_version.png)

### 2.3 Ansible
Ansible låter oss konfigurera och automatisera redan existerande VM:ar över vårt nätverk, alltså Infrastructure as Code (IaC), vilket låter oss slippa manuellt installera och justera till exempel ```nfs-utils```. Ansible läser en Playbook (se avsnitt 2.5) och gör konfigurationer utifrån dennes specifikationer. Ansible installeras på den maskin vi styr ifrån, hostdatorn, här är det Ubuntu i WSL. Jag följde [Medium.com:s guide](https://medium.com/@redswitches/how-to-install-ansible-on-windows-1d26526fe40f) för installationen.

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
```

### 2.4 SSH-nycklar i Windows
Ansible ansluter till våra VM:ar med SSH och en privat nyckel, dock blockerar SSH detta, då detta är en nyckel som andra användare kan läsa. Vagrant skapar en egen privat nyckel per VM, vilka ligger i mappen ```.vagrant/machines/<VM-namn>/virtualbox/private_key```.

Först skapar vi mappen och kopierar in våra nycklar till WSL:s eget system:
```bash
mkdir ~/.ssh
cp .vagrant/machines/fildelare-nfs-server/virtualbox/private_key ~/.ssh/nfs_server_key
cp .vagrant/machines/fildelare-client-1/virtualbox/private_key ~/.ssh/nfs_client_1_key
cp .vagrant/machines/fildelare-client-2/virtualbox/private_key ~/.ssh/nfs_client_2_key
```

Sedan begränsar vi tillgången till dessa nycklar, så att endast ägaren kan läsa och skriva filen. 
```bash
chmod 600 ~/.ssh/nfs_server_key 
chmod 600 ~/.ssh/nfs_client_1_key
chmod 600 ~/.ssh/nfs_client_2_key
```

### 2.5 Playbook - nfs.yaml
Filen ```nfs.yaml``` är vår *playbook*, skriven i YAML, som beskriver det tillstånd våra VM:ar ska ha. Ansible läser denna genom WSL Ubuntu, ansluter med SSH till respektive maskin och kör uppgifterna, såsom “installera nfs-utils” och “öppna brandväggen”. Det är alltså här vi konfigurerar vår NFS-server och dess klienter. 

I koden hittar vi till exempel:

```yaml
name: configure /etc/exports
      ansible.builtin.lineinfile: 
        path: /etc/exports
        line: "{{ nfs_export_path }} {{ nfs_client_net }}(rw,sync,no_subtree_check)"
        create: true 
      notify: Re-export shares 
```

Här bollade jag med LLM-verktyget Claude. Till skillnad från hur koden skrevs under lektionstillfället, ```nfs_client_ip```, vill jag underlätta konfigureringen när flera klienter ska kopplas och ändrar denna variabel till ```nfs_client_net```. Detta justeras även i ```inventory.ini```, där vi istället för att definiera specifika IP-adresser skriver ```nfs_client_net=192.168.56.0/24```. Detta betyder att alla maskiner där de tre första talen är 192.168.56 räknas in i vårt nät och får montera vår delade mapp. 


### 2.6 inventory.ini
Inventory är Ansibles referensfil. Här informeras Ansible om vilka maskiner som ska styras, hur den ansluter till dessa samt även vilka variabler vår Playbook ska använda (såsom ```nfs_client_net```). 

Inventory.ini delar även in våra maskiner i två grupper, här ```[nfs_server]``` och ```[nfs_client]```. Detta informerar Ansible om vilka uppgifter som ska köras på vilka maskiner. Detta är av vikt då installationen för en server respektive klient ser lite annorlunda ut.

Inventoryn anger också hur Ansible ansluter med SSH: maskinernas IP-adresser, respektive SSH-nyckel och användaren vagrant


## 3. Körning
Vi är nu redo att skapa våra virtuella maskiner samt konfigurera vår NFS-server. 

### 3.1 Skapa VM:ar med Vagrant
Först måste våra maskiner skapas. I Powershell, placerade i vår mapp /users/<user>/repos/corpIT_fildelare/uppgift_3/ körs:

```bash
vagrant up
```
![vagrant_up1](/uppgift_3/images/vagrant_up1.png)

Efter några minuter är maskinerna installerade och redo när vi kikar i VirtualBox.

![vagrant_up2](/uppgift_3/images/vagrant_up2.png)

Vi kan prova att vi får kontakt med en maskin med:

```bash
vagrant ssh <vm_nam>
```
![vagrant_up3](/uppgift_3/images/vagrant_up3.png)

### 3.2 Köra playbook

Med maskinerna igång är vi redo att konfigurera vår NFS-server. Efter att ha startat WSL kör vi:

```bash
ansible-playbook -i inventory.ini nfs.yaml
```
Ansible “läser” alltså den playbook vi skapat, och utför konfigurationer på våra tre maskiner utifrån denna. När installationen är klar får vi en recap. Eftersom jag redan gjort installationen ser det ut som följande:

![playbook1](/uppgift_3/images/playbook1.png)

### 3.3 Testa server
Maskinerna är installerade och NFS-servern samt dess klienter är konfigurerade. För att testa att allt fungerar som det ska kan vi skapa filer i servern respektive klienterna för att se att den delade mappen uppdateras. 

SSH:ad in i servern, ```/srv/nfs/shared``` skapar vi några bilder.

![nfs_trial1](/uppgift_3/images/nfs_trial1.png)

SSH:ar vi in i klienten kan vi se bilderna i ```/mnt/nfs_shared``` och även skapa fler filer, vilka kommer dyka upp både i servern och vår andra klient:

![nfs_trial2](/uppgift_3/images/nfs_trial2.png)


## 4. Sammanfattning
Kortfattat, filer som skapas eller läggs i ```/srv/nfs/shared``` respektive ```/mnt/nfs_shared``` delas nu mellan server och kopplade klienter. Detta har vi åstadkommit genom att installera tre VM:ar med Vagrant, vilka sedan konfigurerades med Ansible. 
