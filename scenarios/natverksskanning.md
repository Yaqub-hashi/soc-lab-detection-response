# Scenario: nätverksskanning

MITRE ATT&CK: T1046 Network Service Discovery

## Syfte

En angripare börjar ofta med att skanna nätverket för att se vilka tjänster som är öppna. Testet visar om Wazuh märker en skanning mot Ubuntu-servern.

## Uppsättning

- Angripare: Kali (192.168.83.128)
- Mål: ubuntu-server (192.168.83.133)

## Steg

Kördes i Kali:

```
date -u
sudo nmap -sV 192.168.83.133
sudo nmap -p- 192.168.83.133
date -u
```

`-sV` skannar de vanligaste portarna och tar reda på vilken version tjänsterna har. `-p-` skannar alla 65 535 TCP-portar.

## Kontroll

1. Wazuh: Threat Hunting > Events, Last 15 minutes, sökning `agent.name:ubuntu-server`.
2. På servern: `sudo journalctl -u ssh --since "11:07"` för att se vad SSH själv loggade.
