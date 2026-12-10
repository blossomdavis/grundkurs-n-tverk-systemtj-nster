# Analysera OSI-lagren och TCP-handskakningen i praktiken

För att inte bara läsa om OSI- och TCP/IP-modellerna ska du nu inspektera riktig nätverkstrafik i din Linux-miljö.

    Installera tcpdump (om det inte redan finns):

    sudo apt update && sudo apt install -y tcpdump

    Starta en paketfångst i ett terminalfönster (ersätt eth0 med ditt nätverksgränssnitts namn som du hittar via ip a):

    sudo tcpdump -i eth0 -nn port 80

    Generera trafik i ett andra terminalfönster:

    curl -I http://example.com

    Analysera utdatan i första fönstret:

        Identifiera de tre paketen som utgör TCP:s trevägshandskakning (leta efter flaggorna [S], [S.] och [.]).

        Reflektionsfråga: Vilka uppgifter i tcpdump-utskriften tillhör Lager 3 (Nätverkslagret) och vilka tillhör Lager 4 (Transportlagret)?

 
Ö2 Förklaring:

image.png

Sker på Lager 3 – Nätverkslagret: IP-adresserna för källa och destination, här 192.168.50.50 och 172.67.143.80.
Sker på Lager 4 – Transportlagret: TCP-informationen, bland annat käll- och destinationsportarna (49394 och 80), flaggorna ([S], [S.], [.]), sekvens- och bekräftelsenummer samt fönsterstorlek.

TCP:s "trevägshandskakning" i output är de tre första paketen mellan 192.168.50.50:49394 och 172.67.143.80:80:

    [S] – klienten (192.168.50.50:49394) skickar en SYN-begäran till servern (172.67.143.80:80).
    [S.] – servern svarar med SYN-ACK.
    [.] – klienten skickar ACK och bekräftar anslutningen.
