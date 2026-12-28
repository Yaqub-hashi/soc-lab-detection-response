# Veckologg

Kort logg över vad jag har gjort, vad som strulade och vad som är nästa steg. Nyast överst.

## Vecka 52, forts.

**2026-12-28**

- Gjort: stängde av NordVPN innan labbet, eftersom en VPN på värddatorn kan störa VMwares NAT-nät. Både labbnätet och internet fungerade.
- Gjort: körde scenariot med lösenordsgissning mot SSH (omgång 1), med ungefär tio felaktiga lösenord för hand från Kali. Wazuh larmade på varje försök och gav regel 5763 (brute force) på nivå 10. Se `results/omgang1.md`.
- Nästa steg: phishing-scenariot mot Windows-klienten, och sedan förbättringarna i omgång 2.

**2026-12-27**

- Gjort: packade upp en ny Kali från .7z-filen, eftersom jag hade glömt lösenordet till den gamla. Den första maskinen jag startade, "kali linux nya", var tom och försökte starta från nätverket. Kali fick 192.168.83.128 på NAT-nätet.
- Gjort: körde scenariot med nätverksskanning (omgång 1). Inga larm i Wazuh, och ingenting i SSH-loggen på servern. Se `results/omgang1.md`.
- Iakttagelse: mina egna felskrivna lösenord vid SSH-inloggningen gav larm, bland annat regel 2502 på nivå 10.
- Iakttagelse: dashboarden för det senaste dygnet visar ett larm för MITRE T1562.001 (Disable or Modify Tools). Ska kolla vilken maskin det kommer från.
- Nästa steg: scenariot med lösenordsgissning mot SSH.

## Vecka 52

**2026-12-15 och 2026-12-22**

- Gjort: lade till projektplanen i `docs/projektplan.pdf`.
- Gjort: installerade Ubuntu Server 26.04.1 (ubuntu-server) med 2 GB RAM, 1 CPU och 20 GB disk. Kryssade i OpenSSH server under installationen, eftersom SSH är målet i scenariot med lösenordsgissning. Användaren heter itadmin.
- Gjort: installerade Wazuh-agenten på ubuntu-server. Den syns som active i panelen.
- Strul: maskinen fick först IP-adressen 10.10.10.2. Nätverkskortet var kopplat till ett annat virtuellt nät. Bytte till NAT och startade om, och fick då 192.168.83.133.
- Strul: klockan på servern visade augusti innan nätverket fungerade. När maskinen fick internet synkade den sig själv (timedatectl visar System clock synchronized: yes). Servrarna går på UTC, och panelen visar tiden enligt datorn jag tittar från.
- Iakttagelse: vid första SSH-anslutningen jämförde jag fingeravtrycket för serverns nyckel med det som visades på skärmen vid första starten. De var lika, så jag visste att jag anslöt till rätt maskin.
- Nästa steg: kolla att Kali ligger i samma NAT-nät, och sedan köra scenarierna med standardinställningar (omgång 1).

## Vecka 51

**2026-12-14**

- Gjort: skapade Windows 11-klienten (win11-klient) i VMware med 4 GB RAM, 2 CPU, 64 GB disk och NAT. Använde ett lokalt konto, anna, som spelar den anställda.
- Gjort: installerade VMware Tools för att kunna kopiera och klistra mellan datorn och maskinen.
- Gjort: installerade Wazuh-agenten 4.14.11 på klienten. Den syns som active i panelen.
- Strul: Windows-maskinen hamnade först i bootmenyn i stället för att starta från installationsskivan. Valde CD-enheten manuellt.
- Strul: installationsskivan för Windows satt kvar i den virtuella DVD-spelaren, så VMware Tools gick inte att montera. Kopplade ur den under VM > Settings.
- Strul: klienten nådde Wazuh-servern men inte internet, och agenten gick inte att ladda ner. Felet var att VMwares NAT-tjänst på värddatorn hade slutat fungera. Löste det genom att starta om VMware NAT Service i services.msc.
- Gjort: installerade Sysmon på klienten med SwiftOnSecurity:s inställningsfil, och lade till Sysmon-kanalen i agent.conf för gruppen default. Efter en omstart av agenten kom 116 Sysmon-händelser in i Wazuh inom några minuter, bland annat regel 92307 (ny tjänst skapad i registret) när Sysmon själv installerades.
- Strul: VMware frös när Wazuh-servern och Windows-klienten körde samtidigt. Troligen för lite ledigt minne med 16 GB i datorn. Stängde andra program och startade om VMware.
- Nästa steg: installera Ubuntu Server med Wazuh-agent, och sedan börja med scenarierna.

## Vecka 50

**2026-12-11**

- Gjort: skapade repot och mappstrukturen. Laddade ner Wazuh OVA 4.14.11 och Ubuntu Server 26.04.
- Gjort: importerade Wazuh i VMware, bytte nätverket från Bridged till NAT och startade servern. Panelen nås på https://192.168.83.130.
- Gjort: bytte de förinställda lösenorden för panelen (admin) och för maskinen (wazuh-user), eftersom alla som laddar ner OVA-filen får samma lösenord.
- Strul: VMware-fönstret hade amerikansk tangentbordslayout och gick inte att klistra in i. Löste det genom att ansluta med SSH från Windows i stället.
- Iakttagelse: vid inloggningen visade servern "2 failed login attempts" från mina felskrivningar. Samma typ av händelse ska Wazuh larma på i scenariot med lösenordsgissning.
- Nästa steg: installera Windows 11-klienten och koppla den till Wazuh med en agent.
