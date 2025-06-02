# Sinadura-formatuen konfigurazio-propietateak

## Sinadurak CAdES

  <p>Ondoren zerrendatzen dira CAdES sinadurek onartzen dituzten konfigurazio-propietateak. Baliteke aukera horietako batzuek eraginik ez izatea aplikatzen ez diren sinaduretan, hala nola kontralegeetan.</p>  
  <ul>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>
  	<li><code>explicit</code>:Sortzen den sinadurak ez ditu sartuko sinatutako datuak. mode parametroa adierazten ez bada, portaera hori automatikoki konfiguratzen da.</li>
  	<li><code>inplicit</code>: sinaduraren barruan ez dira sartuko sinatutako datuak. Sortuko den sinadurak barnean izango du sinatutako datuen kopia bat. Balio hori erabiltzeak tamaina handiko sinadurak sor litzake. Baterako sinaduretan, parametro hori ez da kontuan hartuko datuak jatorrizko sinaduran jasota zeuden ala ez.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>Sinatutako datu-motaren identifikatzailea.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>
  	<li>Sinatutako datu-motaren hitzez hitzeko deskribapena.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren identifikatzailea, CAdES-EPES sinadurak sortzeko beharrezkoa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64, sinadura-politikaren aztarna digitalarekin. Parametro hori adierazi behar da policyIdentifier ere adierazi bada, eta policyIdentifierHashAlgorithm parametroari ere eman behar zaio balioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-256</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-384</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-512</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu zela adierazten du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren testu-deskribapena duen dokumentura sartzeko URLa (normalean PDF). Parametro hori hautazkoa da, baita CAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>
  <li style="margin-top: 10pt"><code>sartuta OnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: sinaduran sinatzailearen ziurtagiria bakarrik sartu behar dela adierazten du.</li>
  	<li><code>false</code>: Ziurtagiri sinatzailearen ziurtatze-kate osoa sinaduran jarri behar dela adierazten du. Balio lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren testu-deskribapena duen dokumentura sartzeko URLa (normalean PDF). Parametro hori hautazkoa da, baita CAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den hiriarekin. Kodifikazioak UTF-8 izan behar du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionPostCode</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den posta-kodearekin. Kodifikazioak UTF-8 izan behar du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den herrialdearekin. Kodifikazioak UTF-8 izan behar du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRolak</code>:</li>
  <ul>
  	<li>Sinatzaileari esleitutako karguak dituzten eremuak gehitzen dizkio sinadurari. Karguak "|" karakterearekin bereizi behar dira (eta hau ezin da kargu baten testuan bertan egon).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>Aitortuko den CommitmentTypeIndications kopurua. Hauek dira sinadurarako aitortzen diren arrazoiak. Balio zehatzak commitmentTypeIndicationnIdentifier eta commitmentTypeIndicationnDescription-en bidez zehazten dira, non ‘n’ 0tik propietate honetan adierazitako baliora bitartekoa baita, ken 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:CommitmentTypeIndications n (zerotik hasita) "Jatorri-proba" dela ezartzen du.</li>
  	<li><code>2</code>:CommitmentTypeIndications n (zerotik hasita) "Jasotze-proba" dela ezartzen du.</li>
  	<li><code>3</code>:CommitmentTypeIndications n (zerotik hasita) "Entrega-proba" dela ezartzen du.</li>
  	<li><code>4</code>:CommitmentTypeIndications n (zerotik hasita) "Bidalketa-proba" dela ezartzen du.</li>
  	<li><code>5</code>:CommitmentTypeIndications n (zerotik hasita) "Onarpen-proba" dela ezartzen du.</li>
  	<li><code>6</code>:CommitmentTypeIndications n (zerotik hasita) "Sorkuntza-proba" dela ezartzen du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Testuko adierazleen zerrenda, '|' karakterearen bidez bereizita, CommitmentTypeIndication n zenbakiaren (aukerako atributua) kalifikatzaile osagarri gisa aurkezten direnak. Normalean OID dira. Zerrendako elementuek ezin dute '|' karakterea izan (hori bereizle gisa erabiltzen baita).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>true</code>:SigningCertificateV2 atributua sartuko da sinaduran.</li>
  	<li><code>false</code> (edo beste balio bat):	SigningCertificate atributua sartuko da sinaduran.</li>
  	<li>Zehaztu gabe:	SigningCertificate sartuko da sinadurak SHA1 sinadura-algoritmo bat erabiltzen badu, eta SigningCertificateV2 gainerako algoritmoetarako.</li>
	</ul>
  </ul>
  
  
