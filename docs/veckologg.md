# Veckologg

Kort logg över vad jag har gjort, vad som strulade och vad som är nästa steg. Nyast överst.

## Vecka 51

**2026-12-14**

- Gjort: skapade Windows 11-klienten (win11-klient) i VMware med 4 GB RAM, 2 CPU, 64 GB disk och NAT. Använde ett lokalt konto, anna, som spelar den anställda.
- Gjort: installerade VMware Tools för att kunna kopiera och klistra mellan datorn och maskinen.
- Gjort: installerade Wazuh-agenten 4.14.11 på klienten. Den syns som active i panelen.
- Strul: Windows-maskinen hamnade först i bootmenyn i stället för att starta från installationsskivan. Valde CD-enheten manuellt.
- Strul: installationsskivan för Windows satt kvar i den virtuella DVD-spelaren, så VMware Tools gick inte att montera. Kopplade ur den under VM > Settings.
- Strul: klienten nådde Wazuh-servern men inte internet, och agenten gick inte att ladda ner. Felet var att VMwares NAT-tjänst på värddatorn hade slutat fungera. Löste det genom att starta om VMware NAT Service i services.msc.
- Nästa steg: installera Sysmon på klienten och låta Wazuh-agenten läsa Sysmon-loggarna.

## Vecka 50

**2026-12-11**

- Gjort: skapade repot och mappstrukturen. Laddade ner Wazuh OVA 4.14.11 och Ubuntu Server 26.04.
- Gjort: importerade Wazuh i VMware, bytte nätverket från Bridged till NAT och startade servern. Panelen nås på https://192.168.83.130.
- Gjort: bytte de förinställda lösenorden för panelen (admin) och för maskinen (wazuh-user), eftersom alla som laddar ner OVA-filen får samma lösenord.
- Strul: VMware-fönstret hade amerikansk tangentbordslayout och gick inte att klistra in i. Löste det genom att ansluta med SSH från Windows i stället.
- Iakttagelse: vid inloggningen visade servern "2 failed login attempts" från mina felskrivningar. Samma typ av händelse ska Wazuh larma på i scenariot med lösenordsgissning.
- Nästa steg: installera Windows 11-klienten och koppla den till Wazuh med en agent.
