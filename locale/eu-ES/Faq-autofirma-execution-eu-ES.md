# Exekutatzeko arazoak

## Orokorra

### Ez da autofirma irekitzen nabigatzailetik sinadurak exekutatzean

Web nabigatzailetik sinadura-eragiketa bat abiaraztean edo zure _splash_ irudia bistaratzean Autofirma abiarazten ez bada, baina gero eragiketa exekutatzen ez bada, baliteke zure web nabigatzailea Autofirmarekin behar bezala komunikatu ezin izatea.

Autofirma eta web nabigatzailea websocket baten bidez komunikatzen dira, aplikazioak ireki eta ziurtagiri elektroniko batekin zifratuta. Ziurtagiri elektroniko hori ez badago aplikazioaren konfiantzazko ziurtagirien zerrendan, nabigatzaileak ezingo du konexioa ezarri eta sinadura agindua Autofirmara bidali. Arazo hori konpontzeko, egiaztatu lehenik Autofirma ekipoan instalatuta dagoela. Hala bada, ireki aplikazioa eta exekutatu instalazioa leheneratzeko funtzioa (“Menú “`Herramientas” -> “Restaurar la instalación”).

Konexioa berrezartzen ez bada, eskuz instala ditzakezu erabiltzailearen konfiantzazko ziurtagiriak. Horretarako, lehenik eta behin, aurkitu "`Autofirma_ROOT.cer`fitxategia zure sisteman eta instalatu zure nabigatzailea erabiltzen duzun konfiantzazko biltegian.

<b><u>Windows</u></b>

Bilatu "`Autofirma_ROOT.cer`fitxategia direktorio honetan:

- C:\ProgramData\Autofirma

Aurreko direktorioan ez bazaude, bilatu Autofirma instalatzeko direktorioan. Lehenespenez:

- C:\Program Files\Autofirma (64 bit-eko ekipoetan)
- C:\Program Files (x86)\Autofirma (32 biteko ekipoetan)

Windows-en biltegian instalatzeko:

1. Ingalaterra Bi aldiz egingo dugu klik "`Autofirma_ROOT.cer`fitxategiaren gainean.

2. Ingalaterra Sakatu “Instalatu ziurtagiria...” botoia, ziurtagiriaren informazioari buruzko elkarrizketan.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-1.png "Elkarrizketa ziurtagiriaren informazioarekin")

3. Olaizola II Sakatu Hurrengoa botoia.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-2.png "Ziurtatuak inportatzeko laguntzailea")

4. Ingalaterra Hautatu “Jarri ziurtagiri guztiak hurrengo biltegian” aukera, eta sakatu “Aztertu…” botoia.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-3.png "Biltegia hautatzeko aukerarekin hitz egitea")

5. Tiran +29.53 Hautatu “Konfiantzako erroko ziurtapen-erakundeak” biltegia, eta sakatu “Ados”.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-4.png "Elkarrizketa Windowseko barne-biltegiekin")

6. D.B. Ziurtagiria zein biltegira inportatu aukeratu ondoren, “Hurrengoa” botoia sakatuko dugu.

7. Alemania Leiho berriko “Amaitu” botoia sakatuko dugu.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-5.png "Inportazioaren laburpena")

8. Tiran +29.53 Azkenik, ziurtagiria inportatzearen emaitza erakutsiko zaigu.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-6.png "Elkarrizketa inportazioaren emaitzarekin")

Firefox biltegian instalatzeko (bertsioaren arabera alda daiteke):

1. Ingalaterra Nabigatzailearen menutik, "Ezarpenak" aukerara sartuko gara.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-1.png "Doikuntzetara sartzeko aukera")

2. Ingalaterra Ezkerreko paneleko "Pribatutasuna & Segurtasuna" atalera sartuko gara.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-2.png "Pribatutasuna eta segurtasuna" atala)

3. Olaizola II Segurtasun-atalera joan, eta sakatu "Ziurtagiriak ikusi" blokeko "Ziurtagiriak" botoia.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-3.png "Ziurtagirien atala")

4. Ingalaterra Sartu "Agintariak" fitxan, eta sakatu "Inportatu" botoia.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-4.png "Ziurtagirien biltegiko aginteen fitxa")

5. Tiran +29.53 Hautatu "`Autofirma_ROOT.cer`fitxategia, eta sakatu "`Abrir`botoia.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-5.png "Windows-eko fitxategiak hautatzeko elkarrizketa")

6. D.B. Markatu "CA honetan konfiantza izan webguneak identifikatzeko" aukera, eta sakatu "Ados" botoia.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-6.png "Elkarrizketa ziurtagiriak inportatzeko aukerekin")

<b><u>Linux</u></b>

Bilatu "`Autofirma_ROOT.cer`fitxategia direktorio honetan:

- $HOME/./AutoSinadura

Aurreko direktorioan ez bazaude, bilatu Autofirma instalatzeko direktorioan. Lehenespenez:

- /usr/lib/AutoFirma/

Firefox-en biltegian instalatzeko, prozesua Windows-en erabilitakoaren antzekoa da. Jarraitu lehen zerrendatutako jarraibideei.

Ziurtagiria Chrome-n instalatzeko prozesua honako hau da:

1. Ingalaterra Nabigatzailearen menutik, "`Ajustes`" ("`Settings`) aukerara sartuko gara.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-1.png "Doikuntzetara sartzeko aukera")

2. Ingalaterra Ezkerreko paneleko "`Pribatutasuna eta Segurtasuna`" ("`Privacy and security`) atalera sartuko gara.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-2.png "Pribatutasuna eta segurtasuna" atala)

3. Olaizola II "Administrar certificados" ("Manage certificates") atalera joango gara.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-3.png "Ziurtagiriak administratzeko aukera")

4. Ingalaterra Guk instalatutako ziurtagirien zerrendara sartuko gara ("`Installed by you`).

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-4.png "Instalatutako ziurtagiri lokalen pantaila")

5. Tiran +29.53 Sakatu "`Importar`" ("`Import`) botoia, "`Certificados de confianza`" ("`Trusted certificates`) atalekoa.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-5.png "Erabiltzaileak inportatutako ziurtagirien panela")

6. D.B. Hautatu "Autofirma_ROOT.cer" fitxategia, eta sakatu "`Aceptar`".

<b><u>makOS</u></b>

Bilatu "`Autofirma_ROOT.cer`" eta "`EML24)`fitxategiak" direktorio honetan:

- $HOME/Library/Application Support/AutoFirma

Sistemaren biltegian instalatzeko:

1. Ingalaterra Egin klik bi aldiz "`Autofirma_ROOT.cer`fitxategiaren gainean, eta sartu pasahitza, inportatu ahal izateko sistemaren giltzatakoan.

2. Ingalaterra Ireki "Autofirma ROOT" ziurtagiriaren laster-menua zerrendan eta sakatu "Informazioa lortu" aukera.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-macos-import-ca-1.png "Konfiantzazko hornitzaileen ziurtagirien pantaila")

3. Olaizola II Aldatu "Ziurtagiri hau erabiltzean" zerrendaren balioa eta hautatu "Fidatu beti" aukera.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-macos-import-ca-2.png "Elkarrizketa ziurtagiriaren xehetasunarekin")

4. Ingalaterra Itxi leihoa eta baimendu eragiketa erabiltzaile-pasahitza sartuz eskatzen dizutenean.

5. Tiran +29.53 Egin berriro 1etik 4rako urratsak "`autofirma.cer`fitxategiarekin; horrek "`127.0.1`ziurtagiria inportatuko du".

6. D.B. Itxi elkarrizketa eta baimendu eragiketa, zure pasahitza sartuz, hala eskatzen badizu.

Firefox-en biltegian instalatzeko, prozesua Windows-en erabilitakoaren antzekoa da. Jarraitu lehen zerrendatutako jarraibideei.

### Errorea konfigurazio-aukerak fitxategi batetik inportatzean

Konfigurazio-aukerak Autofirman inportatzeko konfigurazio-fitxategi bat sortzen baduzu eta inportatzean errore-mezu hau agertzen bada (“Lehentasun-fitxategia ez da baliozkoa, ez da aldaketarik egingo konfigurazioan”), baliteke erabilitako fitxategia XML baliozkoa ez izatea edo kodetze-arazoren bat izatea. Egiaztatu zure konfigurazio-fitxategia ondo osatuta dagoela eta erabilitako kodea zuzena dela.

## Windows

### Ez da erakusten Windowseko biltegiaren kurba eliptikoaren ziurtagiririk

Java 8ren bertsio zahar batzuek eta Java 11ren lehen bertsioek ez dute utziko Windows-en biltegiko kurba eliptikoaren ziurtagiriak kargatzen. Zure ziurtagiriak biltegian erakusten ez badizkizute, egiaztatu:

- Java 21 edo berriagoa edo, gutxienez, Java 8 edo 11ren bertsio berriago bat exekutatzen ari dela. Autofirmaren “Honi buruz” paneletik kontsulta dezakezu.
- Zure ziurtagiria ez dagoela iraungita.
- Windowseko ziurtagiri-zerrendan zure ziurtagiriak gako pribatua duela agertzen da.
  Zure ziurtagiria Autofirma zuzenean erabiltzean agertzen bada, baina ez web izapide batetik kargatzean, baliteke izapidea mugatzen aritzea zer ziurtagiri mota erabil daitezkeen izapidea sinatzeko eta zure ziurtagiria ez egotea baimendutakoen artean.

## Linux

###Ez da Autofirmaren interfaze grafikoa irekitzen

Linuxen banaketa askok JREren _headless_ bertsioa dute lehenespenez. Bertsio horiek ez dute interfaze grafikorik onartzen; beraz, Autofirmaren interfaze grafikoa ezingo da ireki (nahiz eta kontsola bidezko eragiketak egin ahal izango dituen). Sistemako aplikazio-jaurtitzailetik Autofirma irekitzen saiatzen bazara edo parametrorik gabe kontsolaren bidez exekutatzean ohar hau bistaratzen bada: “`Ezin da ingurune grafikoa sortu. Eskaera kontsola bidezko dei gisa tratatzen da”, oso litekeena da arazo honek eragina izatea.
Arazo hori konpontzeko, instalatu OpenJDK-ren JRE bertsio osoa, konfiguratu Javaren bertsio lehenetsi gisa exekutatzeko (kontsolatik `java`komandoa erabiltzean) eta instalatu Autofirma.

