# HATAK

Sdílená taktická mapa pro tým (inspirováno ATAK). Někdo založí relaci, ostatní se připojí QR kódem;
všichni vidí polohy, body, trasy a chat. Běží jako PWA v prohlížeči (iPhone, Android, desktop) a umí
se propojit se sítěmi **Meshtastic** a **MeshCore**.

Ukázka: https://hatak.ok1gun.eu · prezentace: [prezentace/HATAK-milsim.pdf](prezentace/HATAK-milsim.pdf)

> Tento repozitář obsahuje **jen dokumentaci a prezentaci**. Zdrojový kód zatím není zveřejněn.

## Funkce

- relace s platností 6 h – 30 dní, připojení QR kódem / odkazem, dva kódy: **člen** a **pozorovatel** (jen čtení)
- živé polohy, směr, rychlost, baterie, stopy pohybu, týmové barvy a role
- body (vlastní / nepřítel / neutrální / nebezpečí / zdravotní…), trasy, oblasti, měření, navigace na cíl
- chat, SOS s upozorněním všem, souřadnice ve stupních / MGRS / Maidenhead lokátoru
- podklady OSM, OpenTopoMap, letecká; prohlédnuté dlaždice zůstávají v cache pro výpadek signálu
- správa zakladatelem: zamknutí, nové QR kódy, odebrání člena, ukončení a smazání relace, export GeoJSON

## Aplikace pro Android

Nativní obal (Capacitor) nad stejnou webovou aplikací, ke stažení na https://hatak.ok1gun.eu/dl/hatak.apk.
Proti webu umí navíc:

- **běh na pozadí** – služba na popředí s trvalým oznámením drží GPS, Bluetooth spojení s rádiem i spojení
  se serverem, i když je aplikace schovaná nebo displej zhasnutý,
- **Bluetooth i mimo Chrome** – rádio se připojuje nativním pluginem, rozhraní je stejné jako Web Bluetooth
 ,
- **start úplně bez internetu** – web je součástí balíčku; na server se chodí jen pro data,
- odkaz z QR kódu otevře rovnou aplikaci.

Aplikaci nejde zavřít tlačítkem Zpět (jen se schová). Ukončí se opuštěním relace nebo odmáznutím ze seznamu
spuštěných aplikací.

## Aplikace pro iPhone

Stejný Capacitor obal jako na Androidu. Sestavuje se jen na Macu s Xcode.


Proti webu v Safari umí: **Bluetooth s rádiem** (stejný plugin jako Android) a **polohu na pozadí** (režim
pozadí „location“, modrý indikátor v liště). Neumí: USB, rádio přes
Wi‑Fi (TCP), samoaktualizaci webu (po změně webu sestavit znovu) a otevření QR odkazu rovnou v aplikaci
(chce placený účet a Associated Domains).

## Propojení s mesh sítí

Nastavuje zakladatel relace v záložce **Mesh**.

**Meshtastic přes MQTT** – uzel s Wi‑Fi (nebo telefon jako MQTT proxy) posílá provoz na broker, HATAK ho
odebírá (`<root>/2/e/<kanál>/#` šifrovaný protobuf i `<root>/2/json/<kanál>/#`). Na uzlu: modul MQTT zapnout,
u kanálu *Uplink* (a *Downlink*, mají-li zprávy z chatu jít do meshe). Filtr „jen uzly do N km“ se počítá
od středu mapy v okamžiku uložení.

**Rádio u telefonu přes Bluetooth** – záložka Mesh → „Rádio přes Bluetooth“ (každý člen, ne jen zakladatel). Telefon
se stane bránou: uzly a zprávy z rádia jdou do relace, zprávy z chatu označené „mesh“ odvysílá rádio. Vyžaduje
Web Bluetooth (Chrome na Androidu / desktopu; Safari na iPhonu ho nemá – tam Bluefy, nebo Meshtastic přes MQTT).
MeshCore: každá relace má vlastní **soukromý kanál** (`HATAK-xxxx` + náhodný 16bajtový klíč). Brána ho na rádiu
najde podle klíče, nebo zapíše do prvního volného slotu, a vysílá i čte jen v něm – do Public nic neposílá.
Rádiím mimo HATAK se kanál přidá ručně (název a klíč jsou v záložce Mesh). Meshtastic totéž: kanál relace najde
podle klíče, nebo ho zapíše jako sekundární kanál do volného slotu 1–7 (primární kanál nemění); bez něj nic nevysílá.
Přímé zprávy (od kohokoli ze sítě) do relace nejdou. Zakladatel může v „Nové QR kódy“ změnit i klíč mesh kanálu
(po vyhození člena); členové bez internetu ho dostanou až po připojení.

**Zdroj polohy** – v záložce Mesh u připojeného rádia: Automaticky / Telefon / Rádio. Automaticky se použije
GPS rádia, jakmile je vidět, že se jeho poloha mění (ručně zadaná pevná poloha rádia se tak nepoužije), nebo když
telefon polohu nemá.

**Mesh první, server záložní.** Kdo má rádio, vysílá své akce (chat, body, SOS, polohu) vždy rádiem do soukromého
kanálu relace a přijaté zpracuje hned v telefonu; server dostane kopii, jen když je spojení. QR kód člena nese
i klíč mesh kanálu, takže se dá připojit i **bez internetu** (aplikace musí být v telefonu už jednou otevřená):
účastník si vytvoří id a klíč sám a na serveru se zapíše dodatečně. QR kód člena proto ukazuj jen účastníkům.