## Sinadurak XAdES
  <p>Hona hemen XAdES enpresek onartzen dituzten konfigurazio-propietateak. Baliteke aukera horietako batzuek eraginik ez izatea aplikatzen ez diren sinaduretan, hala nola kontralegeetan.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>insertEnvelopedSignatureOnNodeByXPath</code>:</li>
  <ul>
  	<li>XPath (v1) adierazpena; Enveloped sinadura baten kasuan, sinadura-nodoa zer nodoren azpian txertatu behar den adierazten du. Adierazpenak nodo bat baino gehiago itzultzen badu, lehenengoa bakarrik erabiltzen da. Adierazpenak ez baditu nodoak itzultzen edo gaizki eraikita badago, salbuespen bat botako da. Parametro horrek Enveloped sinaduretan bakarrik du eragina.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>
  	<li><code>true</code>: Erabili XMLDSig-eko Manifest bat, sinadura-erreferentziekin, erreferentzia horiek zuzenean sinatu beharrean. Ez da kontuan hartzen berrespen-eragiketan. Horri esker, norakoa eta erreferentzien hatz-markak egiaztatzea aukerakoa da.</li>
  	<li><code>false</code>: sinadurak normal sortzen ditu, Manifestik gabe (portaera lehenetsia).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Manifest sinadura baten barruan sinatu nahi diren datuei erreferentzia egiten dien URIa. ‘n’ ikurrak sinatu nahi diren erreferentzia-zenbakien arteko bat adierazten du, ‘1’ ikurretik hasita.</li>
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
  	<li>64. oinarria, ‘n’ erreferentziari lotutako datuen aztarna digitalarekin. Hatz-markaren algoritmoa <code>precalculatedHashAlgorithm</code></li> adierazpenean adierazitakoa izango da.
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>
  	<li>MIME-Type: manifest enpresa bateko “n” erreferentziarekin lotutako datuena. Parametro hori adierazi ezean, ‘application/octet-stream’ mota erabiliko da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Manifest enpresa bateko ‘n’ zenbakiko erreferentziarako sinatutako datu-motaren OID edo URN. Parametro hori <code>mimetype<i><b>n</b></i></code> parametroaren osagarria da (ez du baztertzen).</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Manifest enpresa batean, ‘n’ zenbakiko erreferentziarekin lotutako datuak kodetzea. Parametro hori gaizki erabiliz gero, sinadura baliogabea sor daiteke.</li>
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
  	<li><code>true</code>: XPATH2 transformazioa sartzea eragozten du. Normalean, kosinadurak ahalbidetzeko gehitzen da, eta dokumentuko sinadura guztiak ezabatzen ditu, edukia bakarrik uzteko. OHARRA: Sinaduretako batek gutxienez XPATH transformazioa jasotzen ez duen dokumentu bat sinatzen bada, sinaduraren baliozkotzaileek oker balidatu ahal izango duten sinadura-dokumentu bat sortuko da. Horregatik, parametro hori sinadura-eragiketan bakarrik erabil daiteke (ez sinadura-eragiketan).</li>
  	<li><code>false</code>: XPATH2 transformazioak aukera ematen du sinadurak ezabatzeko, dokumentuko sinadura guztiak ezabatuz eta edukia soilik utziz (portaera lehenetsia).</li>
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
  	<li>Cadena Base 64, sinadura-politikaren aztarna digitalarekin. Parametro hori adierazi behar da policyIdentifier ere adierazi bada, eta policyIdentifierHashAlgorithm parametroari ere eman behar zaio balioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-256</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-384</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-512</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu zela adierazten du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>Sinadura-politikaren testu-deskribapena duen dokumentura sartzeko URLa (normalean PDF). Parametro hori hautazkoa da, baita XAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>
  	<li>Sinadura-politikaren hitzez hitzeko deskribapena. XML bat sinatzen bada, testu erabiliaren kodifikazioak sinatutako XMLra egokitu behar du. Parametro hori hautazkoa da, baita XAdES-EPES sinadurak sortu nahi badira ere.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerClaimedRolak</code>:</li>
  <ul>
  	<li>Sinatzaileari esleitutako karguak dituzten eremuak gehitzen dizkio sinadurari. Karguak "|" karakterearekin bereizi behar dira (eta hau ezin da kargu baten testuan bertan egon). XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den hiriarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den probintziarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostCode</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den posta-kodearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den herrialdearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>referencesDigestMethod</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:SHA1 algoritmoa erabiltzen du sinatutako XML erreferentzien aztarna digitalak kalkulatzeko.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:SHA-256 algoritmoa erabiltzen du sinatutako XML erreferentzien aztarna digitalak kalkulatzeko.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:SHA-512 algoritmoa erabiltzen du sinatutako XML erreferentzien aztarna digitalak kalkulatzeko. Hauxe da portaera lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>
  	<li>MIME-Type: sinatu beharreko datuak. Parametro hori adierazi ezean, sistema saiatuko da mota detektatzen, eta hurbilena ezarriko du (agian ez da zuzena izango).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>
  	<li>URI, sinatu beharreko datuen kodifikazioarekin (informazio gehiago izateko, ikus XMLDSig-eko Object elementuaren dokumentazioa). Parametro hori behar bezala erabiltzen ez bada, sinadura baliogabea sor daiteke. Aurrez Base64-n kodetutako sinatu beharreko datuak ematen badira, baina haien forma deskodetutzat hartu nahi badira, a http://www.w3.org/2000/09/xmldsig#base64 balioa ezarri behar da eta mimeType parametroan zehaztu behar da tasa erreala. Adibidez, PNG irudi bat sinatzeko, sinadura bere zuzeneko forma bitarrari erreferentzia eginez, Base64-n zuzenean kodetutako irudia eman daiteke, encoding-a http://www.w3.org/2000/09/xmldsig#base64 bezala eta mimeType image/png bezala adieraziz. Balioak URI bat izan behar du beti.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>
  	<li>Irteerako XMLren kodifikazioa. Balio hori adierazten ez bada, sarrerako XMLtik abiatuta detektatzen saiatzen da (sinatu beharreko datuak XML bat badira).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>OID motako OID edo URN, sinatutako datu-motaren identifikatzailearekin. Parametro hori mimeType parametroaren osagarria da (ez du baztertzen).</li>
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
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:XAdES-eko izen-tartea definitzeko URLa, XAdES-eko 1.3.2 bertsioari dagokiona. Hori da balio lehenetsia.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:XAdES-eko izen-tartea definitzeko URLa, XAdES-eko 1.4.1 bertsioari dagokiona. Parametro hori ezartzen bada, baliteke signedPropertiesTypeUrl parametroa ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:XAdESen propietate sinatuen (Signed Properties) motaren definizioaren URLa. Hori da balio lehenetsia.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:XAdES 1.3.2 bertsioko propietate sinatuen (Signed Properties) mota definitzeko URLa.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:XAdES 1.4.1 bertsioko propietate sinatuen (Signed Properties) motaren definizioaren URLa. Parametro hori ezarriz gero, baliteke xadesNamespace parametroa ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko.</li>
	</ul>
  <li style="margin-top: 10pt"><code>ignoreStyleSheets</code>:</li>
  	<ul>
  	<li><code>true</code>: XML bat estilo-orriekin sinatzen bada, ez ditu kontuan hartzen eta sinatu gabe uzten ditu.</li>
  	<li><code>false</code>: XML bat estilo-orriekin sinatzen bada, estilo-orriak ere sinatzen ditu (balio lehenetsia, kontsultatu estilo-orrien sinadurari buruzko ohar gehigarriak).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>
  	<li><code>true</code>: ez du Base64-ren eraldaketarik adierazten, ezta beharrezkoak badira ere.</li>
  	<li><code>false</code>: Base64-n sinatu beharreko datuak barnean kodetu direnean, Base64-ko aldaketak aitortzen ditu (lehenetsitako balioa).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>
  	<li><code>true</code>: galarazi egiten du erabiltzaileari elkarrizketa grafiko osagarriak erakustea (adibidez, bide erlatiboekin lotutako estilo-orriak dereferentziatzeko).</li>
  	<li><code>false</code>: erabiltzaileari elkarrizketa grafiko osagarriak erakusteko aukera ematen dio.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>
  	<li>Sinatutako edukiari aplikatu beharreko eraldaketa-kopurua. Ondoren, xmlTransformnType parametro kopuru bera adierazi behar da, n beharrean ondoz ondoko ordinal bat jarriz, 0tik hasita (ikus ohar gehigarriak, eraldaketa gehigarriak adierazteko).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>:Adierazten du sinatzeko ematen diren datuak Base64-n kodetuta daudela dagoeneko, eta eraldaketa gehigarri hori deklaratu egin behar dela, sinatu aurretik deskodetzeko. Base64 transformazio hori datuak Autofirmaren sinadura-metodoen bidez pasatzeko behar den transformazioaren gehigarria da.</li>
  	<li><code>http://www.w3.org/TR/1999/REC-xpath-19991116</code>:Edukia XPATH transformazio honen bidez prozesatu behar da sinatu aurretik. XML edukia sinatzen denean bakarrik aplika daiteke.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:Edukia XPATH2 transformazio honen bidez prozesatu behar da sinatu aurretik. XML edukia sinatzen denean bakarrik aplika daiteke.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>
  	<li>n transformazioaren azpimota. Onartutako balioak eta horien funtzionalitateak xmlTransformnType fitxan adierazitako balioaren araberakoak dira.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>
  	<li>Transformazioaren gorputza n. Onartutako balioak eta horien funtzionalitateak xmlTransformnType eta xmlTransformnSubtype euskarrietan adierazitako balioen araberakoak dira.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>
  	<li>XML batean sinatu nahi den nodoaren identifikatzailea ("Id" atributuaren bidez ezarria).</li>
  </ul>	
