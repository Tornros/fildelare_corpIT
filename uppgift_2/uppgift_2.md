# Uppgift 2 - Vagrant

För denna uppgift använde jag Vagrant för att spinna upp 3 individuella VM:ar i VirtualBox.

## 1. Vagrantfile
Efter att Vagrant installerats på min hostmaskin körs `vagrant init` för att skapa vår Vagrantfile. Jag använde samma kod som presenterades under övningen, justerad efter uppgiftens krav:

```ruby
Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"

    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end

    config.vm.synced_folder ".", "/vagrant", disabled: true


    config.vm.define "vagrant-nfs-server" do |s|
        s.vm.hostname = "vagrant-nfs-server"
        s.vm.network "private_network", ip: "192.168.56.15"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end
    
    config.vm.define "vagrant-client-1" do |s|
        s.vm.hostname = "vagrant-client-1" 
        s.vm.network "private_network", ip: "192.168.56.16"
        s.vm.provider "virtualbox" do |vb| 
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"] 
        end
    end

    config.vm.define "vagrant-client-2" do |s|
        s.vm.hostname = "vagrant-client-2" 
        s.vm.network "private_network", ip: "192.168.56.17"
        s.vm.provider "virtualbox" do |vb| 
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"] 
        end
    end

end
```

### 1.1 Inledning:
`Vagrant.configure("2") do |config|`
Starten för hela vår konfiguration. 2 = versionen vi använder.

### 1.2 Box:
```ruby
config.vm.box = "oraclelinux/10"
config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"
```
En box är en färdig "mall" av ett OS. Här definierar `config.vm.box = "..."` vilken box vi vill använda, Oracle Linux 10. 
`config.vm.box_url = "..."` säger till Vagrant varifrån boxen hämtas.

### 1.3 Resurser
De skapade maskinerna kommer inte användas i större utsträckning än headless i en terminal, därför begränsar vi likt tidigare maskinerna. 

```ruby
    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end
```

Vår provider som faktiskt kör maskinerna, VirtualBox, specificeras och varje maskin får 1024 MB RAM och 1 CPU-kärna allokerad. 

### 1.4 Synced folder

```
    config.vm.synced_folder ".", "/vagrant", disabled: true
```

Vagrant har en inbyggd fildelningstjänst, vilken vi vill undvika då fildelningen (i framtiden) ska ske med NFS, därför stänger vi av detta med `disabled: true`. 

### 1.5 Skapa maskinen

```ruby
   config.vm.define "vagrant-nfs-server" do |s|
        s.vm.hostname = "vagrant-nfs-server"
        s.vm.network "private_network", ip: "192.168.56.15"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end
```

Vi har tre separata paragrafer kod som skapar våra faktiska maskiner. Paragraferna är identiska, så när som på namn och IP-nummer. 

`config.vm.define` definerar vår maskin och `s.vm.hostname = "..."` tilldelar vår VM ett namn. Hostname är maskinens namn inne i Linux. 
`s.vm.network "private_network"` ger maskinen ett andra nätverkskort på VirtualBox interna nät, med adressen 192.168.56.45. För att undvika en krock med mitt hemnätvärk använder vi VirtualBox egna interna nät 56, istället för hemnätverkets "1". 
`s.vm.provider` öppnar VirtualBox-inställningar som bara gäller just den här maskinen. 

För att använda VirtualBoxs virtuella nic (Network Interface Card) definerar vi det med `vb.customize ["modifyvm", :id, "--nictype2", "virtio"]`

## 2. Körning
Med vår färdiga kod är vi redo att faktiskt skapa våra maskiner. 

### 2.1 Initiering
`vagrant up` kör vår skapade vagrantfile och skapar tre virtuella maskiner. Detta tar lite längre tid första gången, då Oracle Linux-boxen måste laddas ner. Öppnar vi VirtualBox efter nedladdningen kan vi se våra tre skapade VM:ar. 

![VM i VirtualBox](/uppgift_2/images/virtualbox_running_vms.png)

*Våra VM:ar i VirtualBox*

`vagrant status` visar våra tre aktiva VM:ar.

![vagrant status](/uppgift_2/images/vagrant_status.png)

*Vagrant status*

### 2.2 SSH och Ping
Vi kan även SSH:a in i våra maskiner med hjälp av vagrant. 

`vagrant ssh <vm-name>`

Väl inne kan vi pinga våra andra maskiner med `ping <IP>` för att se att de har kontakt med varandra. I bilden pingar jag vagrant-nfs-server (192.168.56.15) från vagrant-client-1 (192.168.56.16)

![ping](/uppgift_2/images/vagrant_ping.png "Pingar vagrant-nfs-server")

*Pingar vagrant-nfs-server*

### 2.3 Avslut

`vagrant halt` stannar våra maskiner helt, likt sudo poweroff.

`vagrant destroy -f` tar bort våra skapde VM:ar. 





