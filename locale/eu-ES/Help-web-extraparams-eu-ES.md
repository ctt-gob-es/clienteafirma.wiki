# Sinadura-formatuen konfigurazio-propietateak

## Sinadurak CAdES

  <p>CAdES enpresek onartzen dituzten konfigurazio-propietateak zerrendatzen dira hemen. Baliteke aukera horietako batzuek eraginik ez izatea aplikatzen ez diren sinaduretan, hala nola kontralegeetan.</p>  
  <ul>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>
  	<li><code>explicit</code>:Sortzen den sinadurak ez ditu sartu sinatutako datuak. Parea adierazten ez bada, automatikoki konfiguratzen da portaera hori.</li>
  	<li><code>inplicit</code>: geratzen den sinaduran ez dira sartu sinatutako datuak. Sortzen den sinadurak barnean sartu behar du sinatutako datuen kopia bat. Balio hori erabiltzeak tamaina handiko sinadurak sortu ahalko ditu. Sinadura-bilketetan, ez da kontuan hartuko parea eta datuak jatorrizko sinaduran jasota zeuden edo ez dira emango.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>Sinatutako datu-motaren identifikatzailea.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>
  	<li>Sinatutako datu-motaren testu-deskribapena.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren identifikatzailea, CAdES-EPES sinadurak sortzeko beharrezkoa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64, sinadura-politikaren hatz-marka digitalarekin. Nahitaez adierazi behar da parametro hori adierazle poliziakideena bada, eta, halaber, nahitaezkoa da poliziakideHashAlgorithm pareari balioa ematea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash metro-momentuan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-256</code>:poliziametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-384</code>:poliziametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-512</code>:poliziametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu dela adierazten du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Dokumentuaren URLa (normalean PDF), sinadura-politikaren testu-deskribapena duena. Metro-pare hori hautazkoa da, baita CAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>
  <li style="margin-top: 10pt"><code>sartuta OnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: sinaduran sinatzailearen ziurtagiria bakarrik sartu behar dela adierazten du.</li>
  	<li><code>false</code>: Ziurtagiri sinatzailearen ziurtatze-kate osoa sinaduran jarri behar dela adierazten du. Balio lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Dokumentuaren URLa (normalean PDF), sinadura-politikaren testu-deskribapena duena. Metro-pare hori hautazkoa da, baita CAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den hiriarekin. Kodeak UTF-8 izan behar du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionPostCode</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den posta-kodearekin. Kodeak UTF-8 izan behar du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio sinadura egiten den herrialdearekin. Kodeak UTF-8 izan behar du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRolak</code>:</li>
  <ul>
  	<li>Sinatzaileari esleitutako karguak dituzten eremuak gehitzen dizkio sinadurari. Karguak "|" karguarekin bereizi behar dira (eta hau ezin da egon karguaren testuan bertan).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	Aitortuko diren CommitmentTypeIndications kontuaren zenbakia. Hauek dira sinadurarako aitortzen diren arrazoiak. Balio zehatzak commitmentTypeIndicationnIdentifier eta commitmentTypeIndicationnDescription-en bidez zehazten dira, non ‘n’ 0tik propietate honetan adierazitako baliora bitartekoa baita, ken 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:CommitmentTypeIndications n&uacute;mero n (zerotik hasita) "Jatorri-proba" dela ezartzen du.</li>
  	<li><code>2</code>:CommitmentTypeIndications n&uacute;mero n (zerotik hasita) "Jasotze-proba" dela ezartzen du.</li>
  	<li><code>3</code>:CommitmentTypeIndications n&uacute;mero n (zerotik hasita) "Entrega-proba" dela ezartzen du.</li>
  	<li><code>4</code>:CommitmentTypeIndications n&uacute;mero n (zerotik hasita) "Egiaztatze-proba" dela ezartzen du.</li>
  	<li><code>5</code>:CommitmentTypeIndications n&uacute;mero n (zerotik hasita) "Onartze-proba" dela ezartzen du.</li>
  	<li><code>6</code>:CommitmentTypeIndications n&uacute;mero n (zerotik hasita) "Sorkuntza-proba" dela ezartzen du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>CommitmentTypeIndication n&uacute;mero n (aukerako atributua) delakoaren kalifikatzaile osagarri gisa aurkezten diren testu-adierazleen zerrenda, '|' karaktereak bereizita. Normalean OID dira. Zerrendako elementuek ezin dute izan '|' karakterea (hori banatzaile gisa erabiltzen baita).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>true</code>:SigningCertificateV2 atributua gehitu behar da sinaduran.</li>
  	<li><code>false</code> (edo beste balio bat):	SigningCertificate atributua gehitu behar da sinaduran.</li>
  	<li>Zehaztu gabe:	SigningCertificate sartu behar da sinadurak SHA1 sinadura-algoritmo bat erabiltzen badu, eta SigningCertificateV2 gainerako algoritmoetarako.</li>
	</ul>
  </ul>
  
  
