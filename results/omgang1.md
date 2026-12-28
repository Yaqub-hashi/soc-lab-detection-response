# Testprotokoll, omgång 1 (standardinställningar)

Wazuh, agenterna och Sysmon kör med standardinställningar. Alla tider är UTC.

## Sammanställning

| Scenario | Datum | Tid (UTC) | Larm i Wazuh | Högsta nivå | Regler |
| --- | --- | --- | --- | --- | --- |
| Nätverksskanning | 2026-12-27 | 11:07:46–11:11:54 | Nej | – | – |
| Lösenordsgissning mot SSH | 2026-12-28 | ca 12:33–12:35 | Ja | 10 | 5760, 5557, 5503, 2502, 5763 |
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

## Lösenordsgissning mot SSH

Se `scenarios/losenordsgissning-ssh.md` för hur testet kördes. Ungefär tio felaktiga lösenord skrevs för hand från Kali under ett par minuter.

Wazuh larmade direkt. Larm från ubuntu-server under testet (tider i UTC, panelen visade svensk tid):

| Tid (UTC) | Regel | Nivå | Beskrivning |
| --- | --- | --- | --- |
| 12:34:27 | 5763 | 10 | sshd: brute force trying to get access to the system. Authentication failed. |
| 12:34:31 | 5557 | 5 | unix_chkpwd: Password check failed |
| 12:34:33 | 5760 | 5 | sshd: authentication failed |
| 12:34:33 | 2502 | 10 | syslog: User missed the password more than one time |
| 12:34:37 | 5557 | 5 | unix_chkpwd: Password check failed |
| 12:34:37 | 5503 | 5 | PAM: User login failed |
| 12:34:39 | 5760 | 5 | sshd: authentication failed |

Varje felaktigt försök gav larm på nivå 5. När flera försök kom tätt efter varandra slog regel 5763 till på nivå 10 och kallade det brute force. Wazuh räknar alltså försöken över tid och höjer nivån när de blir många.

Slutsats: SSH loggar varje misslyckad inloggning, och Wazuh har färdiga regler för det. Upptäckten fungerade redan med standardinställningar, även i den här långsamma manuella varianten.

Det Wazuh inte gjorde var att stoppa något. Kali kunde fortsätta försöka hur länge som helst.

Idé till omgång 2: slå på Active Response i Wazuh, så att IP-adressen som gissar blockeras automatiskt när regel 5763 slår till.

Öppen fråga: diagrammet visade också en topp kring 12:25 UTC, före testet. Den kommer troligen från min egen inloggning och sudo, men det behöver kollas.