**Provoz bez internetu** – telefon s rádiem přes Bluetooth funguje i bez spojení se serverem:
- stav relace (členové, body, chat) je uložený v telefonu, aplikace se načte ze service workeru i po obnovení stránky;
- polohy, chat, body, smazání a SOS jdou soukromým kanálem relace rádio → rádio :
  `~HP|…` poloha, `~HM|…` bod, `~HD|…` smazání, `[ZNAČKA] text` chat (čitelný i v aplikaci MeshCore);
- vlastní poloha se vysílá úsporně: při pohybu > 30 m nejvýš po 45 s, jinak jednou za 10 min, SOS hned;
- **bez GPS** (2 min bez polohy) telefon vysílá jednou za 3 min krátké `~HA|…` „žiju“ (SOS hned). Kdo ho slyší
  napřímo (bez opakovače) a sám polohu má, ukáže všem čárkovaný kruh „někde v dosahu mého rádia“ – poloměr podle
  SNR (+8 dB a víc ≈ 300 m … pod −10 dB ≈ 5 km). Je to jen hrubý odhad: rádia LoRa vzdálenost neměří.
  Obráceně kdo sám GPS nemá, vidí u sebe kruh kolem člena, jehož polohu právě slyšel napřímo;
- poloha starší než 2 min má u jména stáří („ALFA · 6 min“).
- po návratu internetu telefon dorovná se serverem, co odeslal i co přijal; server zahodí duplicity;
- online server posílá body a polohy členů bez rádia (štáb) do meshe přes jednu bránu na síť.
Trasy a oblasti se přes mesh nepřenáší (jsou na rádio příliš velké) – dorovnají se po připojení.
Mapové dlaždice jsou offline jen ty, které se předtím prohlížely.

**Most u rádia** (MeshCore companion i Meshtastic; USB / TCP / BLE) – `hatak_bridge.py`:

```bash
curl -O https://hatak.ok1gun.eu/dl/hatak_bridge.py
pip install websockets meshcore meshtastic
python3 hatak_bridge.py meshcore --url wss://hatak.ok1gun.eu/bridge --session SID --token TOKEN --serial /dev/ttyUSB0
python3 hatak_bridge.py demo     --url wss://hatak.ok1gun.eu/bridge --session SID --token TOKEN   # bez rádia
```

Protokol mostu (JSON přes WebSocket `/bridge`): `{t:"auth",sid,token,net,name}` → `{t:"ok"}`; most posílá
`{t:"node",id,name,lat,lon,alt,batt,snr,rssi,hops}` a `{t:"text",from,name,text,channel}`, server posílá
`{t:"text",from,text,line}` pro zprávy určené do meshe.

## Propojení s ATAK (TAK server)

Zakladatel v záložce **Mesh → ATAK / TAK server** zadá adresu a port TAK serveru (TAK Server, FreeTAKServer,
OpenTAKServer), typ spojení (SSL/TLS obvykle 8089, TCP 8087) a u TLS klientský certifikát `.p12` s heslem.
Relace se připojí jako jeden klient a posílá do TAK polohy členů (kontakty s barvou týmu a rolí), body, trasy,
oblasti, chat (místnost „All Chat Rooms“) a SOS (911 Alert). Z TAK přijímá kontakty (na mapě s písmenem T),
body, kreslené tvary, chat a nouzi. Body z TAK jdou dál i do meshe přes brány. Spojení drží server, takže
funguje, jen když je server online – člen bez internetu TAK nevidí, ale body a chat z TAK k němu dojdou meshem.

## Dron

Člen připojí kabelem (USB, u telefonu přes OTG) ovladač nebo letový kontrolér: záložka **Mesh → Dron (USB)**.
Funguje v aplikaci pro Android a v Chrome/Edge na počítači. Protokol i rychlost se rozpoznají samy:
**MAVLink** (ArduPilot, PX4 – USB kontroléru nebo rádio SiK) a **CRSF** (ExpressLRS/Crossfire – ovladač s EdgeTX
v režimu USB‑VCP „Telemetry Mirror“, nebo přijímač přes USB‑UART). Relace vidí dron, výšku, baterii a kužel záběru
kamery s bodem, kam míří (gimbal se čte z MAVLink, u pevné FPV kamery se zadá náklon). Cíl jde jedním klepnutím
označit jako bod. Do meshe jde poloha dronu a cíl kamery jednou za 20 s, do TAK jako UAV se senzorem (kužel v ATAK)
a bodem SPI. DJI telemetrii ven neposílá.

## Známá omezení

- Web (PWA) sdílí polohu jen při otevřené stránce; obrazovku drží zapnutou Wake Lock. Na pozadí běží jen
  aplikace pro Android (viz „Aplikace pro Android“). Pro iPhone nativní aplikace zatím není – vyžaduje Mac,
  Xcode a účet Apple Developer.
- Odesílání do Meshtastic přes MQTT, Bluetooth brána a mosty s rádiem nejsou ověřené na skutečném hardwaru –
  ověřen je příjem z veřejného brokeru, kodeky a parsery rámců (testy), most v režimu `demo` a Bluetooth brána
  se simulovaným rádiem MeshCore v prohlížeči.
- Dron je ověřený jen se simulovanou telemetrií MAVLink a CRSF, ne se skutečným dronem ani nativním USB v aplikaci.
- Spojení s TAK serverem je ověřené jen proti testovacímu TCP serveru a TLS serveru s klientským certifikátem,
  ne proti skutečnému TAK serveru a ATAK.
- Spojení je šifrované TLS, ne end‑to‑end; server polohy vidí. Kdo má QR kód člena, může se připojit.
