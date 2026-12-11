# Veckologg

Kort logg över vad jag har gjort, vad som strulade och vad som är nästa steg. Nyast överst.

## Vecka 50

**2026-12-11**

- Gjort: skapade repot och mappstrukturen. Laddade ner Wazuh OVA 4.14.11, Ubuntu Server 26.04 och Windows 11.
- Gjort: importerade Wazuh i VMware, bytte nätverket från Bridged till NAT och startade servern. Panelen nås på https://192.168.83.130.
- Gjort: bytte de förinställda lösenorden för panelen (admin) och för maskinen (wazuh-user), eftersom alla som laddar ner OVA-filen får samma lösenord.
- Strul: VMware-fönstret hade amerikansk tangentbordslayout och gick inte att klistra in i. Löste det genom att ansluta med SSH från Windows i stället.
- Iakttagelse: vid inloggningen visade servern "2 failed login attempts" från mina felskrivningar. Samma typ av händelse ska Wazuh larma på i scenariot med lösenordsgissning.
- Nästa steg: installera Windows 11-klienten och koppla den till Wazuh med en agent.
