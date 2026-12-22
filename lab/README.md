# Labbmiljö

Här beskriver jag hur labbet är uppsatt: maskiner, nätverk och inställningar i VMware.

## Nätverk

Alla maskiner ligger på VMwares NAT-nät (192.168.83.0/24). De har internet för uppdateringar men ligger inte direkt på mitt hemnätverk.

## Maskiner

| Maskin | Operativsystem | CPU | RAM | Disk | IP | Status |
| --- | --- | --- | --- | --- | --- | --- |
| wazuh-server | Amazon Linux 2023 (Wazuh OVA 4.14.11) | 4 | 8 GB | 50 GB | 192.168.83.130 | Klar |
| win11-klient | Windows 11 Pro | 2 | 4 GB | 64 GB | 192.168.83.131 | Wazuh-agent och Sysmon installerade |
| ubuntu-server | Ubuntu Server 26.04.1 LTS | 1 | 2 GB | 20 GB | 192.168.83.133 | Wazuh-agent installerad |
| Kali | Kali Linux 2026.2 | | | | | Finns sedan tidigare |

## Wazuh-servern

1. Importerade `wazuh-4.14.11.ova` i VMware Workstation (File > Open).
2. Bytte nätverkskortet från Bridged till NAT.
3. Bytte lösenord för panelens admin-konto med `wazuh-passwords-tool.sh` och för systemanvändaren med `passwd`.
4. Panelen nås på https://192.168.83.130. Jag ansluter till servern med SSH från Windows.

Lösenord sparas inte i repot.

## Windows 11-klienten

1. Skapade maskinen i VMware (Typical) från Windows 11-ISO:n. TPM kräver att vissa filer krypteras, så jag valde det minsta alternativet.
2. Installerade Windows 11 Pro utan produktnyckel och skapade ett lokalt konto (anna) med `start ms-cxh:localonly` (Shift + F10 under installationen).
3. Installerade VMware Tools.
4. Installerade Wazuh-agenten med kommandot från panelen (Deploy new agent) i PowerShell som administratör, och startade den med `NET START Wazuh`.
5. Installerade Sysmon (se `configs/sysmon/`) och lade till Sysmon-kanalen i agent.conf för gruppen default (se `configs/wazuh/agent.conf`). Startade om agenten med `Restart-Service Wazuh`.
6. Kontrollerade i Threat Hunting > Events med sökningen `data.win.system.channel:Microsoft-Windows-Sysmon/Operational`.

Om VMwares NAT slutar fungera (maskinerna når varandra men inte internet) hjälper det att starta om tjänsten VMware NAT Service i services.msc på värddatorn.

## Ubuntu-servern

1. Skapade maskinen i VMware med "I will install the operating system later" och kopplade ISO-filen manuellt, för att slippa VMwares automatiska installation.
2. Installerade Ubuntu Server med svensk tangentbordslayout, hela disken och OpenSSH server. Användaren heter itadmin.
3. Bytte nätverkskortet till NAT (det låg först på ett annat virtuellt nät).
4. Installerade Wazuh-agenten med kommandot från panelen (Linux, DEB amd64) och startade den med `systemctl daemon-reload`, `enable` och `start`.

Servrarna går på UTC.