## Sinadurak XAdES
  <p>XAdES enpresek onartzen dituzten konfigurazio-propietateak zerrendatzen dira hemen. Baliteke aukera horietako batzuek eraginik ez izatea aplikatzen ez diren sinaduretan, hala nola kontralegeetan.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>insertEnvelopedSignatureOnNodeByXPath</code>:</li>
  <ul>
  	<li>Enveloped sinadura baten kasuan sinadura-nodoa zein nodoren azpian txertatu behar den adierazten du XPath (v1) adierazpenak. Adierazpen horrek nodo baten m&aacute;ak itzultzen baditu, lehenengoa bakarrik erabiltzen da. Adierazpenak ez baditu nodoak itzultzen edo gaizki eraikita badago, salbuespena egingo da. Pare honek Enveloped sinaduretan bakarrik du eragina.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>
  	<li><code>true</code>: Erabili XMLDSig-eko Manifest bat, sinadura-erreferentziekin, erreferentzia horiek zuzenean sinatu beharrean. Ez da kontuan hartzen sinadura-eragiketan. Horri esker, aukerakoa da norakoa eta erreferentzien hatz-markak egiaztatzea.</li>
  	<li><code>false</code>: sinadurak normal sortzen ditu, Manifestik gabe (portaera lehenetsia).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Manifest sinadura baten barruan sinatu nahi diren datuei erreferentzia egiten dien URIa. ‘n’ teklak sinatu nahi diren erreferentzia-zenbakia adierazten du, ‘1’-etik hasita.</li>
  </ul>
  <li style="margin-top: 10pt"><code>precalculatedHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>: manifestean erreferentziatutako datuen aztarna digitalak SHA1 algoritmoaren bidez kalkulatu zirela adierazten du.</li>
  	<li><code>SHA-256</code>: manifestean erreferentziatutako datuen aztarna digitalak SHA-256 algoritmoaren bidez kalkulatu zirela adierazten du.</li>
  	<li><code>SHA-384</code>: manifestean erreferentziatutako datuen aztarna digitalak SHA-284 algoritmoaren bidez kalkulatu zirela adierazten du.</li>
  	<li><code>SHA-512</code>: manifestean erreferentziatutako datuen aztarna digitalak SHA-512 algoritmoaren bidez kalkulatu zirela adierazten du.</li>
	</ul>
