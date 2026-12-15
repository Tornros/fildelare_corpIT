# Reflektioner

## Uppgift 1

Uppgift 1 innebär att installera en NFS-server samt ge två klienter tillgång till denna, för att dessa ska kunna dela filer med varandra. Detta kräver tre individuella VM:ar. En tanke var att endast skapa en klient-VM, göra hela setupen och sedan klona Klient 1 till Klient 2, för att slippa göra setupen från "scratch" igen. Dock hade detta inte fungerat på en riktig arbetsplats, där ansätllda redan har en dator med alla dess filer, utan installationen hade behövt göras individuellt på varje anställds dator. Jag valde alltså att individuellt skapa VM:ar och göra all set-up på respektive VM, för att simulera en riktig situation.

## Uppgift 2

Reflektioner

## Uppgift 3

För labben valde jag att skriva ```nfs_client_net=192.168.56.0/24``` i ```inventory.ini``` för att underlätta arbetet. I en verklig arbetsmiljö skulle detta antagligen begränsas till hela IP-adresser, ur en säkerhetssynpunkt. 

## Uppgift 4