<li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>Aitortuko den CommitmentTypeIndications kopurua. Hauek dira sinadurarako aitortzen diren arrazoiak. Balio zehatzak commitmentTypeIndicationnIdentifier eta commitmentTypeIndicationnDescription-en bidez zehazten dira, non ‘n’ 0-tik hasi eta propietate honetan adierazitako 1 minus balioraino doan.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:CommitmentTypeIndications <i><b>n</b></i> zenbakia (zerotik hasita) "Jatorri-proba" dela ezartzen du.</li>
  	<li><code>2</code>:CommitmentTypeIndications <i><b>n</b></i> zenbakia (zerotik hasita) "Jasotze-proba" dela ezartzen du.</li>
  	<li><code>3</code>:CommitmentTypeIndications <i><b>n</b></i> zenbakia (zerotik hasita) "Entrega-proba" dela ezartzen du.</li>
  	<li><code>4</code>:CommitmentTypeIndications <i><b>n</b></i> zenbakia (zerotik hasita) "Bidaltze-proba" dela ezartzen du.</li>
  	<li><code>5</code>:CommitmentTypeIndications <i><b>n</b></i> zenbakia (zerotik hasita) "onarpen-proba" dela ezartzen du.</li>
  	<li><code>6</code>:CommitmentTypeIndications <i><b>n</b></i> zenbakia (zerotik hasita) "Sorkuntza-proba" dela ezartzen du.</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>
  	<li>CommitmentTypeIndications <i><b>n</b></i> zenbakiaren deskribapena ezartzen du. Atributu hori aukerakoa da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>DocumentationReferences</code>:</li>
  <ul>
  	<li>CommitmentTypeIndication <i><b>n</b></i> zenbakiaren erreferentzia dokumental gisa aurkezten diren '|' karakterearen araberako URLen zerrenda (aukerako atributua). Zerrendako URLek ezin dute '|' karakterea izan (hori bereizle gisa erabiltzen baita).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>CommitmentType Indication <i><b>n</b></i> zenbakiaren kalifikatzaile gehigarri gisa aurkezten diren '|' karakterearen araberako testu-adierazleen zerrenda (aukerako atributua). Normalean OID dira. Zerrendako elementuek ezin dute '|' karakterea izan (hori bereizle gisa erabiltzen baita).</li>
  </ul>
  </ul>