<li style="margin-top: 10pt"><code>md<i><b>n</b></i></code>:</li>
  <ul>
  	<li>64. oinarria, ‘n’ erreferentziari lotutako datuen aztarna digitalarekin. Hatz-marken algoritmoa <code>precalculatedHashAlgorithm</code></li> adierazpenean adierazitakoa da.
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>
  	<li>MIME-Type: manifest enpresa bateko “n” erreferentziarekin lotutako datuena. Pare hori adierazi ezean, ‘application/octet-stream’ erabiliko da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>
  	&t=ph> 1 2 3; 1 2 3;Sinatutako datu-motaren OID edo URN, manifest sinadura bateko "n" erreferentziarako. Metro-pare hori <code>mimetype<i><b>n</b></i></code> parearen osagarria da (ez du baztertzen).</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Manifest enpresa bateko "n" erreferentzia informatikoari lotutako datuak kodetzea. Pare hori behar bezala erabiltzen ez bada, baliteke ikerlari baten sinadura sortzea.</li>
  </ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyValue</code>:</li>
  	<ul>
  	<li><code>true</code>: KeyValue nodoa XAdESeko KeyInfo barruan sartzen du (lehenetsitako portaera).</li>
  	<li><code>false</code>: KeyValue nodoa ez da XAdESeko KeyInfo barruan sartzen.</li>
	</ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyName</code>:</li>
  	<ul>
  	<li><code>true</code>: KeyName nodoa XAdESeko KeyInfo barruan sartzen du.</li>
  	<li><code>false</code>: KeyName nodoa ez da sartzen XAdES-eko KeyInfo barruan (lehenetsitako portaera).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidXpathExtra TransformsOnEnveloped</code>:</li>
  	<ul>
  	<li><code>true</code>: ekidin egiten du XPATH2 transformazioa sartzea. Transformazio hori, normalean, kosinadurak ahalbidetzeko erabiltzen da, eta dokumentuko sinadura guztiak ezabatzen ditu edukia bakarrik uzteko. OHARRA: Sinaduretako batek, gutxienez, XPATH aldaketa jasotzen ez duen dokumentu bat sinatzen denean, sinaduraren baliozkotzaileek gaizki baliozkotu dezaketen sinadura-dokumentu bat sortzen da. Hori dela eta, sinaduraren operazioan (ez sinadurarenean) parea erabiltzea baimenduta dago.</li>
  	<li><code>false</code>: XPATH2 transformazioak aukera ematen du sinadurak batzeko; horretarako, dokumentuko sinadura guztiak ezabatzen dira, edukia bakarrik uzteko (portaera lehenetsia).</li>
	</ul>
  <li style="margin-top: 10pt"><code>format</code>:</li>
  	<ul>
  	<li><code>XAdES Enveloping</code>: Enveloping formatuko sinadurak sortzen ditu. Formatu hori erabiltzen da, besterik adierazi ezean.</li>
  	<li><code>XAdES Enveloped</code>: Enveloped formatuko sinadurak sortzen ditu.</li>
  	<li><code>XAdES Detached</code>: Sinadurak sortzen ditu Internally Detached formatuan.</li>
  	<li><code>XAdES Externally Detached</code>: sinadurak sortzen ditu Externally Detached formatuan.</li>
	</ul>
  <li style="margin-top: 10pt"><code>sartuta OnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: sinaduran sinatzailearen ziurtagiria bakarrik sartu behar dela adierazten du.</li>
  	<li><code>false</code>: Ziurtagiri sinatzailearen ziurtatze-kate osoa sinaduran jarri behar dela adierazten du. Balio lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren identifikatzailea (normalean, politikaranzko URL bat, XML formatu prozesagarrian), XAdES-EPES sinadurak sortzeko beharrezkoa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64, sinadura-politikaren hatz-marka digitalarekin. Nahitaez adierazi behar da parametro hori adierazle poliziakideena bada, eta, halaber, nahitaezkoa da poliziakideHashAlgorithm pareari balioa ematea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash metro-momentuan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-256</code>:poliziametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-384</code>:poliziametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-512</code>:poliziametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu dela adierazten du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Dokumentuaren URLa (normalean PDF), sinadura-politikaren testu-deskribapena duena. Metro-pare hori hautazkoa da, baita XAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>
  	<li>Sinadura-politikaren testu-deskribapena. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea. Metro-pare hori hautazkoa da, baita XAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerClaimedRolak</code>:</li>
  <ul>
  	<li>Sinatzaileari esleitutako karguak dituzten eremuak gehitzen dizkio sinadurari. Karguak "|" karguarekin bereizi behar dira (eta hau ezin da egon karguaren testuan bertan). XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den hiriarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den probintziarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostCode</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den posta-kodearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio sinadura egiten den herrialdearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>referencesDigestMethod</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:SHA1 algoritmoa erabiltzen du sinatutako XML erreferentzien hatz-markak kalkulatzeko.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:SHA-256 algoritmoa erabiltzen du sinatutako XML erreferentzien aztarna digitalak kalkulatzeko.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:SHA-512 algoritmoa erabiltzen du sinatutako XML erreferentzien hatz-markak kalkulatzeko. Hauxe da portaera lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>
  	<li>MIME-Type: sinatu beharreko datuak. Pare hori adierazten ez bada, sistema saiatuko da mota detektatzen, gutxi gorabeherako balioa ezarriz (baliteke zuzen-zuzena ez izatea).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>
  	<li>URI, sinatu beharreko datuak kodifikatuta (ikus XMLDSig-eko Object elementuaren dokumentazioa, informazio gehiagorako). Pare hori behar bezala erabiltzen ez bada, baliteke ikerlari baten sinadura sortzea. Sinatu beharreko datuak Base64-n kodetuta ematen badira, baina haien forma deskodetutzat hartu nahi badira, a http://www.w3.org/2000/09/xmldsig#base64 balioa ezarri behar da, eta mimeType parean zehaztu behar da benetako mota. Adibidez, PNG irudi bat sinatzeko, sinadura bere zuzeneko forma bitarrari erreferentzia eginez, Base64-n zuzenean kodetutako irudia eman daiteke, encoding-a http://www.w3.org/2000/09/xmldsig#base64 bezala eta mimeType image/png bezala adieraziz. Balioak URI bat izan behar du beti.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>
  	<li>Irteerako XMLa kodetzea. Balio hori adierazten ez bada, sarrerako XMLtik abiatuta detektatzen saiatzen da (sinatu beharreko datuak XML bat badira).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>OID motako OID edo URN, sinatutako datu-motaren identifikatzailearekin. Parea mimeType parearen osagarria da (ez du baztertzen).</li>
  </ul>
  <li style="margin-top: 10pt"><code>canonicalizationAlgorithm</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/TR/2001/REC-xml-c14n-20010315</code>:XML kanonizatua duen XML 1.0 inklusiboa sinatzen da (balio lehenetsia). </li>
  	<li><code>http://www.w3.org/TR/2001/REC-xml-c14n-20010315#CocComments</code>:XML kanonizatua duen XML 1.0 sinatu da, inklusiboa eta iruzkinak dituena.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#</code>: XMLa 1.0 kanonizatu esklusiboarekin sinatzen da.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#CocComments</code>: XML kanonizatua 1.0 esklusiboarekin sinatzen da, iruzkinekin.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:XAdES izenen espazioaren definizioaren URLa, XAdES 1.3.2 bertsioari dagokiona. Hori da balio lehenetsia.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:XAdES-eko izen-eremuaren definizioaren URLa, XAdES-eko 1.4.1 bertsioari dagokiona. Pare hori ezartzen bada, baliteke signedPropertiesTypeUrl parea ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:XAdESen propietate sinatuen (Signed Properties) motaren definizioaren URLa. Hori da balio lehenetsia.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:XAdES 1.3.2 bertsioko propietate sinatuen (Signed Properties) motaren definizioaren URLa</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:XAdES 1.4.1 bertsioko propietate sinatuen (Signed Properties) motaren definizioaren URLa. Pare hori ezartzen bada, baliteke xadesNamespace metro-parea ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko.</li>
	</ul>
  <li style="margin-top: 10pt"><code>ignoreStyleSheets</code>:</li>
  	<ul>
  	<li><code>true</code>: XML bat estilo-orriekin sinatzen bada, ez dira kontuan hartzen sinatu gabeko hatz lodiak.</li>
  	<li><code>false</code>: XML bat estilo-orriekin sinatzen bada, estilo-orriak ere sinatzen ditu (balio lehenetsia, kontsultatu estilo-orrien sinadurari buruzko ohar gehigarriak).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>
  	<li><code>true</code>: ez du Base64-ren eraldaketarik adierazten, ezta beharrezkoak badira ere.</li>
  	<li><code>false</code>: Base64-n sinatu beharreko datuak barnean kodetu direnean, Base64-ko aldaketak aitortzen ditu (lehenetsitako balioa).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>
  	<li><code>true</code>: galarazi egiten du erabiltzaileari logo grafiko gehigarriak erakustea (adibidez, bide erlatiboekin lotutako estilo-orrien transferentziarako)</li>.
  	<li><code>false</code>: erabiltzaileari logo grafiko osagarriak erakusteko aukera ematen du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>
  	<li>Sinatutako edukiari aplikatu beharreko eraldaketa-kopurua. Ondoren, bikoiti-zenbaki bera adierazi behar da (xmlTransformnType metroak), eta, horren ordez, ondoz ondoko ordinal bat jarri behar da, 0tik hasita (ikus transformazio osagarrien adierazpenari buruzko ohar gehigarriak).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>:Sinatzeko ematen diren datuak dagoeneko Base64-n kodetuta daudela adierazten du, eta eraldaketa gehigarri hori aitortu behar da, sinatu aurretik deskodetzeko. Base64ko eraldaketa hori gehitu egiten zaio datuak Autofirmaren sinaduraren bidez pasatzeko behar den transformazioari.</li>
  	<li><code>http://www.w3.org/TR/1999/REC-xpath-19991116</code>:Edukia XPATH transformazio honen bidez prozesatu behar da sinatu aurretik. XML edukia sinatzen denean bakarrik aplika daiteke.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:Edukia XPATH2 transformazio honen bidez prozesatu behar da sinatu aurretik. XML edukia sinatzen denean bakarrik aplika daiteke.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>
  	<li>Transformazioaren azpimota Onartutako balioak eta horien funtzionalitateak xmlTransformnType fitxan adierazitako balioaren araberakoak dira.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>
  	<li>Transformazioaren gorputza. Onartutako balioak eta horien funtzionalitateak xmlTransformnType eta xmlTransformnSubtype euskarrietan adierazitako balioen araberakoak dira.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>
  	<li>XML batean sinatu nahi den nodoaren identifikatzailea ("Id" atributuaren bidez ezarria).</li>
  </ul>	
