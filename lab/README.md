# Labbmiljö

Här beskriver jag hur labbet är uppsatt: maskiner, nätverk och inställningar i VMware.

## Nätverk

Alla maskiner ligger på VMwares NAT-nät (192.168.83.0/24). De har internet för uppdateringar men ligger inte direkt på mitt hemnätverk.

## Maskiner

| Maskin | Operativsystem | CPU | RAM | Disk | IP | Status |
| --- | --- | --- | --- | --- | --- | --- |
| wazuh-server | Amazon Linux 2023 (Wazuh OVA 4.14.11) | 4 | 8 GB | 50 GB | 192.168.83.130 | Klar |
| Windows 11-klient | Windows 11 | | | | | Ej påbörjad |
| Linux-server | Ubuntu Server 26.04 | | | | | Ej påbörjad |
| Kali | Kali Linux 2026.2 | | | | | Finns sedan tidigare |

## Wazuh-servern

1. Importerade `wazuh-4.14.11.ova` i VMware Workstation (File > Open).
2. Bytte nätverkskortet från Bridged till NAT.
3. Bytte lösenord för panelens admin-konto med `wazuh-passwords-tool.sh` och för systemanvändaren med `passwd`.
4. Panelen nås på https://192.168.83.130. Jag ansluter till servern med SSH från Windows.

Lösenord sparas inte i repot.
