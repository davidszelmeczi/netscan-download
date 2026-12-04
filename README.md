# NetScan – download

Færdige programfiler til **NetScan**, en letvægts netværksscanner til Windows. Den viser enheder, netværk, VLAN'er, Wi-Fi, en sikkerhedstjekliste og IP-opslag.

Kildekoden ligger i et privat repo. Her ligger kun de udgivne filer, så kundescanning-scripts kan hente dem på en kundes PC.

## Filer (se [Releases](../../releases))

| Fil | Bruges til |
|---|---|
| `NetScan.exe` | Grafisk program. Dobbeltklik for at starte. |
| `netscan-cli.exe` | Kommandolinje. Bruges af kundescanning-scripts. |
| `NetScan-Kundescanning-TeamViewer.bat` | Script til TeamViewers **Scripts**-menu i en fjernsession |
| `NetScan-Oprydning-TeamViewer.bat` | Sletter kundescanningerne fra kundens PC igen |
| `NetScan-Kundescanning.ps1` | Script til N-able Take Control, N-central og N-sight (`-Silent`, `-Cleanup`) |
| `SHA256SUMS.txt` | SHA256-fingeraftryk for filerne |

Ingen af programmerne kræver installation, Npcap eller administratorrettigheder.

## Sikkerhed og gennemsigtighed

- **Samtykke:** brugeren ved PC'en bliver spurgt i en pop-up (Ja/Nej) før scanningen. Standardknappen er "Nej", og uden svar inden 2 minutter afvises scanningen. Scanninger uden pop-up kræver et bevidst `-Silent` og registreres som sådan.
- **Logning:** start, afslutning, afvisning og oprydning skrives i Windows' hændelseslog (Program-loggen, kilde "NetScan").
- **Data bliver på PC'en:** kundescanningen gemmes lokalt (`C:\ProgramData\NetScan\Kundescanninger`), og kun administratorer og den, der kørte scanningen, kan læse filen. Scanningen sendes ikke nogen steder hen af programmet selv: teknikeren henter filen med fjernværktøjets filoverførsel (eller via N-centrals script-output med `-ReturnData`) og rydder op bagefter.
- **Ét opslag på internettet:** for at finde netværkets offentlige IP-adresse laver scanningen ét HTTPS-opslag hos FreeIPAPI (`free.freeipapi.com`). Tjenesten ser kun den adresse, forespørgslen kommer fra; ingen scanningsdata sendes med. Slå det fra med `-NoPublicIp`. Brugeren får det at vide i samtykke-pop-up'en.
- **Integritet:** scripts henter en **bestemt version** (fx `v0.5.0`) og **afviser filen**, hvis dens SHA256-fingeraftryk ikke er præcis det, der står i scriptet.
- **Ikke kodesigneret:** programmerne er ikke kodesignerede, så Windows SmartScreen og antivirus/EDR kan advare.
