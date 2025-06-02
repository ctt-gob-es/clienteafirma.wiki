# Propietats de configuració dels formats de signatura

## Signes CAdES

  <p>A continuació es llisten les propietats de configuració admeses per les signatures CAdES. Algunes d'aquestes opcions poden no tenir efecte en casos de signatura en les quals no apliquin, com en el cas de les contrasignes.</p>  
  <ul>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>
  	<li><code>explicit</code>:	La signatura resultant no inclourà les dades signades. Si no s'indica el paràmetre mode es configura automàticament aquest comportament.</li>
  	<li><code>implicit</code>:	La signatura resultant no inclourà les dades signades. La signatura resultant inclourà internament una còpia de les dades signades. L'ús d'aquest valor podria generar signatures de gran grandària. En les cosignatures, aquest paràmetre s'ignorarà si les dades ja estaven continguts en la signatura original o si no es proporcionen les dades.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>Identificador del tipus de dada signada.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>
  	<li>Descripció textual del tipus de dades signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la política de signatura, necessari per a generar signes CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64 amb l'empremta digital de la política de signatura. És obligatori indicar aquest paràmetre si de va indicar també policyIdentifier, igual que és obligatori també donar valor al paràmetre policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accessible cap al document (normalment PDF) que conté una descripció textual de la política de signatura. Aquest paràmetre és opcional fins i tot si es desitja generar signes CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>:	Indica que ha d'incloure's en la signatura únicament el certificat del signant.</li>
  	<li><code>false</code>:	Indica que ha d'incloure's en la signatura tota la cadena de certificació del certificat signant. Valor per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accessible cap al document (normalment PDF) que conté una descripció textual de la política de signatura. Aquest paràmetre és opcional fins i tot si es desitja generar signes CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la ciutat en la qual es realitza la signatura. La codificació ha de ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el codi postal on es realitza la signatura. La codificació ha de ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el país en la qual es realitza la signatura. La codificació ha de ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega a la signatura camps amb els càrrecs atribuïts al signant. Han de separar-se els càrrecs amb el caràcter "|" (i aquest no pot estar en el propi text de cap càrrec).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>Número de CommitmentTypeIndications que es declararan. Aquests són els motius que es declaren per a la signatura. Els valors concrets s'especifiquen amb commitmentTypeIndicationnIdentifier i commitmentTypeIndicationnDescription, on ‘n’ va des de 0 fins al valor indicat en aquesta propietat menys 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Estableix que el CommitmentTypeIndications número n (comptant des de zero) és "Prova d'origen".</li>
  	<li><code>2</code>:	Estableix que el CommitmentTypeIndications número n (comptant des de zero) és "Prova de recepció".</li>
  	<li><code>3</code>:	Estableix que el CommitmentTypeIndications número n (comptant des de zero) és "Prova de lliurament".</li>
  	<li><code>4</code>:	Estableix que el CommitmentTypeIndications número n (comptant des de zero) és "Prova d'enviament".</li>
  	<li><code>5</code>:	Estableix que el CommitmentTypeIndications número n (comptant des de zero) és "Prova d'aprovació".</li>
  	<li><code>6</code>:	Estableix que el CommitmentTypeIndications número n (comptant des de zero) és "Prova de creació".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Llista d'indicadors textuals separats pel caràcter '|' que s'aporten com a qualificadors addicionals del CommitmentTypeIndication número n (atribut opcional). Normalment són OID. Els elements de la llista no poden contenir el caràcter '|' (ja que aquest s'usa com a separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>true</code>:	S'inclourà l'atribut SigningCertificateV2 en la signatura.</li>
  	<li><code>false</code> (O un altre valor):	S'inclourà l'atribut SigningCertificate en la signatura.</li>
  	<li>Sense especificar:	S'inclourà SigningCertificate si la signatura utilitza un algorisme de signatura SHA1 i SigningCertificateV2 per a la resta d'algorismes.</li>
	</ul>
  </ul>
  
  
## Signatures XAdES
  <p>A continuació es llisten les propietats de configuració admeses per les signatures XAdES. Algunes d'aquestes opcions poden no tenir efecte en casos de signatura en les quals no apliquin, com en el cas de les contrasignes.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>insertEnvelopedSignatureOnNodeByXPath</code>:</li>
  <ul>
  	<li>Expressió XPath (v1) que indica el node sota el qual ha d'inserir-se el node de signatura en el cas d'una signatura Enveloped. Si l'expressió retorna més d'un node, s'usa només el primer. Si l'expressió no retorna nodes o està mal construïda es llançarà una excepció. Aquest paràmetre només té efecte en signatures Enveloped.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>
  	<li><code>true</code>: Usa un Manifest de XMLDSig amb les referències de signatura en comptes de signar directament aquestes referències. S'ignora en l'operació de cosignatura. Això permet que sigui opcional la comprovació de la destinació i empremtes digitals de les referències.</li>
  	<li><code>false</code>: Genera les signatures normalment, sense Manifest (comportament per defecte).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>
  	<li>URI que referencia a les dades que es desitgen signatura dins d'una signatura manifest. ‘n’ indica el número de referència d'entre les que es volen signar, començant en ‘1’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>precalculatedHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>: Indica que les empremtes digitals de les dades referenciades en el manifest es van calcular mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>: Indica que les empremtes digitals de les dades referenciades en el manifest es van calcular mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>: Indica que les empremtes digitals de les dades referenciades en el manifest es van calcular mitjançant l'algorisme SHA-284.</li>
  	<li><code>SHA-512</code>: Indica que les empremtes digitals de les dades referenciades en el manifest es van calcular mitjançant l'algorisme SHA-512.</li>
	</ul>
<li style="margin-top: 10pt"><code>md<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Base 64 amb l'empremta digital de les dades associades a la referència ‘n’. L'algorisme de petjada serà l'indicat en <code>precalculatedHashAlgorithm</code></li>
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>
  	<li>ACARONI-Type de les dades associades a la referència ‘n’ en una signatura manifest. Si no s'indica aquest paràmetre, s'utilitzarà el tipus ‘application/octet-stream’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>
  	<li>OID o URN del tipus de dada signada per a la referència número ‘n’ en una signatura manifest. Aquest paràmetre és complementari (que no excloent) al paràmetre <code>mimetype<i><b>n</b></i></code>.</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Codificació de les dades associades a la referència número ‘n’ en una signatura manifest. Un ús incorrecte d'aquest paràmetre pot provocar la generació d'una signatura invàlida.</li>
  </ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyValue</code>:</li>
  	<ul>
  	<li><code>true</code>: Inclou el node KeyValue dins de KeyInfo de XAdES (comportament per defecte).</li>
  	<li><code>false</code>: No inclou el node KeyValue dins de KeyInfo de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyName</code>:</li>
  	<ul>
  	<li><code>true</code>: Inclou el node KeyName dins de KeyInfo de XAdES.</li>
  	<li><code>false</code>: No inclou el node KeyName dins de KeyInfo de XAdES (comportament per defecte).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidXpathExtraTransformsOnEnveloped</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita la inclusió de la transformació XPATH2 que normalment s'afegeix per a possibilitar les cosignatures i que elimina totes les signatures del document per a deixar únicament el contingut. ADVERTIMENT: La cosignatura d'un document en el qual almenys una de les signatures no inclou la transformació XPATH, donarà lloc a un document de signatura que potencialment serà validat incorrectament pels validadors de signatura. Per aquest motiu, només es permet l'ús d'aquest paràmetre en l'operació de signatura (no en la de cosignatura).</li>
  	<li><code>false</code>: Inclou la transformació XPATH2 possibilita les cosignatures eliminant totes les signatures del document per a deixar únicament el contingut (comportament per defecte).</li>
	</ul>
  <li style="margin-top: 10pt"><code>format</code>:</li>
  	<ul>
  	<li><code>XAdES Enveloping</code>: Genera signatures en format Enveloping. Aquest és el format que s'utilitza per defecte quan no s'indica cap.</li>
  	<li><code>XAdES Enveloped</code>: Genera signatures en format Enveloped.</li>
  	<li><code>XAdES Detached</code>: Genera signatures en format Internally Detached.</li>
  	<li><code>XAdES Externally Detached</code>:Genera signatures en format Externally Detached.</li>
	</ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que ha d'incloure's en la signatura únicament el certificat del signant.</li>
  	<li><code>false</code>: Indica que ha d'incloure's en la signatura tota la cadena de certificació del certificat signant. Valor per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la política de signatura (normalment una URL cap a la política en format XML procesable), necessari per a generar signes XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64 amb l'empremta digital de la política de signatura. És obligatori indicar aquest paràmetre si de va indicar també policyIdentifier, igual que és obligatori també donar valor al paràmetre policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accessible cap al document (normalment PDF) que conté una descripció textual de la política de signatura. Aquest paràmetre és opcional fins i tot si es desitja generar signes XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>
  	<li>Descripció textual de la política de signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat. Aquest paràmetre és opcional fins i tot si es desitja generar signes XAdES-EPES.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega a la signatura camps amb els càrrecs atribuïts al signant. Han de separar-se els càrrecs amb el caràcter "|" (i aquest no pot estar en el propi text de cap càrrec). En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la ciutat en la qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la província en la qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el codi postal en el qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el país en el qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>referencesDigestMethod</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:	Usa l'algorisme SHA1 per al càlcul de les empremtes digitals de les referències XML signades.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:	Usa l'algorisme SHA-256 per al càlcul de les empremtes digitals de les referències XML signades.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:	Usa l'algorisme SHA-512 per al càlcul de les empremtes digitals de les referències XML signades. Aquest és el comportament per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>
  	<li>ACARONI-Type de les dades a signar. Si no s'indica aquest paràmetre el sistema intenta acte-detectar el tipus, establint el més aproximat (que pot no ser l'estrictament correcte).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>
  	<li>URI amb la codificació de les dades a signar (veure la  documentació de l'element Object de XMLDSig per a més informació). Un ús incorrecte d'aquest paràmetre pot provocar la generació d'una signatura invàlida. Si es proporcionen dades a signar prèviament codificats en Base64 però es desitja siguin considerats com la seva forma descodificada, ha d'establir-se aquest valor a http://www.w3.org/2000/09/xmldsig#base64 i especificar-se el tipus real en el paràmetre mimeType. Per exemple, per a signar una imatge PNG fent que la signatura es refereixi a la seva forma binària directa, pot proporcionar-se la imatge directament codificada en Base64 indicant l'encoding com http://www.w3.org/2000/09/xmldsig#base64 i el mimeType com image/png. El valor ha de ser sempre una URI.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>
  	<li>Codificació del XML de sortida. Si no s'indica aquest valor s'intenta acte-detectar a partir del XML d'entrada (si les dades a signar són un XML).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>OID o URN de tipus OID amb l'identificador del tipus de dada signada. Aquest paràmetre és complementari (que no excloent) al paràmetre mimeType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>canonicalizationAlgorithm</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/tr/2001/rec-xml-c14n-20010315</code>:	Se signa el XML amb canonitzat XML 1.0 inclusiu (valor per defecte). </li>
  	<li><code>http://www.w3.org/tr/2001/rec-xml-c14n-20010315#WithComments</code>:	Se signa el XML amb canonitzat XML 1.0  inclusiu amb comentaris.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#</code>: Se signa el XML amb canonitzat XML 1.0 exclusiu.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#WithComments</code>: Se signa el XML amb canonitzat XML 1.0 exclusiu amb comentaris.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:	URL de definició de l'espai de noms de XAdES corresponent a la versió 1.3.2 de XAdES. Aquest és el valor per defecte.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:	URL de definició de l'espai de noms de XAdES corresponent a la versió 1.4.1 de XAdES. Si s'estableix aquest paràmetre és possible que es necessiti establir també el paràmetre signedPropertiesTypeUrl per a evitar incoherències en la versió de XAdES.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:	URL de definició del tipus de les propietats signades (Signed Properties) de XAdES. Aquest és el valor per defecte.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:	URL de definició del tipus de les propietats signades (Signed Properties) de XAdES v1.3.2.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:	URL de definició del tipus de les propietats signades (Signed Properties) de XAdES v1.4.1. Si s'estableix aquest paràmetre és possible que es necessiti establir també el paràmetre xadesNamespace per a evitar incoherències en la versió de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>ignoreStyleSheets</code>:</li>
  	<ul>
  	<li><code>true</code>: Si se signa un XML amb fulles d'estil, ignora aquestes deixant-les sense signar.</li>
  	<li><code>false</code>: Si se signa un XML amb fulles d'estil, signatura també les fulles d'estil (valor per defecte, consultar notes addicionals sobre signatura de fulles d'estil).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>
  	<li><code>true</code>: No declara transformacions Base64 fins i tot si són necessàries.</li>
  	<li><code>false</code>: Declara les transformacions Base64 quan s'han codificat internament les dades a signar en Base64 (valor per defecte).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita que es mostrin diàlegs gràfics addicionals a l'usuari (com per exemple, per a la dereferenciación de fulles d'estil enllaçades amb rutes relatives).</li>
  	<li><code>false</code>: Permet que es mostrin diàlegs gràfics addicionals a l'usuari.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>
  	<li>Nombre de transformacions a aplicar al contingut signat. Ha d'indicar-se posteriorment igual nombre de paràmetres xmlTransformnType, substituint n per un ordinal consecutiu, començant en 0 (veure notes addicionals sobre indicació de transformacions addicionals).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>:	Indica que les dades que es proporcionen per a signar ja estan codificats en Base64 i s'ha de declarar aquesta transformació addicional perquè es decodifiquen abans de signar-los. Aquesta transformació Base64 és addicional a la transformació necessària per a passar les dades a través dels mètodes de signatura d'Autofirma.</li>
  	<li><code>http://www.w3.org/tr/1999/rec-xpath-19991116</code>:	El contingut s'ha de processar mitjançant aquesta transformació XPATH abans de ser signat. únicament és aplicable quan se signa contingut XML.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:	El contingut s'ha de processar mitjançant aquesta transformació XPATH2 abans de ser signat. únicament és aplicable quan se signa contingut XML.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>
  	<li>Subtipus de la transformació n. Els valors acceptats i les seves funcionalitats depenen del valor indicat en xmlTransformnType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>
  	<li>Cos de la transformació n. Els valors acceptats i les seves funcionalitats depenen del valors indicats en xmlTransformnType i en xmlTransformnSubtype.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>
  	<li>Identificador del node (establert mitjançant l'atribut "Aneu") que es desitja signar dins d'un XML.</li>
  </ul>	
<li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>Número de CommitmentTypeIndications que es declararan. Aquests són els motius que es declaren per a la signatura. Els valors concrets s'especifiquen amb commitmentTypeIndicationnIdentifier i commitmentTypeIndicationnDescription, on ‘n’ va des de 0 fins al valor menys 1 indicat en aquesta propietat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Estableix que el CommitmentTypeIndications número <i><b>n</b></i> (comptant des de zero) és "Prova d'origen".</li>
  	<li><code>2</code>:	Estableix que el CommitmentTypeIndications número <i><b>n</b></i> (comptant des de zero) és "Prova de recepció".</li>
  	<li><code>3</code>:	Estableix que el CommitmentTypeIndications número <i><b>n</b></i> (comptant des de zero) és "Prova de lliurament".</li>
  	<li><code>4</code>:	Estableix que el CommitmentTypeIndications número <i><b>n</b></i> (comptant des de zero) és "Prova d'enviament".</li>
  	<li><code>5</code>:	Estableix que el CommitmentTypeIndications número <i><b>n</b></i> (comptant des de zero) és "Prova d'aprovació".</li>
  	<li><code>6</code>:	Estableix que el CommitmentTypeIndications número <i><b>n</b></i> (comptant des de zero) és "Prova de creació".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>
  	<li>Estableix la descripció del CommitmentTypeIndications número <i><b>n</b></i>. Aquest atribut és opcional.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>DocumentationReferences</code>:</li>
  <ul>
  	<li>Llista d'URL separades pel caràcter '|' que s'aporten com a referències documentals del CommitmentTypeIndication número <i><b>n</b></i> (atribut opcional). Les URL de la llista no poden contenir el caràcter '|' (ja que aquest s'usa com a separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Llista d'indicadors textuals separats pel caràcter '|' que s'aporten com a qualificadors addicionals del CommitmentTypeIndication número <i><b>n</b></i> (atribut opcional). Normalment són OID. Els elements de la llista no poden contenir el caràcter '|' (ja que aquest s'usa com a separador).</li>
  </ul>
  </ul>

## Signes Factura Electrònica

  <p>A continuació es llisten les propietats de configuració admeses per les signatures de factura electrònica (FacturaE).</p>  
  <ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la ciutat en la qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la província en la qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el codi postal en el qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el país en el qual es realitza la signatura. En el cas que se signi un XML, la codificació del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>
  	<li>URL de definició de l'espai de noms de XAdES (l'ús d'aquest paràmetre pot condicionar la declaració de versió de XAdES). Si s'estableix aquest paràmetre és possible que es necessiti establir també el paràmetre signedPropertiesTypeUrl per a evitar incoherències en la versió de XAdES.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>
  	<li>URL de definició del tipus de les propietats signades (Signed Properties) de XAdES. Si s'estableix aquest paràmetre és possible que es necessiti establir també el paràmetre xadesNamespace per a evitar incoherències en la versió de XAdES. Si no s'estableix s'usa el valor per defecte: http://uri.etsi.org/01903#SignedProperties.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  	<ul>
  	<li><code>emissor</code>:	Declara que el signant és l'emissor de la factura. Aquest és el valor per defecte.</li>
  	<li><code>receptor</code>:	Declara que el signant és el receptor de la factura.</li>
  	<li><code>tercer</code>:	Declara que el signant és un tercer respecte a la factura.</li>
  	<li><code>supplier</code>:	Declara que el signant és l'emissor de la factura.</li>
  	<li><code>customer</code>:	Declara que el signant és el receptor de la factura.</li>
  	<li><code>third party</code>:	Declara que el signant és un tercer respecte a la factura.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>:	Identificador de la política de signatura 3.1. Aquest és el valor per defecte.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:	Empremta digital per a configurar la política de signatura 3.1. Aquest és el valor per defecte.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-512.</li>
	</ul>
  </ul>

## Signes PAdES

  <p>A continuació es llisten les propietats de configuració admeses per les signatures PAdES.</p>
  <ul>  
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que ha d'incloure's en la signatura únicament el certificat del signant.</li>
  	<li><code>false</code>: Indica que ha d'incloure's en la signatura tota la cadena de certificació del certificat signant. Valor per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>
  	<li><code>true</code>: Sempre crearà una revisió en signar. Requereix que el document compleixi l'especificació PDF 1.7 (ISO 32000-1:2008)</li>
  	<li><code>false</code>: No crearà revisió en la primera signatura i sí en les següents.</li>
	</ul>
  <li style="margin-top: 10pt"><code>signatureField</code>:</li>
  <ul>
  	<li>Nom del camp de signatura preexistent en el qual inserir la signatura.</li>
  </ul>
   <li style="margin-top: 10pt"><code>signaturePages</code>:</li>
  <ul>
  	<li>Indica les pàgines en les quals ha d'aparèixer visible la signatura.</li>
  	<li>Admet els següents valors:</li>
  	<ul>
	  <li><code>all</code>: Per a indicar que la signatura visible aparegui en totes les pàgines del document, se li haurà de donar aquest valor. </li>
	  <li><code>append</code>: Si la signatura visible ha d'aparèixer en una nova pàgina en blanc afegida al final del document, se li haurà de donar aquest valor.</li>
	  <li>Pàgina o llistat de pàgines: En aquesta opció es permet seleccionar la pàgina o rang de pàgines on apareixerà la signatura
	  	visible. Si es desitja indicar una pàgina o diverses pàgines on estampar la signatura visible, és possible indicant pàgina a pàgina amb una 
	  	separació de comes (<code>1,4,7</code>: S'estampa en les pàgines 1, 4 i 7) o indicant un rang de pàgines a través d'un guió 
	  	(<code>1-8</code>: S'estampa en les pàgines des de la 1 fins a la 8). Tal com s'explica en el paràgraf anterior, es permet indicar les pàgines 
	  	amb un valor negatiu, on es començarà des del final (<code>1,-1</code>: S'estamparà en la primera i última pàgina).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la pàgina a la cantonada inferior esquerra  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada vertical des de la cantonada inferior esquerra de la pàgina a la cantonada inferior esquerra  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la pàgina a la cantonada superior dreta  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada vertical des de la cantonada inferior esquerra de la pàgina a la cantonada superior dreta  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRubricImage</code>:</li>
  <ul>
  	<li>Ruta del fitxer amb la imatge JPEG de la imatge a mostrar aplicar en la signatura visible PDF. També pot indicar-se directament el Base 64 de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2Text</code>:</li>
  <ul>
  	<li>Text que mostrar en el camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontFamily</code>:</li>
  <ul>
  	<li><code>0</code>: El text de la signatura visible es mostrarà amb font Courier. Aquest és el valor per defecte.</li>
  	<li><code>1</code>: El text de la signatura visible es mostrarà amb font Helvètica.</li>
  	<li><code>2</code>: El text de la signatura visible es mostrarà amb font Times Roman.</li>
  	<li><code>3</code>: El text de la signatura visible es mostrarà amb font Symbol.</li>
  	<li><code>4</code>: El text de la signatura visible es mostrarà amb font ZapfDingBats.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontSize</code>:</li>
  <ul>
  	<li>Grandària de font del text de la signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontStyle</code>:</li>
  <ul>
  	<li><code>0</code>: Text de la signatura visible sense estil. Valor per defecte.</li>
  	<li><code>1</code>: Text de la signatura visible en negreta.</li>
  	<li><code>2</code>: Text de la signatura visible en cursiva.</li>
  	<li><code>4</code>: Text de la signatura visible subratllat.</li>
  	<li><code>8</code>: Text de la signatura visible ratllat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontColor</code>:</li>
  <ul>
  	<li><code>black</code>: Text de la signatura visible sense estil. Valor per defecte.</li>
  	<li><code>white</code>: El text de la signatura visible serà de color blanc.</li>
  	<li><code>gray</code>: El text de la signatura visible serà de color gris.</li>
  	<li><code>lightGray</code>: El text de la signatura visible serà de color gris clar.</li>
  	<li><code>darkGray</code>: El text de la signatura visible serà de color gris fosc.</li>
  	<li><code>xarxa</code>: El text de la signatura visible serà de color vermell.</li>
  	<li><code>pink</code>: El text de la signatura visible serà de color rosa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscateCertText</code>:</li>
  <ul>
  	<li><code>true</code>: S'ofusquen els identificadors d'usuari extrets del CN o DN del certificat i mostrats en la signatura visible PDF. No s'ofusquen les dades dels certificats de pseudònim. Aquest és el valor per defecte.</li>
  	<li><code>false</code>: No s'ofusca la informació dels certificats.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>
  	<li>Criteris d'ofuscació dels identificadors d'usuari en les signatures visibles PDF. Ha de mostrar el següent patró:</li>
		<ul><li><code>caràcter;longitudDigitos;posicions;desplaçament</code></li></ul>
	<li>En aquest patró:</li>
	<ul>
	  <li><code>caràcter</code>: És el caràcter que usar per a ofuscar caràcters.</li>
	  <li><code>longitudDigitos</code>: Nombre mínim de dígits que ha de tenir una cadena de text perquè es consideri que ha d'ofuscar-se.</li>
	  <li><code>posicionis</code>: Llistat de posicions que indica quins caràcters han de mostrar-se. El llistat s'expressa amb una successió de <code>true/false</code> separats per comes (','), on <code>true</code> indica que el caràcter ha de mostrar-se i <code>false</code> que no.</li>
	  <li><code>desplaçament</code>: Indica si s'admet el desplaçament de posicions de la màscara per a mostrar tots els caràcters indicats (<code>true</code>) o si aquesta ha de respectar-se (<code>false</code>).</li>
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleSignature</code>:</li>
  <ul>
  	<li><code>default</code>: Es realitzarà signatura visible PDF si s'han proporcionat els paràmetres amb l'àrea i la pàgina de signatura. Aquest és el valor per defecte.</li>
  	<li><code>want</code>: L'usuari ha de seleccionar l'àrea de signatura visible. En cas de cancel·lar el procés:</li>
	<ul>
	  <li>Si la petició també inclou els paràmetres d'àrea de signatura visible (posició i pàgina), s'usaran aquests paràmetres i es continuarà amb el procés de signatura.</li>
	  <li>Si la petició no inclou els paràmetres d'àrea de signatura visible, es cancel·larà el procés de signatura.</li>
    </ul>
	<li><code>optional</code>: L'usuari podrà triar si desitja incloure o no l'àrea de signatura visible. En cas de cancel·lar el procés:</li>
	<ul>
	  <li>Si la petició també inclou els paràmetres d'àrea de signatura visible (posició i pàgina), s'usaran aquests paràmetres i es continuarà amb el procés de signatura.</li>
	  <li>Si la petició no inclou els paràmetres d'àrea de signatura visible, es realitzarà una signatura no visible.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleAppearance</code>:</li>
  <ul>
  	<li><code>default</code>: S'aplicarà l'aspecte per defecte per a la signatura visible PDF o, si es van proporcionar els paràmetres d'aspecte, l'aspecte configurat. Aquest és el valor per defecte.</li>
  	<li><code>custom</code>: L'usuari pot triar l'aspecte de la signatura visible. En cas de cancel·lar el procés, s'usarà l'aspecte per defecte.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRotation</code>:</li>
  <ul>
  	<li><code>0</code>: No trencada el text del camp de signatura. Aquest és el valor per defecte.</li>
  	<li><code>90</code>: Rota 90 graus en sentit horari el text del camp de signatura. S'ignorarà qualsevol configuració d'imatge de signatura.</li>
  	<li><code>180</code>: Rota 180 graus en sentit horari el text del camp de signatura. S'ignorarà qualsevol configuració d'imatge de signatura.</li>
  	<li><code>270</code>: Rota 270 graus en sentit horari el text del camp de signatura. S'ignorarà qualsevol configuració d'imatge de signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeQuestionMark</code>:</li>
  <ul>
  	<li><code>true</code>: Permetre's al lector de PDF mostrar al costat de la signatura visible una marca que índique el resultat obtingut en validar-la. L'aparença d'aquesta marca depèn completament del lector de PDF utilitzat i és aquest el que decideix si es mostra. Per exemple, la marca podria no mostrar-se quan es definís una imatge de fons en la signatura.</li>
  	<li><code>false</code>: No permet mostrar la marca amb el resultat de la validació. Aquest és el valor per defecte.</li>
  </ul>
  <li style="margin-top: 10pt"><code>image</code>:</li>
  <ul>
  	<li>Ruta del fitxer d'imatge JPEG que inserir en el document abans de signar-lo. També pot indicar-se directament el Base 64 de la imatge. Aquest paràmetre només es pot utilitzar en la primera signatura del document.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>
  	<li>Número de la pàgina del document PDF en la qual inserir la imatge.</li>
  	<li><code>0</code>: Inserir en totes les pàgines</li>
  	<li><code>-1</code>: Inserir imatge en l'última pàgina.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la pàgina a la cantonada inferior esquerra de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada vertical des de la cantonada inferior esquerra de la pàgina a la cantonada inferior esquerra de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la pàgina a la cantonada superior dreta de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Nombre enter amb la coordenada vertical des de la cantonada inferior esquerra de la pàgina a la cantonada superior dreta de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>
  	<li>Ruta del fitxer amb el contingut a afegir com a adjunt al PDF. També pot indicar-se directament el Base 64 de les dades. Requereix establir attachFileName.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>
  	<li>Nom del qual assignar al fitxer adjunt.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>
  	<li>Descripció del document adjunt.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificationLevel</code>:</li>
  <ul>
  	<li><code>0</code>: Signatura sense certificar. Aquesta seria una signatura d'aprovació. És el valor per defecte.</li>
  	<li><code>1</code>: Signatura certificada d'autor. Després d'aquesta mena de signatura certificada, no es permet cap canvi posterior en el document (no es poden agregar signatures, ni emplenar formularis).</li>
  	<li><code>2</code>: Signatura certificada d'autor per a formularis. Després d'aquesta mena de signatura certificada, només es permet el farciment dels camps de formulari (no es poden agregar signatures).</li>
  	<li><code>3</code>: Signatura certificada comuna. Després d'aquesta mena de signatura certificada, només es permet el farciment dels camps de formulari i la creació de signatures d'aprovació.</li>
  </ul>
  <li style="margin-top: 10pt"><code>compressPdf</code>:</li>
  <ul>
  	<li><code>true</code>: Comprimeix el PDF signat perquè ocupi menys grandària. Només s'aplica si es tracta d'un PDF v4 o superior. Aquest és el valor per defecte.</li>
  	<li><code>false</code>: Mai es comprimeix el PDF signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>
  	<li><code>2</code>: Es declara que la versió del PDF de sortida és 1.2.</li>
  	<li><code>3</code>: Es declara que la versió del PDF de sortida és 1.3.</li>
  	<li><code>4</code>: Es declara que la versió del PDF de sortida és 1.4.</li>
  	<li><code>5</code>: Es declara que la versió del PDF de sortida és 1.5.</li>
  	<li><code>6</code>: Es declara que la versió del PDF de sortida és 1.6.</li>
  	<li><code>7</code>: Es declara que la versió del PDF de sortida és 1.7.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureSubFilter</code>:</li>
  <ul>
  	<li>Subfiltro declarat. Per defecte s'utilitza el de les signatures bàsiques (adbe.pkcs7.detached). Pot usar-se la cadena "ETSI.CAdES.detached" per a crear signes BES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>
  	<li>Raó per la qual es realitza la signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Ciutat en la qual es realitza la signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerContact</code>:</li>
  <ul>
  	<li>Informació de contacte del signant.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Llistat de rols declarats pel signant (separats per "|").</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la política de signatura (normalment una URL cap a la política en format XML procesable), necessari per a generar signes XAdES-EPES.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Text Base 64 amb l'empremta digital de la política de signatura. És obligatori indicar aquest paràmetre si el valor indicat en policyIdentifier no és universalment accessible. Si es dóna valor a aquest paràmetre és obligatori també donar valor al paràmetre policyIdentifierHashAlgorithm.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el paràmetre policyIdentifierHash es va calcular mitjançant l'algorisme SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL cap al document que conté una descripció textual de la política de signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>
  	<li>Contrasenya d'obertura del PDF. No se suporta la signatura de documents PDF xifrats amb certificats o algorisme AES-256.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>
  	<li><code>true</code>: No interromp el procés de signatura sol·licitant interacció de l'usuari.</li>
  	<li><code>false</code>: Mostra diàlegs a l'usuari si requereix de la seva autorització o alguna dada addicional per a signar. Aquest és el valor per defecte.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permet la signatura de documents PDF certificats. El resultat podria invalidar signatures anteriors del PDF.</li>
  	<li><code>false</code>: Produeix un error en signar documents PDF certificats.</li>
  	<li>S'omet: En cas de detectar que el document PDF d'entrada està certificat, s'advertirà a l'usuari que la signatura podria invalidar signatures anteriors i se li permetrà triar si signar o cancel·lar l'operació.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permet la signatura de documents PDF certificats. El resultat podria invalidar signatures anteriors del PDF.</li>
  	<li><code>false</code>: Produeix un error en signar documents PDF certificats.</li>
  	<li>S'omet: En cas de detectar que el document PDF d'entrada està certificat, s'advertirà a l'usuari que la signatura podria invalidar signatures anteriors i se li permetrà triar si signar o cancel·lar l'operació.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowCosigningUnregisteredSignatures</code>:</li>
  <ul>
  	<li><code>true</code>: Permet signar documents PDF amb signatures prèvies no registrades.</li>
  	<li><code>false</code>: No permet signar documents PDF amb signatures prèvies no registrades.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: S'utilitza l'atribut signingCertificateV2 en les signatures.</li>
  	<li><code>false</code>: S'utilitza l'atribut signingCertificateV1 en les signatures.</li>
  	<li>S'omet: S'utilitza l'atribut signingCertificateV1 en les signatures SHA1withRSA i signingCertificateV2 en la resta.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReservedSize</code>:</li>
  <ul>
  	<li>Grandària màxima en bytes de la signatura que s'incorporarà al PDF. Per defecte, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: S'utilitza l'atribut signingCertificateV2 en les signatures.</li>
  	<li><code>false</code>: S'utilitza l'atribut signingCertificateV1 en les signatures.</li>
  	<li>S'omet: S'utilitza l'atribut signingCertificateV1 en les signatures SHA1withRSA i signingCertificateV2 en la resta.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>
  	<li><code>true</code>: No es realitzarà la comprovació de PDF Shadow Attack durant la validació de les signatures prèvies.</li>
  	<li><code>false</code>: Es realitzarà la comprovació de PDF Shadow Attack durant la validació de les signatures prèvies i, en cas de detectar-se, es donarà la signatura per invàlida.</li>
  	<li>S'omet: Es realitzarà la comprovació de PDF Shadow Attack durant la validació de les signatures prèvies i, en cas de detectar-se, es consultarà a l'usuari si s'ha de continuar amb l'operació.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModifiedForm</code>:</li>
  <ul>
  	<li><code>true</code>: No es realitzarà la comprovació de canvis en els formularis del document ni PDF Shadow Attack durant la validació de les signatures prèvies.</li>
  	<li><code>false</code>: Es realitzarà la comprovació de canvis en els formularis del document durant la validació de les signatures prèvies i, en cas de detectar-se, es donarà la signatura per invàlida.</li>
  	<li>S'omet: Es realitzarà la comprovació de canvis en els formularis del document durant la validació de les signatures prèvies i, en cas de detectar-se, es consultarà a l'usuari si s'ha de continuar amb l'operació.</li>
  </ul>
  </ul>
