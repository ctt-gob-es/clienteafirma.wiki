# Ageriko sinadura konfiguratzeko elkarrizketa PDF

Interfaze honen bidez, propietate hauek konfigura daitezke sinadura ikusgairako:

- Sinaduran jarri beharreko testua.
- Testuaren errotazioa.
- Testuaren formatua; testuaren ezaugarri hauek konfigura daitezke:
  - Iturria.
  - Tamaina.
  - Kolorea.
  - Estiloa.
- Irudia erantsi.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-panelpdf-1-eu-ES.png)

Interfazeak hiru atal ditu. Lehen atalean, dokumentuaren lehen hautatutako eremuan hautatutako propietateak nola geratuko diren azaltzen duen aurrebista dago, gutxi gorabehera.

Sinaduran irudi bat sartzeko, aurrebista horren gainean klik egin behar da, eta horrek fitxategiak hautatzeko menu bat irekiko du irudia aukeratzeko. Halaber, irudi bat sar dezakezu fitxategia aurrebistako panelean arrastatuz.
edo "Arakatu" botoiaren bidez eskuragarri dagoen aukeraketa-elkarrizketaren bidez.
Sartutako irudi bat kentzeko, aurrebistaren gainean eskuineko klik egin behar da (eskuineko klik egin eta irudirik sartu ez bada, kendu ordez sartu ahal izango da).

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-panelpdf-2-eu-ES.png)

Bigarren atalak sinaduran sartu nahi den testua sartzeko eremua eta testuaren propietate konfiguragarriak ditu.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-panelpdf-3-eu-ES.png)

Eremu honek testu bat du lehenespenez elkarrizketari ekitean, eta, aldatzen ez bada, PDFan inprimatuko da.

Testuak gako-hitz batzuk izan ditzake, eta horiek sinadura-ziurtagiriaren titularraren edo jaulkitzailearen testu egokiekin ordezkatuko dira:

- `$$SUBJECTCN$$`: Izena arrunta (CN, Common Name) sinadura ziurtagiriaren titularraren X.500 Principal barruan.

- `$$ISSUERCN$$`: Izena arrunta (CN, Common Name) sinadura ziurtagiriaren jaulkitzailearen X.500 Principal barruan.

- `$$CERTSERIAL$$`: Sinadura-ziurtagiriaren serie-zenbakia.

- `$$SIGNDATE=PATROIA$$`: Sinaduraren data, non PATROIA data zein formatutan erakutsi behar den adierazi behar duen, Oraclek SimpleDateFormat klaserako definitutako eskemari jarraituz.

- `$$GIVENNAME$$`: Ziurtagirian aitortutako titularraren izena. Baliteke balio hori ziurtagirian ez agertzea; kasu horretan, patroiaren ordez kate hutsa jarriko da. Autofirma 1.6.4 bertsioan sartuta.

- `$SURNAME$$`: Ziurtagirian aitortutako titularraren abizenak. Baliteke balio hori ziurtagirian ez agertzea; kasu horretan, patroiaren ordez kate hutsa jarriko da.

- `$$ORGANIZATION$$`Ziurtagirian adierazitako titularraren erakundea. Baliteke balio hori ziurtagirian ez agertzea; kasu horretan, patroiaren ordez kate hutsa jarriko da. Autofirma 1.6.4 bertsioan sartuta.

- `$$REASON$$`: PDFa sinatzeko arrazoia: PDFa sinatzeko arrazoia. Baliteke balio hori ezarrita ez agertzea; kasu horretan, patroiaren ordez kate hutsa agertuko da. Autofirma 1.6.4 bertsioan sartuta.

- `$$LOCATION$$`: PDFa sinatzen den hiria. Balio hau ezarri gabe ager daiteke, eta kasu horretan eredua kate hutsarekin ordezkatuko da. 1.6.4 Autofirman sartua.

- `$$CONTACT$$`: PDFko sinatzailearen harremanetarako informazioa. Balio hau ezarri gabe ager daiteke, eta kasu horretan eredua kate hutsarekin ordezkatuko da. Autofirma 1.6.4 bertsioan sartuta.

- `$$PSEUDONYM$$`Ziurtagiriaren izengoitia. Baliteke balio hori ziurtagirian ez agertzea, eta kasu horretan eredua kate huts batekin ordezkatuko da. Autofirma 1.9 bertsioan sartuta.

- `$$OU$$`: Ziurtagiriaren Antolakuntza Unitatea (OU, Organization Unit). Baliteke balio hori ziurtagirian ez agertzea, eta kasu horretan eredua kate huts batekin ordezkatuko da. Autofirma 1.9 bertsioan sartuta.

- `$$OUS$$`: Ziurtagiriaren Antolaketa Unitateak, baldin eta ziurtagiriak antolakuntza-unitate bati edo gehiagori buruzko informazioa badu. Baliteke balio hori ziurtagirian ez agertzea, eta kasu horretan eredua kate huts batekin ordezkatuko da. Autofirma 1.9 bertsioan sartuta.

- `$$TITLE$$`: Ziurtagiriaren titularraren lanpostuari edo rolari buruzko informazioa. Baliteke balio hori ziurtagirian ez agertzea, eta kasu horretan eredua kate huts batekin ordezkatuko da. Autofirma 1.9 bertsioan sartuta.

Adibidez, `Nork sinatua: $$SUBJECTCN$ egun honetan: $$SIGNDATE=dd/MM/yyyy$`. Azkenean, PDFan, honela agertuko da: "Juan Ejemplo Español sinatua 2016/01/04an". Sinatze-ziurtagiriaren titularraren CN "Juan Ejemplo Español" dela eta sinadura "2016/01/04" dela suposatzen da.

Testua konfiguratzeko aukerak testu osoari aplikatuko zaizkio, eta ez haren zati jakin batzuei.

"Konfigurazioa gogoratu" laukia markatuta badago, konfiguratutako aukerak ezarrita agertuko dira etorkizuneko ageriko sinadura-eragiketetan.