<li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	Aitortuko diren CommitmentTypeIndications kontuaren zenbakia. Hauek dira sinadurarako aitortzen diren arrazoiak. Balio zehatzak commitmentTypeIndicationnIdentifier eta commitmentTypeIndicationnDescription-en bidez zehazten dira, non ‘n’ 0-tik hasi eta propietate honetan adierazitako 1 minus balioraino doan.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (zerotik hasita) "Jatorri-proba" dela ezartzen du.</li>
  	<li><code>2</code>:CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (zerotik hasita) "Harrera-proba" dela ezartzen du.</li>
  	<li><code>3</code>:CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (zerotik hasita) "Entrega-proba" dela ezartzen du.</li>
  	<li><code>4</code>:CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (zerotik hasita) "Bidaltze-proba" dela ezartzen du.</li>
  	<li><code>5</code>:CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (zerotik hasita) "Onartze-proba" dela ezartzen du.</li>
  	<li><code>6</code>:CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (zerotik hasita) "Sorkuntza-proba" dela ezartzen du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>
  	<li>Ezarri CommitmentTypeIndications n <i><b>n</b></i> zenbakiaren deskribapena. Atributu hori aukerakoa da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>DocumentationReferences</code>:</li>
  <ul>
  	<li>CommitmentTypeIndication n&uacute;meroaren <i><b>n</b></i> erreferentzia dokumental gisa aurkezten diren URLen zerrenda, '|' eremuak bereizita (aukerako atributua). Zerrendako URLek ezin dute '|' karakterea izan (hori bereizle gisa erabiltzen baita).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>CommitmentTypeIndication n&uacute;meroaren <i><b>n</b></i> kalifikatzaile gehigarri gisa aurkezten diren testu-adierazleen zerrenda, '|' karaktereak bereizita (aukerako atributua). Normalean OID dira. Zerrendako elementuek ezin dute izan '|' karakterea (hori banatzaile gisa erabiltzen baita).</li>
  </ul>
  </ul>

