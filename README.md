# SOC-labb: från larm till åtgärd

Examensarbete i utbildningen IT-säkerhetsingenjör (ITS25) på Yrkeshögskolan i Enköping, december 2026 till januari 2027.

## Vad projektet handlar om

Jag bygger en liten övervakningsmiljö för ett påhittat företag och testar hur bra den upptäcker vanliga angrepp. Huvudscenariot är phishing, där en användare klickar på en länk och kör en fil. Sedan skriver jag en rutin för hur larmen ska hanteras och testar den på larm från labbet.

## Frågeställningar

1. Vilka av de simulerade angreppen upptäcks av en central säkerhetsloggning med standardinställningar?
2. Hur mycket bättre blir upptäckten efter anpassning av loggkällor, larmregler och härdning?
3. Hur kan en enkel rutin för incidenthantering se ut, så att ett larm hanteras strukturerat från upptäckt till rapport?

## Labbmiljö

Allt körs i VMware Workstation Pro i ett isolerat virtuellt nät.

| Maskin | Roll | RAM |
| --- | --- | --- |
| Wazuh-server | Central loggning och larm | 8 GB |
| Windows 11 | Den anställdes dator, med Wazuh-agent och Sysmon | 4 GB |
| Ubuntu Server | Server med Wazuh-agent | 2 GB |
| Kali Linux | Angripare | 2 GB |

## Mappar

- `docs/` veckologg och projektplan (`projektplan.pdf`)
- `lab/` hur miljön är uppsatt
- `configs/` konfigurationer för Wazuh och Sysmon
- `scenarios/` hur varje angrepp körs
- `playbooks/` incidentrutiner
- `results/` testprotokoll före och efter förbättringarna
- `report/` utkast till rapporten

## Status

- [x] Repot skapat
- [x] Labbmiljön uppsatt (Wazuh-server, Windows-klient och Ubuntu-server)
- [ ] Scenarier körda, omgång 1
- [ ] Förbättringar gjorda, omgång 2
- [ ] Incidentrutin klar
- [ ] Rapport och presentation klara

## Säkerhet

All testning sker i ett isolerat labb med en påhittad organisation. Repot innehåller inga lösenord, nycklar eller riktig skadlig kod.