## Faktura elektronikoaren sinadurak

  <p>Ondoren, faktura elektronikoko enpresek (DiarioE) onartzen dituzten konfigurazio-propietateak zerrendatzen dira.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den hiriarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den probintziarekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostCode</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den posta-kodearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Sinadurari eremu bat gehitzen dio, sinadura egiten den herrialdearekin. XML bat sinatzen bada, sinatutako XMLra egokitu behar da erabilitako testuaren kodifikazioa.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>
  	XAdESeko izen-tartea definitzeko <li>URLa (parametro hori erabiltzeak XAdESeko bertsio-deklarazioa baldintzatu dezake). Parametro hori ezartzen bada, baliteke signedPropertiesTypeUrl parametroa ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>
  	XAdESen sinatutako propietateen motaren definizioaren URLa (Signed Properties). Parametro hori ezartzen bada, baliteke xadesNamespace parametroa ere ezarri behar izatea, XAdESen bertsioan inkoherentziak saihesteko. Ezartzen ez bada, balio lehenetsia erabiltzen da: http://uri.etsi.org/01903#SignedProperties.</li>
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
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:Sinadura-politika konfiguratzeko aztarna digitala 3.1. Hori da balio lehenetsia.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-256</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-384</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-512</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu zela adierazten du.</li>
	</ul>
  </ul>