## Sinadurak Faktura elektronikoa

  <p>Faktura elektronikoko (DiarioE) enpresek onartutako konfigurazio-propietateak zerrendatzen dira orain.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den hiriarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den probintziarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostCode</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den posta-kodearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio sinadura egiten den herrialdearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodea.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>
  	XAdESeko izen-eremuaren definizioaren URLa (pare hori erabiltzeak XAdESen egia adieraztea baldintzatu dezake). Pare hori ezartzen bada, baliteke signedPropertiesTypeUrl parea ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>
  	XAdESeko propietate sinatuen (Signed Properties) motaren definizioaren URLa. Pare hori ezartzen bada, baliteke xadesNamespace parea ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko. Ezartzen ez bada, balio lehenetsia erabiltzen da: http://uri.etsi.org/01903#SignedProperties.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signerClaimedRolak</code>:</li>
  	<ul>
  	<li><code>Igorlea</code>: Adierazten du sinatzailea dela fakturaren igorlea. Hori da balio lehenetsia.</li>
  	<li><code>Hartzailea</code>: Adierazten du sinatzailea dela fakturaren hartzailea.</li>
  	<li><code>hirugarrena</code>: adierazten du sinatzailea hirugarrena dela fakturari dagokionez.</li>
  	<li><code>supplier</code>: Adierazten du sinatzailea dela fakturaren igorlea.</li>
  	<li><code>customer</code>: aitortzen du sinatzailea dela fakturaren hartzailea.</li>
  	<li><code>third party</code>: Adierazten du sinatzailea hirugarrena dela fakturari dagokionez.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>:Sinadura-politikaren identifikatzailea 3.1. Hori da balio lehenetsia.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:Marka digitala 3.1 sinaduraren politika konfiguratzeko. Hori da balio lehenetsia.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash metro-momentuan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-256</code>:poliziametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-384</code>:poliziametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-512</code>:poliziametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu dela adierazten du.</li>
	</ul>
  </ul>

