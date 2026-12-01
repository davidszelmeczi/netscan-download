# NetScan – download

Færdige programfiler til **NetScan**, en letvægts netværksscanner til Windows. Den viser enheder, netværk, VLAN'er, Wi-Fi og en sikkerhedstjekliste.

Kildekoden ligger i et privat repo. Her ligger kun de udgivne filer, så kundescanning-scripts kan hente dem på en kundes PC.

## Filer (se [Releases](../../releases))

| Fil | Bruges til |
|---|---|
| `NetScan.exe` | Grafisk program. Dobbeltklik for at starte. |
| `netscan-cli.exe` | Kommandolinje. Bruges af kundescanning-scripts. |
| `NetScan-Kundescanning-TeamViewer.bat` | Script til TeamViewers **Scripts**-menu i en fjernsession |
| `NetScan-Kundescanning.ps1` | Script til N-able Take Control, N-central og N-sight |
| `SHA256SUMS.txt` | SHA256-fingeraftryk for filerne |

Ingen af programmerne kræver installation, Npcap eller administratorrettigheder.

## Sikkerhed

- Scripts henter en **bestemt version** (fx `v0.4.0`) og **afviser filen**, hvis dens SHA256-fingeraftryk ikke er præcis det, der står i scriptet.
- Kundescanningen gemmes lokalt på kundens PC (`C:\ProgramData\NetScan\Kundescanninger`). Intet sendes nogen steder hen. Teknikeren henter filen med fjernværktøjets filoverførsel.
- Programmerne er ikke kodesignerede, så Windows SmartScreen kan advare første gang.
