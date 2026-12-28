# Scenario: lösenordsgissning mot SSH

MITRE ATT&CK: T1110 Brute Force

## Syfte

Testet visar om Wazuh märker när någon gissar lösenord mot SSH på Ubuntu-servern.

## Uppsättning

- Angripare: Kali (192.168.83.128)
- Mål: ubuntu-server (192.168.83.133), användaren itadmin

## Steg (omgång 1)

I omgång 1 gjordes försöken för hand från Kali. Jag körde `ssh itadmin@192.168.83.133` flera gånger och skrev fel lösenord, ungefär tio felaktiga försök på ett par minuter. SSH stänger anslutningen efter tre fel, så kommandot kördes fyra gånger.

`date -u` kördes före och efter för att få tidsfönstret.

## Kontroll

Wazuh: Threat Hunting > Events, Last 15 minutes, sökning `agent.name:ubuntu-server`.
