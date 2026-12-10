# Labb om DHCP och DNS

Labbövning 1: Installation och konfiguration av DHCP-server på Linux (isc-dhcp-server / kea-dhcp4)

I den här övningen installerar och konfigurerar du en DHCP-server i din Linux-miljö (Ubuntu/Debian). (Obs: Kör detta endast i ditt isolerade labbnätverk så att du inte stör skolans eller hemmets ordinarie nätverk!)

    Installera DHCP-serverpaket:
    Bash

    sudo apt update && sudo apt install -y isc-dhcp-server
     

    Ange vilket nätverksgränssnitt DHCP-servern ska lyssna på: Öppna /etc/default/isc-dhcp-server (t.ex. med sudo nano /etc/default/isc-dhcp-server) och ange ditt interna labbgränssnitt (t.ex. eth1):
    Plaintext

    INTERFACESv4="eth1"

    Konfigurera subnät och IP-pool i /etc/dhcp/dhcpd.conf: Säkerhetskopiera originalfilen och skapa en ren konfiguration för ett testnät (192.168.50.0/24):
    Bash

    sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak

    Lägg in följande konfiguration i /etc/dhcp/dhcpd.conf:
    Plaintext

    default-lease-time 600;
    max-lease-time 7200;
    authoritative;

    subnet 192.168.50.0 netmask 255.255.255.0 {
      range 192.168.50.100 192.168.50.200;
      option routers 192.168.50.1;
      option domain-name-servers 192.168.50.10;
      option domain-name "skamtochsido.intern";
    }

    Validera konfigurationen och starta tjänsten:
    Bash

    sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
    sudo systemctl restart isc-dhcp-server
    sudo systemctl status isc-dhcp-server

        Verifiering: Kontrollera att tjänsten är active (running) utan syntaxfel.

Labbövning 2: Installation och konfiguration av lokal DNS-server med BIND9
Mål

I den här övningen ska du:

    Installera DNS-servern BIND9 på Linux.

    Skapa en intern forward lookup-zon för skamtochsido.intern med A-records för era tjänster.

    Verifiera namnupplösningen lokalt med verktyget dig.

Steg-för-steg

    Installera BIND9 och DNS-verktyg:
    Bash

    sudo apt update && sudo apt install -y bind9 bind9utils dnsutils

    Definiera din lokala DNS-zon i /etc/bind/named.conf.local: Öppna filen med sudo nano /etc/bind/named.conf.local och lägg till:
    Plaintext

    zone "skamtochsido.intern" {
        type master;
        file "/etc/bind/zones/db.skamtochsido.intern";
    };

    Skapa zonmappen och zonfilen:
    Bash

    sudo mkdir -p /etc/bind/zones
    sudo cp /etc/bind/db.local /etc/bind/zones/db.skamtochsido.intern

    Redigera /etc/bind/zones/db.skamtochsido.intern så att den innehåller dina A-records:
    Plaintext

    $TTL    604800
    @       IN      SOA     ns1.skamtochsido.intern. admin.skamtochsido.intern. (
                                  2         ; Serial
                             604800         ; Refresh
                              86400         ; Retry
                            2419200         ; Expire
                             604800 )       ; Negative Cache TTL
    ;
    @       IN      NS      ns1.skamtochsido.intern.
    ns1     IN      A       192.168.50.10
    cloud   IN      A       192.168.50.20
    gateway IN      A       192.168.50.1

    Kontrollera syntaxen i både konfiguration och zonfil:
    Bash

    sudo named-checkconf
    sudo named-checkzone skamtochsido.intern /etc/bind/zones/db.skamtochsido.intern

    (Om båda kommandona svarar OK är konfigurationen giltig!)

    Starta om BIND9 och testa namnupplösningen:
    Bash

    sudo systemctl restart bind9
    dig @127.0.0.1 cloud.skamtochsido.intern +short

        Verifiering: Kommandot ska returnera 192.168.50.20.