## Sinadurak PAdES

  <p>Hona hemen PAdES sinadurek onartzen dituzten konfigurazio-propietateak.</p>
  <ul>  
  <li style="margin-top: 10pt"><code>sartuta OnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: sinaduran sinatzailearen ziurtagiria bakarrik sartu behar dela adierazten du.</li>
  	<li><code>false</code>: Ziurtagiri sinatzailearen ziurtatze-kate osoa sinaduran jarri behar dela adierazten du. Balio lehenetsia.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>
  	<li><code>true</code>: Beti sortuko duzu berrikuspena sinatzean. Dokumentuak PDF 1.7 zehaztapena (ISO 32000-1:2008) bete behar du</li>
  	<li><code>false</code>: Ez duzu berrikuspenik sortuko lehen sinaduran, eta bai hurrengoetan.</li>
	</ul>
  <li style="margin-top: 10pt"><code>signatureField</code>:</li>
  <ul>
  	<li>Sinadura txertatzeko lehendik dagoen sinadura-eremuaren izena.</li>
  </ul>
   <li style="margin-top: 10pt"><code>signaturePages</code>:</li>
  <ul>
  	<li>Adierazi zein orrialdetan bistaratu behar den sinadura.</li>
  	<li>Balio hauek onartzen ditu:</li>
  	<ul>
	  <li><code>all</code>: dokumentuaren orrialde guztietan ageriko sinadura agertzea adierazteko, balio hori eman beharko zaio. </li>
	  <li><code>append</code>: ikusten den sinadurak dokumentuaren amaieran erantsitako orri zuri berri batean agertu behar badu, balio hori eman beharko zaio.</li>
	  <li>Orria edo orri-zerrenda: Aukera honen bidez, sinadura zein orrialdetan agertuko den hauta daiteke
	  	ikusgai. Ageriko sinadura duen orri bat edo gehiago adierazi nahi izanez gero, orri bakoitza orri batekin adieraz daiteke. 
	  	komak bereiztea (<code>1,4,7</code>: 1., 4. eta 7. orrialdeetan estanpatzen da) edo orrialde-tarte bat adieraztea gidoi baten bidez 
	  	(<code>1-8</code>: 1etik 8ra bitarteko orrialdeetan estanpatzen da). Aurreko paragrafoan azaltzen den bezala, orrialdeak adierazteko aukera ematen da 
	  	balio negatiboarekin, non amaieratik hasiko baita (<code>1,-1</code>: Lehenengo eta azken orrian estanpatuko da).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu horizontalarekin, orriaren beheko eta ezkerreko ertzetik ikusten den sinadura-eremuaren beheko eta ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu bertikala duena, orrialdearen beheko ezkerreko ertzetik ikusten den sinadura-eremuaren beheko ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu horizontalarekin, orrialdearen beheko ezkerreko ertzetik ikusten den sinadura-eremuaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu bertikala duena, orrialdearen beheko ezkerreko ertzetik ikusten den sinadura-eremuaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRubricImage</code>:</li>
  <ul>
  	<li>PDF ageriko sinaduran aplikatu beharreko irudiaren JPEG irudia duen fitxategiaren bidea. Irudiaren 64. oinarria ere zuzenean adieraz daiteke.</li>
  </ul>
  <li style="margin-top: 10pt"><code>atzo 2Text</code>:</li>
  <ul>
  	<li>Ageriko sinaduraren eremuan bistaratzeko testua.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer 2FontFamily</code>:</li>
  <ul>
  	<li><code>0</code>: ikusten den sinaduraren testua Courier letra-tipoarekin bistaratuko da. Hori da balio lehenetsia.</li>
  	<li><code>1</code>: ageriko sinaduraren testua Helvetica letra-tipoarekin bistaratuko da.</li>
  	<li><code>2</code>: ageriko sinaduraren testua Times Roman letra-tipoarekin bistaratuko da.</li>
  	<li><code>3</code>: ikusten den sinaduraren testua Symbol letrarekin bistaratuko da.</li>
  	<li><code>4</code>: ageriko sinaduraren testua ZapfDingBats letra-tipoarekin bistaratuko da.</li>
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
  	<li><code>white</code>: ikusten den sinaduraren testua zuria izango da.</li>
  	<li><code>gray</code>: ikusten den sinaduraren testua grisa izango da.</li>
  	<li><code>lightGray</code>: ageriko sinaduraren testua gris argia izango da.</li>
  	<li><code>darkGray</code>: ageriko sinaduraren testua gris iluna izango da.</li>
  	<li><code>red</code>: ikusten den sinaduraren testua gorria izango da.</li>
  	<li><code>pink</code>: ikusten den sinaduraren testua arrosa kolorekoa izango da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfusbatCertText</code>:</li>
  <ul>
  	<li><code>true</code>: Ziurtagiriaren CN edo DNtik ateratako eta PDF ageriko sinaduran bistaratutako erabiltzaile-identifikatzaileak okertzen dira. Ez dira izengoiti-ziurtagirien datuak iraintzen. Hori da balio lehenetsia.</li>
  	<li><code>false</code>: Ziurtagirietako informazioa ez da okertzen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>
  	<li>PDFn ikus daitezkeen sinaduren erabiltzaile-identifikatzaileak erabiltzeko irizpideak. Eredu hau erakutsi behar duzu:</li>
		<ul><li><code>karakterea;luzetarako digituak;posizioak;desplazamendua</code></li></ul>
	<li>Eredu honetan:</li>
	<ul>
	  <li><code>caracter</code>: karaktereak jotzeko erabiltzen den karakterea da.</li>
	  <li><code>LongitudDigitos</code>: testu-kate batek izan behar duen gutxieneko digitu-kopurua, ofusatu egin behar dela jotzeko.</li>
	  <li><code>posizioak</code>: Posizioen zerrenda, zer karaktere bistaratu behar diren adierazten duena. Zerrenda adierazteko, <code>true/false</code> segida erabiltzen da, komaz bereizita (','); <code>true</code> ikurrak adierazten du karakterea bistaratu egin behar dela, eta <code>false</code> ikurrak, berriz, ez.</li>
	  <li><code>desplazamendua</code>: Adierazten du ea onartzen den maskararen posizioen desplazamendua, adierazitako karaktere guztiak erakusteko (<code>true</code>), edo ea maskara errespetatu behar den (<code>false</code>).</li>
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>Signature</code>:</li>
  <ul>
  	<li><code>default</code>: Area eta sinadura-orriaren parametroak eman badira, PDF sinadura ikusgarria egingo da. Hori da balio lehenetsia.</li>
  	<li><code>want</code>: erabiltzaileak ikusten den sinadura-eremua hautatu behar du. Prozesua bertan behera utziz gero:</li>
	<ul>
	  <li>Eskaerak ageriko sinadura-eremuaren parametroak ere baditu (posizioa eta orria), parametro horiek erabiliko dira eta sinatzeko prozesuarekin jarraituko da.</li>
	  <li>Eskaerak ez baditu sinadura ikusgaiaren eremuaren parametroak barne hartzen, bertan behera utziko da sinadura-prozesua.</li>
    </ul>
	<li><code>optional</code>: erabiltzaileak aukeratu ahal izango du ageriko sinaduraren eremua sartu nahi duen ala ez. Prozesua bertan behera utziz gero:</li>
	<ul>
	  <li>Eskaerak ageriko sinadura-eremuaren parametroak ere baditu (posizioa eta orria), parametro horiek erabiliko dira eta sinatzeko prozesuarekin jarraituko da.</li>
	  <li>Eskaerak ez baditu sinadura ikusgaiaren eremuaren parametroak barne hartzen, sinadura ez-ikusgaia egingo da.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>Vista Appearance</code>:</li>
  <ul>
  	<li><code>default</code>: PDF ageriko sinaduraren itxura lehenetsiko da edo, itxuraren parametroak eman baziren, konfiguratutako itxura. Hori da balio lehenetsia.</li>
  	<li><code>custom</code>: Erabiltzaileak ikus daitekeen sinaduraren itxura aukera dezake. Prozesua bertan behera uzten bada, itxura lehenetsia erabiliko da.</li>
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
  	<li>JPEG irudi-fitxategiaren bide-izena; dokumentuan txertatu behar da, sinatu aurretik. Irudiaren 64. oinarria ere zuzenean adieraz daiteke. Parametro hori dokumentuaren lehen sinaduran baino ezin da erabili.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>
  	<li>Irudia txertatu den PDF dokumentuaren orrialde-zenbakia.</li>
  	<li><code>0</code>: Orrialde guztietan txertatu</li>
  	<li><code>-1</code>: Txertatu irudia azken orrialdean.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu horizontalarekin, orrialdearen beheko ezkerreko ertzetik irudiaren beheko ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Zenbaki osoa koordenatu bertikalarekin, orrialdearen beheko eta ezkerreko ertzetik irudiaren beheko eta ezkerreko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu horizontalarekin, orrialdearen beheko ezkerreko ertzetik irudiaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Zenbaki osoa, koordenatu bertikala duena, orrialdearen beheko ezkerreko ertzetik irudiaren goiko eskuineko ertzera.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>
  	<li>PDFra gehitu beharreko edukia duen fitxategiaren bide-izena. Datuen 64. oinarria ere zuzenean adieraz daiteke. attachFileName ezarri behar da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>
  	<li>Fitxategi erantsiari esleitu beharreko izena.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>
  	<li>Dokumentu erantsiaren deskribapena.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificationLevel</code>:</li>
  <ul>
  	<li><code>0</code>: Sinadura ziurtatu gabe. Onespen-sinadura bat izango litzateke. Balio lehenetsia da.</li>
  	<li><code>1</code>: Egilearen sinadura ziurtatua. Horrelako sinadura ziurtatuaren ondoren, ezin da dokumenturik aldatu (ezin da sinadurarik gehitu, ez eta formulariorik bete ere).</li>
  	<li><code>2</code>: Egilearen sinadura ziurtatua formularioetarako. Sinadura-mota ziurtatu horren ondoren, formulario-eremuak bakarrik bete daitezke (ezin da sinadurarik gehitu).</li>
  	<li><code>3</code>: Sinadura ziurtatu komuna. Horrelako sinadura ziurtatuaren ondoren, formulario-eremuak bete eta onarpen-sinadurak baino ezin dira sortu.</li>
  </ul>
  <li style="margin-top: 10pt"><code>konpressPdf</code>:</li>
  <ul>
  	<li><code>true</code>: Konprimitu sinatutako PDFa, tamaina txikiagoa har dezan. PDF v4 edo berriagoa bada bakarrik aplikatzen da. Hori da balio lehenetsia.</li>
  	<li><code>false</code>: Sinatutako PDFa ez da inoiz konprimitzen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>
  	<li><code>2</code>: Irteerako PDFaren bertsioa 1.2 dela adierazten da.</li>
  	<li><code>3</code>: irteerako PDFaren bertsioa 1.3 dela adierazten da.</li>
  	<li><code>4</code>: irteerako PDFaren bertsioa 1.4 dela adierazten da.</li>
  	<li><code>5</code>: irteerako PDFaren bertsioa 1.5 dela adierazi da.</li>
  	<li><code>6</code>: irteerako PDFaren bertsioa 1.6 dela adierazten da.</li>
  	<li><code>7</code>: irteerako PDFaren bertsioa 1.7 dela adierazten da.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureSubFilter</code>:</li>
  <ul>
  	<li>Adierazitako azpiiragazkia. Lehenespenez, oinarrizko sinadurena erabiltzen da (adbe.pkcs7.detached). "ETSI.CAdES.detached" katea erabil daiteke BES sinadurak sortzeko.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>
  	<li>Zergatik sinatu den.</li>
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
  	<li>64. oinarri-testua sinadura-politikaren aztarna digitalarekin. Parametro hau nahitaez adierazi behar da policyIdentifier-en adierazitako balioa ez bada unibertsalki eskuragarria. Parametro horri balioa ematen bazaio, policyIdentifierHashAlgorithm parametroari ere eman behar zaio balioa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA1 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-256</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-256 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-384</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-384 algoritmoaren bidez kalkulatu zela adierazten du.</li>
  	<li><code>SHA-512</code>:policyIdentifierHash parametroan adierazitako aztarna digitala SHA-512 algoritmoaren bidez kalkulatu zela adierazten du.</li>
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
  	<li><code>true</code>: ez du sinadura-prozesua eteten, erabiltzailearen elkarrekintza eskatuz.</li>
  	<li><code>false</code>: Erabiltzaileak baimena behar badu edo sinatzeko datu osagarriren bat behar badu, elkarrizketak erakusten dizkio. Hori da balio lehenetsia.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: PDF dokumentu ziurtatuak sinatzeko aukera ematen du. Baliteke emaitzak PDFko aurreko sinadurak baliogabetzea.</li>
  	<li><code>false</code>: Errore bat gertatu da PDF dokumentu ziurtatuak sinatzean.</li>
  	<li>Ez da egin: Sarrerako PDF dokumentua ziurtatuta dagoela detektatuz gero, sinadurak aurreko sinadurak baliogabetu ditzakeela ohartaraziko zaio erabiltzaileari, eta eragiketa sinatu edo bertan behera utzi aukeratu ahal izango du.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: PDF dokumentu ziurtatuak sinatzeko aukera ematen du. Baliteke emaitzak PDFko aurreko sinadurak baliogabetzea.</li>
  	<li><code>false</code>: Errore bat gertatu da PDF dokumentu ziurtatuak sinatzean.</li>
  	<li>Ez da egin: Sarrerako PDF dokumentua ziurtatuta dagoela detektatuz gero, sinadurak aurreko sinadurak baliogabetu ditzakeela ohartaraziko zaio erabiltzaileari, eta eragiketa sinatu edo bertan behera utzi aukeratu ahal izango du.</li>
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
  	<li>PDFan sartuko den sinaduraren gehienezko tamaina bytetan. Lehenespenez, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: signingCertificateV2 atributua erabiltzen da sinaduretan.</li>
  	<li><code>false</code>: signingCertificateV1 atributua erabiltzen da sinaduretan.</li>
  	<li>Ez da egin: signingCertificateV1 atributua erabiltzen da SHA1mccRSA sinaduretan, eta signingCertificateV2 gainerakoetan.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>
  	<li><code>true</code>: ez da PDF Shadow Attack-en egiaztapenik egingo aurretiazko sinadurak baliozkotzen diren bitartean.</li>
  	<li><code>false</code>: PDF Shadow Attack-en egiaztapena egingo da aurretiazko sinadurak baliozkotzen diren bitartean, eta, atzemanez gero, sinadura baliogabea dela joko da.</li>
  	<li>Ez da egin: PDF Shadow Attack-en egiaztapena egingo da aurreko sinadurak baliozkotzen diren bitartean, eta, detektatuz gero, erabiltzaileari galdetuko zaio eragiketarekin jarraitu behar den.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModifiedForm</code>:</li>
  <ul>
  	<li><code>true</code>: ez da aldaketarik egiaztatuko dokumentuaren formularioetan, ez eta PDF Shadow Attack-en ere, aurretiazko sinadurak baliozkotzen ari diren bitartean.</li>
  	<li><code>false</code>: Aurretiazko sinadurak baliozkotzen diren bitartean, aldaketak egiaztatu behar dira dokumentuaren formularioetan, eta, aldaketarik detektatuz gero, sinadura baliogabetzat joko da.</li>
  	<li>Ez da egin: Dokumentuaren formularioetako aldaketak egiaztatu behar dira aurretiazko sinadurak baliozkotzen diren bitartean, eta, detektatuz gero, eragiketarekin jarraitu behar den galdetuko zaio erabiltzaileari.</li>
  </ul>
  </ul>