## Sinadurak PAdES

  <p>PAdES enpresek onartzen dituzten konfigurazio-propietateak zerrendatzen dira hemen.</p>
  <ul>  
  <li style="margin-top: 10pt"><code>sartuta OnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: sinaduran sinatzailearen ziurtagiria bakarrik sartu behar dela adierazten du.</li>
  	<li><code>false</code>: Ziurtagiri sinatzailearen ziurtatze-kate osoa sinaduran jarri behar dela adierazten du. Balio lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>
  	<li><code>true</code>: Beti sortu berrikuspen bat sinatzean. Dokumentuak PDF 1.7 espezifikazioa (ISO 32000-1:2008) bete behar du</li>
  	<li><code>false</code>: ez sortu berrikuspena lehen sinaduran eta hurrengoetan.</li>
	</ul>
  <li style="margin-top: 10pt"><code>signatureField</code>:</li>
  <ul>
  	<li>Sinadura txertatzeko lehendik dagoen sinadura-eremuaren izena.</li>
  </ul>
   <li style="margin-top: 10pt"><code>signaturePages</code>:</li>
  <ul>
  	<li>Adierazi zer orrialdetan bistaratu behar den sinadura.</li>
  	<li>Balio hauek onartzen ditu:</li>
  	<ul>
	  <li><code>all</code>: dokumentuaren orrialde guztietan ageriko sinadura agertzea adierazteko, balio hori eman beharko zaio. </li>
	  <li><code>append</code>: ageriko sinadura beste orrialde zuri batean agertu behar bada, dokumentuaren amaieran erantsita, balio hori eman beharko zaio.</li>
	  <li>Orrialdea edo orri-zerrenda: Aukera honetan, agertzen den orrialdearen edo orri-tartearen izena aukera daiteke.
	  	ikusgai. Sinadura ikusgarria duen orri bat edo batzuk adierazi nahi izanez gero, orrialde bat eta orri bat baino gehiago jar daitezke. 
	  	komen bereizketa (<code>1,4,7</code>: 1., 4. eta 7. orrialdeetan estanpatzen da), edo orri-tarte bat adierazten da gida baten bidez. 
	  	(<code>1-8</code>: Orrialdeetan estanpatzen da, 1etik 8ra). Aurreko paragrafoan azaltzen den bezala, orrialdeak adierazteko aukera ematen da. 
	  	balio negatiboarekin, non amaieratik hasten baita (<code>1,-1</code>: lehenengoan estanpatzen da, eta azken orrian).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu horizontalarekin, orriaren beheko eta ezkerreko ertzetik ikusten den sinadura-eremuaren beheko eta ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu bertikalarekin, orriaren beheko eta ezkerreko ertzetik ikusten den sinadura-eremuaren beheko eta ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu horizontalarekin, orriaren beheko ezkerreko ertzetik ikusten den sinadura-eremuaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu bertikalarekin, orriaren beheko ezkerreko ertzetik ikusten den sinadura-eremuaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRubricImage</code>:</li>
  <ul>
  	<li>PDF ageriko sinaduran aplikatu beharreko irudiaren JPEG irudia duen fitxategiaren bidea. Halaber, zuzenean adieraz daiteke irudiko 64. oinarria.</li>
  </ul>
  <li style="margin-top: 10pt"><code>atzo 2Text</code>:</li>
  <ul>
  	<li>Ageriko sinaduraren eremuan bistaratzeko testua.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer 2FontFamily</code>:</li>
  <ul>
  	<li><code>0</code>: ikusten den sinaduraren testua Courier iturriarekin bistaratzen da. Hori da balio lehenetsia.</li>
  	<li><code>1</code>: ikusten den sinaduraren testua Helv&eacute;tica iturriarekin erakusten da.</li>
  	<li><code>2</code>: ikusten den sinaduraren testua Times Roman letrarekin bistaratzen da.</li>
  	<li><code>3</code>: ikusten den sinaduraren testua Symbol iturriarekin erakusten da.</li>
  	<li><code>4</code>: ikusten den sinaduraren testua ZapfDingBats iturriarekin bistaratzen da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer 2FontSize</code>:</li>
  <ul>
  	<li>Ikusten den sinaduraren testuaren letra-tamaina.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer 2FontStyle</code>:</li>
  <ul>
  	<li><code>0</code>: Ikus daitekeen sinaduraren testua, estilorik gabe. Balio lehenetsia.</li>
  	<li><code>1</code>: beltzez ikus daitekeen sinaduraren testua.</li>
  	<li><code>2</code>: Sinaduraren testua, letra etzanez.</li>
  	<li><code>4</code>: sinadura ikusgaiaren testua azpimarratuta.</li>
  	<li><code>8</code>: Ageriko sinaduraren testua marratuta.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer 2FontColor</code>:</li>
  <ul>
  	<li><code>black</code>: Ikus daitekeen sinaduraren testua, estilorik gabe. Balio lehenetsia.</li>
  	<li><code>white</code>: ikusten den sinaduraren testua zuria da.</li>
  	<li><code>gray</code>: ikusten den sinaduraren testua grisa da.</li>
  	<li><code>lightGray</code>: ageriko sinaduraren testua gris argia da.</li>
  	<li><code>darkGray</code>: ageriko sinaduraren testua gris iluna da.</li>
  	<li><code>red</code>: ageriko sinaduraren testua gorria da.</li>
  	<li><code>pink</code>: ikusten den sinaduraren testua arrosa kolorekoa da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfusbatCertText</code>:</li>
  <ul>
  	<li><code>true</code>: Ziurtagiriaren CN edo DNtik ateratako eta PDF ageriko sinaduran bistaratutako erabiltzaile-identifikatzaileak okertzen dira. Ez dira kalterik egiten gutxieneko segurtasun-ziurtagirietako datuak. Hori da balio lehenetsia.</li>
  	<li><code>false</code>: Ziurtagiriei buruzko informazioa ez da kaltetzen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>
  	<li>Ikusteko moduan dauden PDFetako erabiltzaile-identifikatzaileak erabiltzeko irizpideak. Ondoko ondare hau erakutsi behar duzu:</li>
		<ul><li><code>karakterea;luzetarako digituak;posizioak;desplazamendua</code></li></ul>
	<li>Ondare honetan:</li>
	<ul>
	  <li><code>caracter</code>: karaktereak itsasteko erabiltzen den karakterea da.</li>
	  <li><code>longitudDigitos</code>: Testu-kate batek izan behar duen gutxieneko d&iacute;gitos kopurua, ofuscartzat jotzeko.</li>
	  <li><code>posizioak</code>: Karaktereak bistaratu behar direla adierazten duen posizio-zerrenda. Komaz bereizitako <code>true/false</code> segida batekin adierazten da zerrenda (','); <code>true</code> ikurrak adierazten du karaktere hori erakutsi egin behar dela, eta <code>false</code> ikurrak, berriz, ez.</li>
	  <li><code>desplazamendua</code>: Pantailaren posizioak desplazatzea onartzen den (<code>true</code>) edo desplazamendua errespetatu behar den (<code>false</code>) adierazten du.</li>
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>Signature</code>:</li>
  <ul>
  	<li><code>default</code>: Sinadura PDFan ikusi ahal izango da, sinaduraren orrialdearekin eta orrialdearekin pareak eman badira. Hori da balio lehenetsia.</li>
  	<li><code>want</code>: erabiltzaileak sinadura ikusgaiaren gunea hautatu behar du. Prozesua bertan behera utziz gero:</li>
	<ul>
	  <li>Eskaerak ageriko sinaduraren alorreko paramentuak (kokapena eta orrialdea) ere barne hartzen baditu, paramentu horiek erabili eta sinadura-prozesuarekin aurrera jarraituko da.</li>
	  <li>Eskaerak ez baditu sinadura ikusgaiaren metro pareak barne hartzen, bertan behera utziko da sinadura-prozesua.</li>
    </ul>
	<li><code>optional</code>: erabiltzaileak aukeratu ahal izango du ageriko sinaduraren eremua sartu nahi duen ala ez. Prozesua bertan behera utziz gero:</li>
	<ul>
	  <li>Eskaerak ageriko sinaduraren alorreko paramentuak (kokapena eta orrialdea) ere barne hartzen baditu, paramentu horiek erabili eta sinadura-prozesuarekin aurrera jarraituko da.</li>
	  <li>Eskaerak ez baditu ageriko sinaduraren eremuaren pareak barne hartzen, ikusten ez den sinadura egingo da.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>Vista Appearance</code>:</li>
  <ul>
  	<li><code>default</code>: PDF ageriko sinadurarako itxura lehenetsia edo, itxurazko parea eman bazitzaizkion, konfiguratutako itxura aplikatuko da. Hori da balio lehenetsia.</li>
  	<li><code>custom</code>: Erabiltzaileak ikus daitekeen sinaduraren itxura aukera dezake. Prozesua bertan behera utziz gero, itxura lehenetsia erabiliko da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRotation</code>:</li>
  <ul>
  	<li><code>0</code>: Ez du izenpetze-eremuko testua aldatzen. Hori da balio lehenetsia.</li>
  	<li><code>90</code>: Sinadura-eremuko testua 90 gradu biratzen du erlojuaren noranzkoan. Sinaduraren irudiaren edozein konfigurazio ez da kontuan hartuko.</li>
  	<li><code>180</code>: 180 gradu apurtu ditu sinadura-eremuaren testua ordu-noranzkoan. Sinaduraren irudiaren edozein konfigurazio ez da kontuan hartuko.</li>
  	<li><code>270</code>: 270 gradu txandakatzen ditu sinadura-eremuaren testua ordu-noranzkoan. Sinaduraren irudiaren edozein konfigurazio ez da kontuan hartuko.</li>
  </ul>
  <li style="margin-top: 10pt"><code>barne QuestionMark</code>:</li>
  <ul>
  	<li><code>true</code>: PDF irakurleari baimena ematen zaio ageriko sinaduraren ondoan marka bat erakusteko, balidatzean lortutako emaitza barneratzen duena. Marka honen itxura erabilitako PDF irakurgailuaren araberakoa da erabat eta honek erabakitzen du erakutsiko den ala ez. Adibidez, baliteke marka ez bistaratzea sinaduraren atzeko irudia definitutakoan.</li>
  	<li><code>false</code>: Ez du uzten marka baliozkotzearen emaitzarekin erakusten. Hori da balio lehenetsia.</li>
  </ul>
  <li style="margin-top: 10pt"><code>image</code>:</li>
  <ul>
  	<li>JPEG irudi-fitxategiaren bide-izena; dokumentuan txertatu behar da, sinatu aurretik. Halaber, zuzenean adieraz daiteke irudiko 64. oinarria. Pareta hori dokumentuaren lehen sinaduran erabil daiteke.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>
  	<li>Irudia txertatu den PDF dokumentuaren orriaren zenbakia.</li>
  	<li><code>0</code>: txertatu orrialde guztietan</li>
  	<li><code>-1</code>: txertatu irudia azken orrialdean.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu horizontalarekin, orrialdearen beheko eta ezkerreko ertzetik irudiaren beheko eta ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu bertikalarekin, orrialdearen ezkerreko beheko ertzetik irudiaren ezkerreko beheko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Koordenatu horizontala duen zenbaki osoa, orrialdearen beheko ezkerreko ertzetik irudiaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu bertikalarekin, orrialdearen beheko ezkerreko ertzetik irudiaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>
  	<li>Fitxategiaren bide-izena, PDFri erantsi beharreko edukia duena. Halaber, datuen 64. oinarria zuzenean adieraz daiteke. attachFileName ezarri behar da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>
  	<li>Fitxategi erantsiari esleitu beharreko izena.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>
  	<li>Erantsitako dokumentuaren deskribapena.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificationLevel</code>:</li>
  <ul>
  	<li><code>0</code>: Sinadura ziurtatu gabe. Izaki hau onarpen-sinadura bati dagokio. Balio lehenetsia da.</li>
  	<li><code>1</code>: Egilearen sinadura ziurtatua. Horrelako sinadura ziurtatuaren ondoren, ezin da dokumenturik aldatu (ezin da sinadurarik gehitu, ez eta formulariorik bete ere).</li>
  	<li><code>2</code>: Egilearen sinadura ziurtatua formularioetarako. Horrelako sinadura ziurtatuaren ondoren, formulario-eremuak betetzea baimentzen da (ezin da sinadurarik gehitu).</li>
  	<li><code>3</code>: Sinadura ziurtatua. Horrelako sinadura ziurtatuaren ondoren, formulario-eremuak betetzea eta onarpensinadurak sortzea baimentzen da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>konpressPdf</code>:</li>
  <ul>
  	<li><code>true</code>: konprimitu sinatutako PDFa, tamaina txikiagoa har dezan. 4. bertsioa edo berriagoa den PDF batean aplikatzen da. Hori da balio lehenetsia.</li>
  	<li><code>false</code>: Sinatutako PDFa ez da inoiz konprimitzen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>
  	<li><code>2</code>: irteerako PDFaren ikuspegia 1.2 dela adierazten da.</li>
  	<li><code>3</code>: irteerako PDFaren ikuspegia 1.3 dela adierazten da.</li>
  	<li><code>4</code>: irteerako PDFaren ikuspegia 1.4 dela adierazten da.</li>
  	<li><code>5</code>: irteerako PDFaren ikuspegia 1.5 dela adierazten da.</li>
  	<li><code>6</code>: irteerako PDFaren ikuspegia 1.6 dela adierazten da.</li>
  	<li><code>7</code>: irteerako PDFaren ikuspegia 1.7 dela adierazten da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureSubFilter</code>:</li>
  <ul>
  	<li>Adierazitako azpiiragazkia. Lehenespenez, oinarrizko sinadurena (adbe.pkcs7.detached erabiltzen da. "ETSI.CAdES.detached" katea erabil daiteke BES sinadurak sortzeko.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>
  	<li>Sinadura egiteko modua.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinatu den hiria.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerContact</code>:</li>
  <ul>
  	<li>Sinatzailearen harremanetarako informazioa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRolak</code>:</li>
  <ul>
  	<li>Sinatzaileak aitortutako rolen zerrenda ("|"k bereizita).</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren identifikatzailea (normalean, politikaranzko URL bat, XML formatu prozesagarrian), XAdES-EPES sinadurak sortzeko beharrezkoa.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>64 oinarri-testua, sinadura-politikaren hatz-marka digitalarekin. Nahitaez adierazi behar da pare hori policyIdentifier-en adierazitako balioa mundu osoan erabil ez badaiteke. Momentu horri balioa ematen bazaio, nahitaezkoa da, halaber, momentu polizialari balioa emateaIdentifierHashAlgorithm.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash metro-momentuan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-256</code>:poliziametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-384</code>:poliziametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu dela adierazten du.</li>
  	<li><code>SHA-512</code>:poliziametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu dela adierazten du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren testu-deskribapena duen dokumenturanzko URLa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>
  	<li>PDFa irekitzeko pasahitza. Ez da onartzen AES-256 ziurtagiriekin edo algoritmoarekin zifratutako PDF dokumentuen sinadura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>
  	<li><code>true</code>: ez du eteten sinadura-prozesua, erabiltzailearen elkarreragina eskatuz.</li>
  	<li><code>false</code>: Erabiltzaileari logoak erakusten dizkio, sinatzeko baimena edo datu osagarria behar badu. Hori da balio lehenetsia.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: PDF dokumentu ziurtatuak sinatzeko aukera ematen du. Emaitzak PDFko aurreko sinadurak baliogabetu ditzake.</li>
  	<li><code>false</code>: Errore bat gertatu da PDF dokumentu ziurtatuak sinatzean.</li>
  	<li>Ez da egin: Sarrerako PDF dokumentua ziurtatuta badago, erabiltzaileari jakinaraziko zaio sinadurak aurreko sinadurak baliogabetu ditzakeela eta eragiketa sinatu edo bertan behera utzi erabaki dezakeela.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: PDF dokumentu ziurtatuak sinatzeko aukera ematen du. Emaitzak PDFko aurreko sinadurak baliogabetu ditzake.</li>
  	<li><code>false</code>: Errore bat gertatu da PDF dokumentu ziurtatuak sinatzean.</li>
  	<li>Ez da egin: Sarrerako PDF dokumentua ziurtatuta badago, erabiltzaileari jakinaraziko zaio sinadurak aurreko sinadurak baliogabetu ditzakeela eta eragiketa sinatu edo bertan behera utzi erabaki dezakeela.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowingCosigningUnregisteredSignatures</code>:</li>
  <ul>
  	<li><code>true</code>: PDF dokumentuak sinatzeko aukera ematen du, aurretik erregistratu gabeko sinadurekin.</li>
  	<li><code>false</code>: Ez du uzten aurretik erregistratu gabeko sinadurak dituzten PDF dokumentuak sinatzen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: signingCertificateV2 atributua erabiltzen da sinaduretan.</li>
  	<li><code>false</code>: signingCertificateV1 atributua erabiltzen da sinaduretan.</li>
  	<li>Ez da egin: signingCertificateV1 atributua erabiltzen da SHA1mccRSA sinaduretan, eta signingCertificateV2 gainerakoetan.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReseredSize</code>:</li>
  <ul>
  	<li>PDFan sartuko den sinaduraren tamaina maximoa bytetan. Lehenespenez, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: signingCertificateV2 atributua erabiltzen da sinaduretan.</li>
  	<li><code>false</code>: signingCertificateV1 atributua erabiltzen da sinaduretan.</li>
  	<li>Ez da egin: signingCertificateV1 atributua erabiltzen da SHA1mccRSA sinaduretan, eta signingCertificateV2 gainerakoetan.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>
  	<li><code>true</code>: Ez da PDF Shadow Attack-ik egiaztatu behar aurreko sinadurak baliozkotzen ari diren bitartean.</li>
  	<li><code>false</code>: Shadow Attack PDFa egiaztatu behar da aurreko sinadurak baliozkotzen diren bitartean, eta, atzemanez gero, sinadura baliogabetu egingo da.</li>
  	<li>Ez da egin: Shadow Attack PDFa egiaztatu behar da aurretiazko sinadurak baliozkotzen diren bitartean, eta, detektatuz gero, erabiltzaileari galdetu behar zaio eragiketarekin jarraitu behar duen ala ez.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModifiedForm</code>:</li>
  <ul>
  	<li><code>true</code>: ez dira egiaztatuko dokumentuaren formularioetako aldaketak, ezta Shadow Attack PDFa ere, aurretiazko sinadurak baliozkotzen ari diren bitartean.</li>
  	<li><code>false</code>: Aurretiazko sinadurak baliozkotzean, dokumentuaren formularioetako aldaketak egiaztatzen dira, eta, detektatuz gero, sinatu egiten dira.</li>
  	<li>Ez da egin: Aurretiazko sinadurak baliozkotzen diren bitartean, dokumentuaren formularioak aldatu diren egiaztatuko da, eta, detektatu bada, erabiltzaileari galdetuko zaio eragiketarekin jarraitu behar duen ala ez.</li>
  </ul>
  </ul>