### Autofirmaren laguntza ez da irekitzen

Zenbait ingurunetan, gerta daiteke Autofirmaren interfaze grafikoaren laguntza bistaratzean Firefox nabigatzailea irekitzea eta adieraztea ez dagoela edo ezin dela orria ireki. Arazoa erabilitako Firefox bertsioak sortzen du, ez baitu uzten diskoko web orriak irekitzen. Jakina da, adibidez, Ubunturen bertsio batzuetan lehenespenez dagoen Firefoxen bertsioarekin gertatzen dela hori (Ubuntun berretsia 22.04).
Autofirmaren laguntza ikus dezakezu beste nabigatzaile batetik ireki nahi duzun orri bera irekiz, zure nabigatzailea lehenespenez beste batekin aldatuz edo aurrez instalatutako Firefoxen bertsioa bertsio ofizialarekin ordezkatuz.

## macOS

### Sistemaren pasahitza bikoiztuta eskatzen da sinatzeko

Jokabidea zuzena da. MakOS Sekuoia 15.3.2 bertsiotik aurrera, sistema eragileak erabiltzaileak pasahitza bi aldiz sartzea eskatzen du, bata ziurtagirira sartzeko eta bestea bere sinadura-gakoa erabiltzeko.

### Ez du erakusten fitxategiak macOS-en kargatzeko eta gordetzeko elkarrizketen izenburua

macOS-en bertsio berriek fitxategiak kargatzeko eta gordetzeko elkarrizketen izenburua alde batera uzten dute. Integratzaileak Autofirmaren esku uzten badu sortutako sinadurak hautatzea eta gordetzea, kontu izan beharko luke erabiltzaileari horren berri emateko, uneoro jakin dezan zer eragiketa egiten ari den (sinadurarako datu-fitxategi bat kargatzea, sinadura-fitxategi bat kargatzea kosinadurarako/kontraerasorako, sortutako sinadura bat gordetzea…).
