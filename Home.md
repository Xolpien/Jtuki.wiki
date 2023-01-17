# Järjestelmätuen ympäristö

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:


![JT verkko](https://user-images.githubusercontent.com/101387820/212892453-a50ad2e6-c04b-462a-90cd-351ae1ff1f0d.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä kiinteä ip-osoite `192.168.196.10`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4GB
Ytimet | 4
Levytila | 60GB
Verkkokortti | Host-only (VMNet2)
