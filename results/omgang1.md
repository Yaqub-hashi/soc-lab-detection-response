# Testprotokoll, omgång 1 (standardinställningar)

Wazuh, agenterna och Sysmon kör med standardinställningar. Alla tider är UTC.

## Sammanställning

| Scenario | Datum | Tid (UTC) | Larm i Wazuh | Högsta nivå | Regler |
| --- | --- | --- | --- | --- | --- |
| Nätverksskanning | 2026-12-27 | 11:07:46–11:11:54 | Nej | – | – |
| Lösenordsgissning mot SSH | | | | | |
| Phishing | | | | | |

## Nätverksskanning

Se `scenarios/natverksskanning.md` för hur testet kördes.

Resultat från Kali: bara port 22 var öppen (OpenSSH 10.2p1). Båda skanningarna tog några sekunder.

Wazuh: inga larm från ubuntu-server under tiden för skanningen.

Loggar på servern: `journalctl -u ssh` har ingenting mellan 11:07 och 11:11. Inte ens `-sV`, som öppnade en anslutning till SSH för att läsa versionen, loggades.

Slutsats: Wazuh-agenten läser loggar på servern och ser inte nätverkstrafiken. Ubuntu loggar inte försök mot stängda portar, och SSH loggade inte versionskontrollen. Wazuh hade alltså inget att larma på. Det är inte en regel som saknas utan en loggkälla.

Idé till omgång 2: slå på brandväggen (ufw) med loggning, så att blockerade anslutningar hamnar i en logg som Wazuh kan läsa.

## Iakttagelse: felskrivna lösenord vid inloggning

När jag loggade in på ubuntu-server med SSH från Windows skrev jag fel lösenord tre gånger (11:22–11:23 UTC) innan det gick (11:25). Wazuh larmade på det:

| Tid (UTC) | Regel | Nivå | Beskrivning |
| --- | --- | --- | --- |
| 11:23:08 | 5557 | 5 | unix_chkpwd: Password check failed |
| 11:23:08 | 5760 | 5 | sshd: authentication failed |
| 11:23:10 | 5762 | 4 | sshd: connection reset |
| 11:23:10 | 2502 | 10 | syslog: User missed the password more than one time |
| 11:25:10 | 5715 | 3 | sshd: authentication success |

Tre felaktiga försök räckte för ett larm på nivå 10. Det ger en bra utgångspunkt inför scenariot med lösenordsgissning.
