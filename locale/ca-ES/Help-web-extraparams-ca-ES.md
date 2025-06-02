# Propietats de configuració dels formats de signatura

## Signatures CAdES

  <p>A continuaci&oacute;n es llisten les propietats de configuraci&oacute;n admeses per les signatures CAdES. Algunes d'aquestes opcions poden no tenir efecte en casos de signatura en les quals no apliquin, com en el cas de les contrasignes.</p>  
  <ul>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>
  	<li><code>explicit</code>:	La signatura resultant no incloure&aacute; les dades signades. Si no s'indica el parell&aacute;metre mode es configura autom&aacute;ticamente aquest comportament.</li>
  	<li><code>implicit</code>:	La signatura resultant no incloure&aacute; les dades signades. La signatura resultant incloure&aacute; internament una còpia de les dades signades. L'ús d'aquest valor podr&iacute;a generar signatures de gran tama&ntilde;o. En les cosignatures, aquest parell&aacute;metre s'ignorar&aacute; si les dades ja estaven continguts en la signatura original o si no es proporcionen les dades.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>Identificador del tipus de dada signada.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>
  	<li>Descripci&oacute;n textual del tipus de dades signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la pol&iacute;tica de signatura, necessari per a generar signes CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64 amb l'empremta digital de la pol&iacute;tica de signatura. És obligatori indicar aquest parell&aacute;metre si d'indic&oacute; tambi&eacute;n policyIdentifier, igual que és obligatori tambi&eacute;n donar valor al parell&aacute;metre policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accessible cap al document (normalment PDF) que conté una descripci&oacute;n textual de la pol&iacute;tica de signatura. Aquest parell&aacute;metre és opcional fins i tot si es desitja generar signes CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>:	Indica que ha d'incloure's en la signatura &uacute;nicamente el certificat del signant.</li>
  	<li><code>false</code>:	Indica que ha d'incloure's en la signatura tota la cadena de certificaci&oacute;n del certificat signant. Valor per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accessible cap al document (normalment PDF) que conté una descripci&oacute;n textual de la pol&iacute;tica de signatura. Aquest parell&aacute;metre és opcional fins i tot si es desitja generar signes CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la ciutat en la qual es realitza la signatura. La codificaci&oacute;n ha de ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el c&oacute;dic postal on es realitza la signatura. La codificaci&oacute;n ha de ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el pa&iacute;s en la qual es realitza la signatura. La codificaci&oacute;n ha de ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega a la signatura camps amb els càrrecs atribuïts al signant. Han de separar-se els càrrecs amb el car&aacute;cter "|" (i aquest no pot estar en el propi text de ning&uacute;n carrego).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>N&uacute;nero de CommitmentTypeIndications que es declararan. Aquests són els motius que es declaren per a la signatura. Els valors concrets s'especifiquen amb commitmentTypeIndicationnIdentifier i commitmentTypeIndicationnDescription, on ‘n’ va des de 0 fins al valor indicat en aquesta propietat menys 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer n (comptant des de zero) és "Prova d'origen".</li>
  	<li><code>2</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer n (comptant des de zero) és "Prova de recepci&oacute;n".</li>
  	<li><code>3</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer n (comptant des de zero) és "Prova de lliurament".</li>
  	<li><code>4</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer n (comptant des de zero) és "Prova d'env&iacute;o".</li>
  	<li><code>5</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer n (comptant des de zero) és "Prova d'aprobaci&oacute;n".</li>
  	<li><code>6</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer n (comptant des de zero) és "Prova de creaci&oacute;n".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Llista d'indicadors textuals separats pel car&aacute;cter '|' que s'aporten com a qualificadors addicionals del CommitmentTypeIndication n&uacute;mer n (atribut opcional). Normalment són OID. Els elements de la llista no poden contenir el car&aacute;cter '|' (ja que aquest s'usa com a separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>true</code>:	S'incloure&aacute; l'atribut SigningCertificateV2 en la signatura.</li>
  	<li><code>false</code> (O un altre valor):	S'incloure&aacute; l'atribut SigningCertificate en la signatura.</li>
  	<li>Sense especificar:	S'incloure&aacute; SigningCertificate si la signatura utilitza un algorisme de signatura SHA1 i SigningCertificateV2 per a la resta d'algorismes.</li>
	</ul>
  </ul>
  
  
## Signatures XAdES
  <p>A continuaci&oacute;n es llisten les propietats de configuraci&oacute;n admeses per les signatures XAdES. Algunes d'aquestes opcions poden no tenir efecte en casos de signatura en les quals no apliquin, com en el cas de les contrasignes.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>insertEnvelopedSignatureOnNodeByXPath</code>:</li>
  <ul>
  	<li>Expresi&oacute;n XPath (v1) que indica el node sota el qual ha d'inserir-se el node de signatura en el cas d'una signatura Enveloped. Si l'expresi&oacute;n retorna m&aacute;s d'un node, s'usa només el primer. Si l'expresi&oacute;n no retorna nodes o est&aacute; mal construïda es llançar&aacute; una excepci&oacute;n. Aquest parell&aacute;metre només té efecte en signatures Enveloped.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>
  	<li><code>true</code>: Usa un Manifest de XMLDSig amb les referències de signatura en comptes de signar directament aquestes referències. S'ignora en l'operaci&oacute;n de cosignatura. Això permet que sigui opcional la comprobaci&oacute;n de la destinació i empremtes digitals de les referències.</li>
  	<li><code>false</code>: Genera les signatures normalment, sense Manifest (comportament per defecte).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>
  	<li>URI que referencia a les dades que es desitgen signatura dins d'una signatura manifest. ‘n’ indica el n&uacute;nero de referència d'entre les que es volen signar, començant en ‘1’.</li>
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
  	<li>Base 64 amb l'empremta digital de les dades associades a la referència ‘n’. L'algorisme de petjada ser&aacute; l'indicat en <code>precalculatedHashAlgorithm</code></li>
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>
  	<li>ACARONI-Type de les dades associades a la referència ‘n’ en una signatura manifest. Si no s'indica aquest parell&aacute;metre, s'utilitzar&aacute; el tipus ‘application/octet-stream’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>
  	<li>OID o URN del tipus de dada signada per a la referència n&uacute;mer ‘n’ en una signatura manifest. Aquest parell&aacute;metre és complementari (que no excloent) al parell&aacute;metre <code>mimetype<i><b>n</b></i></code>.</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Codificaci&oacute;n de les dades associades a la referència n&uacute;mer ‘n’ en una signatura manifest. Un ús incorrecte d'aquest parell&aacute;metre pot provocar la generaci&oacute;n d'una signatura inv&aacute;lida.</li>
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
  	<li><code>true</code>: Evita la inclusi&oacute;n de la transformaci&oacute;n XPATH2 que normalment s'a&ntilde;ade per a possibilitar les cosignatures i que elimina totes les signatures del document per a deixar &uacute;nicamente el contingut. ADVERTIMENT: La cosignatura d'un document en el qual almenys una de les signatures no inclou la transformaci&oacute;n XPATH, donar&aacute; lloc a un document de signatura que potencialment ser&aacute; validat incorrectament pels validadors de signatura. Per aquest motiu, s&oacute;l'es permet l'ús d'aquest parell&aacute;metre en l'operaci&oacute;n de signatura (no en la de cosignatura).</li>
  	<li><code>false</code>: Inclou la transformaci&oacute;n XPATH2 possibilita les cosignatures eliminant totes les signatures del document per a deixar &uacute;nicamente el contingut (comportament per defecte).</li>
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
  	<li><code>true</code>: Indica que ha d'incloure's en la signatura &uacute;nicamente el certificat del signant.</li>
  	<li><code>false</code>: Indica que ha d'incloure's en la signatura tota la cadena de certificaci&oacute;n del certificat signant. Valor per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la pol&iacute;tica de signatura (normalment una URL cap a la pol&iacute;tica en format XML procesable), necessari per a generar signes XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64 amb l'empremta digital de la pol&iacute;tica de signatura. És obligatori indicar aquest parell&aacute;metre si d'indic&oacute; tambi&eacute;n policyIdentifier, igual que és obligatori tambi&eacute;n donar valor al parell&aacute;metre policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accessible cap al document (normalment PDF) que conté una descripci&oacute;n textual de la pol&iacute;tica de signatura. Aquest parell&aacute;metre és opcional fins i tot si es desitja generar signes XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>
  	<li>Descripci&oacute;n textual de la pol&iacute;tica de signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat. Aquest parell&aacute;metre és opcional fins i tot si es desitja generar signes XAdES-EPES.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega a la signatura camps amb els càrrecs atribuïts al signant. Han de separar-se els càrrecs amb el car&aacute;cter "|" (i aquest no pot estar en el propi text de ning&uacute;n carrego). En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la ciutat en la qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la província en la qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el c&oacute;dic postal en el qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el pa&iacute;s en el qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>referencesDigestMethod</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:	Usa l'algorisme SHA1 per al c&aacute;lculo de les empremtes digitals de les referències XML signades.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:	Usa l'algorisme SHA-256 per al c&aacute;lculo de les empremtes digitals de les referències XML signades.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:	Usa l'algorisme SHA-512 per al c&aacute;lculo de les empremtes digitals de les referències XML signades. Aquest és el comportament per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>
  	<li>ACARONI-Type de les dades a signar. Si no s'indica aquest parell&aacute;metre el sistema intenta acte-detectar el tipus, establint el m&aacute;s aproximat (que pot no ser l'estrictament correcte).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>
  	<li>URI amb la codificaci&oacute;n de les dades a signar (veure la  documentaci&oacute;n de l'element Object de XMLDSig per a m&aacute;s informaci&oacute;n). Un ús incorrecte d'aquest parell&aacute;metre pot provocar la generaci&oacute;n d'una signatura inv&aacute;lida. Si es proporcionen dades a signar prèviament codificats en Base64 però es desitja siguin considerats com la seva forma descodificada, ha d'establir-se aquest valor a http://www.w3.org/2000/09/xmldsig#base64 i especificar-se el tipus real en el parell&aacute;metre mimeType. Per exemple, per a signar una imatge PNG fent que la signatura es refereixi a la seva forma binària directa, pot proporcionar-se la imatge directament codificada en Base64 indicant l'encoding com http://www.w3.org/2000/09/xmldsig#base64 i el mimeType com image/png. El valor ha de ser sempre una URI.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>
  	<li>Codificaci&oacute;n del XML de sortida. Si no s'indica aquest valor s'intenta acte-detectar a partir del XML d'entrada (si les dades a signar són un XML).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>OID o URN de tipus OID amb l'identificador del tipus de dada signada. Aquest parell&aacute;metre és complementari (que no excloent) al parell&aacute;metre mimeType.</li>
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
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:	URL de definici&oacute;n de l'espai de noms de XAdES corresponent a la versi&oacute;n 1.3.2 de XAdES. Aquest és el valor per defecte.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:	URL de definici&oacute;n de l'espai de noms de XAdES corresponent a la versi&oacute;n 1.4.1 de XAdES. Si s'estableix aquest parell&aacute;metre és possible que es necessiti establir tambi&eacute;n el parell&aacute;metre signedPropertiesTypeUrl per a evitar incoherències en la versi&oacute;n de XAdES.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:	URL de definici&oacute;n del tipus de les propietats signades (Signed Properties) de XAdES. Aquest és el valor per defecte.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:	URL de definici&oacute;n del tipus de les propietats signades (Signed Properties) de XAdES v1.3.2.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:	URL de definici&oacute;n del tipus de les propietats signades (Signed Properties) de XAdES v1.4.1. Si s'estableix aquest parell&aacute;metre és possible que es necessiti establir tambi&eacute;n el parell&aacute;metre xadesNamespace per a evitar incoherències en la versi&oacute;n de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>ignoreStyleSheets</code>:</li>
  	<ul>
  	<li><code>true</code>: Si se signa un XML amb fulles d'estil, ignora &eacute;stas dej&aacute;ndolas sense signar.</li>
  	<li><code>false</code>: Si se signa un XML amb fulles d'estil, signatura tambi&eacute;n les fulles d'estil (valor per defecte, consultar notes addicionals sobre signatura de fulles d'estil).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>
  	<li><code>true</code>: No declara transformacions Base64 fins i tot si són necessàries.</li>
  	<li><code>false</code>: Declara les transformacions Base64 quan s'han codificat internament les dades a signar en Base64 (valor per defecte).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita que es mostrin di&aacute;logos gr&aacute;ficos addicionals a l'usuari (com per exemple, per a la dereferenciaci&oacute;n de fulles d'estil enllaçades amb rutes relatives).</li>
  	<li><code>false</code>: Permet que es mostrin di&aacute;logos gr&aacute;ficos addicionals a l'usuari.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>
  	<li>N&uacute;nero de transformacions a aplicar al contingut signat. Ha d'indicar-se posteriorment igual n&uacute;nero de parell&aacute;metres xmlTransformnType, substituint n per un ordinal consecutiu, començant en 0 (veure notes addicionals sobre indicaci&oacute;n de transformacions addicionals).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>:	Indica que les dades que es proporcionen per a signar ja est&aacute;n codificats en Base64 i s'ha de declarar aquesta transformaci&oacute;n addicional perquè es decodifiquen abans de signar-los. Aquesta transformaci&oacute;n Base64 és addicional a la transformaci&oacute;n necessària per a passar les dades a trav&eacute;s dels m&eacute;tots de signatura d'Autofirma.</li>
  	<li><code>http://www.w3.org/tr/1999/rec-xpath-19991116</code>:	El contingut s'ha de processar mitjançant aquesta transformaci&oacute;n XPATH abans de ser signat. &uacute;nicamente és aplicable quan se signa contingut XML.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:	El contingut s'ha de processar mitjançant aquesta transformaci&oacute;n XPATH2 abans de ser signat. &uacute;nicamente és aplicable quan se signa contingut XML.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>
  	<li>Subtipus de la transformaci&oacute;n n. Els valors acceptats i les seves funcionalitats depenen del valor indicat en xmlTransformnType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>
  	<li>Cos de la transformaci&oacute;n n. Els valors acceptats i les seves funcionalitats depenen del valors indicats en xmlTransformnType i en xmlTransformnSubtype.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>
  	<li>Identificador del node (establert mitjançant l'atribut "Aneu") que es desitja signar dins d'un XML.</li>
  </ul>	
<li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>N&uacute;nero de CommitmentTypeIndications que es declararan. Aquests són els motius que es declaren per a la signatura. Els valors concrets s'especifiquen amb commitmentTypeIndicationnIdentifier i commitmentTypeIndicationnDescription, on ‘n’ va des de 0 fins al valor menys 1 indicat en aquesta propietat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer <i><b>n</b></i> (comptant des de zero) és "Prova d'origen".</li>
  	<li><code>2</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer <i><b>n</b></i> (comptant des de zero) és "Prova de recepci&oacute;n".</li>
  	<li><code>3</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer <i><b>n</b></i> (comptant des de zero) és "Prova de lliurament".</li>
  	<li><code>4</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer <i><b>n</b></i> (comptant des de zero) és "Prova d'env&iacute;o".</li>
  	<li><code>5</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer <i><b>n</b></i> (comptant des de zero) és "Prova d'aprobaci&oacute;n".</li>
  	<li><code>6</code>:	Estableix que el CommitmentTypeIndications n&uacute;mer <i><b>n</b></i> (comptant des de zero) és "Prova de creaci&oacute;n".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>
  	<li>Estableix la descripci&oacute;n del CommitmentTypeIndications n&uacute;mer <i><b>n</b></i>. Aquest atribut és opcional.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>DocumentationReferences</code>:</li>
  <ul>
  	<li>Llista d'URL separades pel car&aacute;cter '|' que s'aporten com a referències documentals del CommitmentTypeIndication n&uacute;mer <i><b>n</b></i> (atribut opcional). Les URL de la llista no poden contenir el car&aacute;cter '|' (ja que aquest s'usa com a separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Llista d'indicadors textuals separats pel car&aacute;cter '|' que s'aporten com a qualificadors addicionals del CommitmentTypeIndication n&uacute;mer <i><b>n</b></i> (atribut opcional). Normalment són OID. Els elements de la llista no poden contenir el car&aacute;cter '|' (ja que aquest s'usa com a separador).</li>
  </ul>
  </ul>

## Signatures Factura Electr&oacute;nica

  <p>A continuaci&oacute;n es llisten les propietats de configuraci&oacute;n admeses per les signatures de factura electr&oacute;nica (FacturaE).</p>  
  <ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la ciutat en la qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb la província en la qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el c&oacute;dic postal en el qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la signatura un camp amb el pa&iacute;s en el qual es realitza la signatura. En el cas que se signi un XML, la codificaci&oacute;n del text usat ha d'adequar-se al XML signat.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>
  	<li>URL de definici&oacute;n de l'espai de noms de XAdES (l'ús d'aquest parell&aacute;metre pot condicionar la declaraci&oacute;n de versi&oacute;n de XAdES). Si s'estableix aquest parell&aacute;metre és possible que es necessiti establir tambi&eacute;n el parell&aacute;metre signedPropertiesTypeUrl per a evitar incoherències en la versi&oacute;n de XAdES.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>
  	<li>URL de definici&oacute;n del tipus de les propietats signades (Signed Properties) de XAdES. Si s'estableix aquest parell&aacute;metre és possible que es necessiti establir tambi&eacute;n el parell&aacute;metre xadesNamespace per a evitar incoherències en la versi&oacute;n de XAdES. Si no s'estableix s'usa el valor per defecte: http://uri.etsi.org/01903#SignedProperties.</li>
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
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>:	Identificador de la pol&iacute;tica de signatura 3.1. Aquest és el valor per defecte.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:	Empremta digital per a configurar la pol&iacute;tica de signatura 3.1. Aquest és el valor per defecte.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-512.</li>
	</ul>
  </ul>

## Signatures PAdES

  <p>A continuaci&oacute;n es llisten les propietats de configuraci&oacute;n admeses per les signatures PAdES.</p>
  <ul>  
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que ha d'incloure's en la signatura &uacute;nicamente el certificat del signant.</li>
  	<li><code>false</code>: Indica que ha d'incloure's en la signatura tota la cadena de certificaci&oacute;n del certificat signant. Valor per defecte.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>
  	<li><code>true</code>: Sempre crear&aacute; una revisi&oacute;n en signar. Requereix que el document compleixi l'especificaci&oacute;n PDF 1.7 (ISO 32000-1:2008)</li>
  	<li><code>false</code>: No crear&aacute; revisi&oacute;n en la primera signatura i s&iacute; en les següents.</li>
	</ul>
  <li style="margin-top: 10pt"><code>signatureField</code>:</li>
  <ul>
  	<li>Nom del camp de signatura preexistent en el qual inserir la signatura.</li>
  </ul>
   <li style="margin-top: 10pt"><code>signaturePages</code>:</li>
  <ul>
  	<li>Indica les p&aacute;ginas en les quals ha d'aparèixer visible la signatura.</li>
  	<li>Admet els següents valors:</li>
  	<ul>
	  <li><code>all</code>: Per a indicar que la signatura visible aparegui en totes les p&aacute;ginas del document, se li deure&aacute; de donar aquest valor. </li>
	  <li><code>append</code>: Si la signatura visible ha d'aparèixer en una nova p&aacute;gina en blanc a&ntilde;adida al final del document, se li deure&aacute; de donar aquest valor.</li>
	  <li>P&aacute;gina o llistat de p&aacute;ginas: En aquesta opci&oacute;n es permet seleccionar la p&aacute;gina o rang de p&aacute;ginas on aparèixer&aacute; la signatura
	  	visible. Si es desitja indicar una p&aacute;gina o diverses p&aacute;ginas on estampar la signatura visible, és possible indicant p&aacute;gina a p&aacute;gina amb una 
	  	separaci&oacute;n de comes (<code>1,4,7</code>: S'estampa en les p&aacute;ginas 1, 4 i 7) o indicant un rang de p&aacute;ginas a trav&eacute;s d'un gui&oacute;n 
	  	(<code>1-8</code>: S'estampa en les p&aacute;ginas des de la 1 fins a la 8). Tal com s'explica en el p&aacute;rrafo anterior, es permet indicar les p&aacute;ginas 
	  	amb un valor negatiu, on es començar&aacute; des del final (<code>1,-1</code>: S'estampar&aacute; en la primera i &uacute;ltima p&aacute;gina).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada inferior esquerra  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada vertical des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada inferior esquerra  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada superior dreta  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada vertical des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada superior dreta  del camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRubricImage</code>:</li>
  <ul>
  	<li>Ruta del fitxer amb la imatge JPEG de la imatge a mostrar aplicar en la signatura visible PDF. Tambi&eacute;n pot indicar-se directament el Base 64 de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2Text</code>:</li>
  <ul>
  	<li>Text que mostrar en el camp de signatura visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontFamily</code>:</li>
  <ul>
  	<li><code>0</code>: El text de la signatura visible es mostrar&aacute; amb font Courier. Aquest és el valor per defecte.</li>
  	<li><code>1</code>: El text de la signatura visible es mostrar&aacute; amb font Helv&eacute;tica.</li>
  	<li><code>2</code>: El text de la signatura visible es mostrar&aacute; amb font Times Roman.</li>
  	<li><code>3</code>: El text de la signatura visible es mostrar&aacute; amb font Symbol.</li>
  	<li><code>4</code>: El text de la signatura visible es mostrar&aacute; amb font ZapfDingBats.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontSize</code>:</li>
  <ul>
  	<li>Tama&ntilde;o de font del text de la signatura visible.</li>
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
  	<li><code>white</code>: El text de la signatura visible ser&aacute; de color blanc.</li>
  	<li><code>gray</code>: El text de la signatura visible ser&aacute; de color gris.</li>
  	<li><code>lightGray</code>: El text de la signatura visible ser&aacute; de color gris clar.</li>
  	<li><code>darkGray</code>: El text de la signatura visible ser&aacute; de color gris fosc.</li>
  	<li><code>xarxa</code>: El text de la signatura visible ser&aacute; de color vermell.</li>
  	<li><code>pink</code>: El text de la signatura visible ser&aacute; de color rosa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscateCertText</code>:</li>
  <ul>
  	<li><code>true</code>: S'ofusquen els identificadors d'usuari extrets del CN o DN del certificat i mostrats en la signatura visible PDF. No s'ofusquen les dades dels certificats de seud&oacute;nimo. Aquest és el valor per defecte.</li>
  	<li><code>false</code>: No s'ofusca la informaci&oacute;n dels certificats.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>
  	<li>Criteris d'ofuscaci&oacute;n dels identificadors d'usuari en les signatures visibles PDF. Ha de mostrar el següent patr&oacute;n:</li>
		<ul><li><code>caràcter;longitudDigitos;posicions;desplaçament</code></li></ul>
	<li>En aquest patr&oacute;n:</li>
	<ul>
	  <li><code>caràcter</code>: És el car&aacute;cter que usar per a ofuscar caràcters.</li>
	  <li><code>longitudDigitos</code>: N&uacute;mer m&iacute;nimo de d&iacute;gitos que ha de tenir una cadena de text perquè es consideri que ha d'ofuscar-se.</li>
	  <li><code>posicionis</code>: Llistat de posicions que indica qu&eacute; caràcters han de mostrar-se. El llistat s'expressa amb una sucesi&oacute;n de <code>true/false</code> separats per comes (','), on <code>true</code> indica que el car&aacute;cter ha de mostrar-se i <code>false</code> que no.</li>
	  <li><code>desplaçament</code>: Indica si s'admet el desplaçament de posicions de la m&aacute;scara per a mostrar tots els caràcters indicats (<code>true</code>) o si aquesta ha de respectar-se (<code>false</code>).</li>
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleSignature</code>:</li>
  <ul>
  	<li><code>default</code>: Es realitzar&aacute; signatura visible PDF si s'han proporcionat els parell&aacute;metres amb el &aacute;rea i la p&aacute;gina de signatura. Aquest és el valor per defecte.</li>
  	<li><code>want</code>: L'usuari ha de seleccionar el &aacute;rea de signatura visible. En cas de cancel·lar el procés:</li>
	<ul>
	  <li>Si la petici&oacute;n tambi&eacute;n inclou els parell&aacute;metres de &aacute;rea de signatura visible (posici&oacute;n i p&aacute;gina), s'usar&aacute;n dits parell&aacute;metres i es continuar&aacute; amb el procés de signatura.</li>
	  <li>Si la petici&oacute;n no inclou els parell&aacute;metres de &aacute;rea de signatura visible, es cancel·lar&aacute; el procés de signatura.</li>
    </ul>
	<li><code>optional</code>: L'usuari podr&aacute; triar si desitja incloure o no el &aacute;rea de signatura visible. En cas de cancel·lar el procés:</li>
	<ul>
	  <li>Si la petici&oacute;n tambi&eacute;n inclou els parell&aacute;metres de &aacute;rea de signatura visible (posici&oacute;n i p&aacute;gina), s'usar&aacute;n dits parell&aacute;metres i es continuar&aacute; amb el procés de signatura.</li>
	  <li>Si la petici&oacute;n no inclou els parell&aacute;metres de &aacute;rea de signatura visible, es realitzar&aacute; una signatura no visible.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleAppearance</code>:</li>
  <ul>
  	<li><code>default</code>: S'aplicar&aacute; l'aspecte per defecte per a la signatura visible PDF o, si es van proporcionar els parell&aacute;metres d'aspecte, l'aspecte configurat. Aquest és el valor per defecte.</li>
  	<li><code>custom</code>: L'usuari pot triar l'aspecte de la signatura visible. En cas de cancel·lar el procés, s'usar&aacute; l'aspecte per defecte.</li>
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
  	<li>Ruta del fitxer d'imatge JPEG que inserir en el document abans de signar-lo. Tambi&eacute;n pot indicar-se directament el Base 64 de la imatge. Aquest parell&aacute;metre s&oacute;l'es pot utilitzar en la primera signatura del document.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>
  	<li>N&uacute;nero de la p&aacute;gina del document PDF en la qual inserir la imatge.</li>
  	<li><code>0</code>: Inserir en totes les p&aacute;ginas</li>
  	<li><code>-1</code>: Inserir imatge en la &uacute;ltima p&aacute;gina.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada inferior esquerra de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada vertical des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada inferior esquerra de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada horitzontal des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada superior dreta de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>N&uacute;mer enter amb la coordenada vertical des de la cantonada inferior esquerra de la p&aacute;gina a la cantonada superior dreta de la imatge.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>
  	<li>Ruta del fitxer amb el contingut a a&ntilde;adir com a adjunt al PDF. Tambi&eacute;n pot indicar-se directament el Base 64 de les dades. Requereix establir attachFileName.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>
  	<li>Nom del qual assignar al fitxer adjunt.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>
  	<li>Descripci&oacute;n del document adjunt.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificationLevel</code>:</li>
  <ul>
  	<li><code>0</code>: Signatura sense certificar. Aquesta ser&iacute;a una signatura d'aprobaci&oacute;n. És el valor per defecte.</li>
  	<li><code>1</code>: Signatura certificada d'autor. Després d'aquesta mena de signatura certificada, no es permet ning&uacute;n canvio posterior en el document (no es poden agregar signatures, ni emplenar formularis).</li>
  	<li><code>2</code>: Signatura certificada d'autor per a formularis. Després d'aquesta mena de signatura certificada, s&oacute;l'es permet el farciment dels camps de formulari (no es poden agregar signatures).</li>
  	<li><code>3</code>: Signatura certificada com&uacute;n. Després d'aquesta mena de signatura certificada, s&oacute;l'es permet el farciment dels camps de formulari i la creaci&oacute;n de signatures d'aprobaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>compressPdf</code>:</li>
  <ul>
  	<li><code>true</code>: Comprimeix el PDF signat perquè ocupi menys tama&ntilde;o. S&oacute;l'es aplica si es tracta d'un PDF v4 o superior. Aquest és el valor per defecte.</li>
  	<li><code>false</code>: Mai es comprimeix el PDF signat.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>
  	<li><code>2</code>: Es declara que la versi&oacute;n del PDF de sortida és 1.2.</li>
  	<li><code>3</code>: Es declara que la versi&oacute;n del PDF de sortida és 1.3.</li>
  	<li><code>4</code>: Es declara que la versi&oacute;n del PDF de sortida és 1.4.</li>
  	<li><code>5</code>: Es declara que la versi&oacute;n del PDF de sortida és 1.5.</li>
  	<li><code>6</code>: Es declara que la versi&oacute;n del PDF de sortida és 1.6.</li>
  	<li><code>7</code>: Es declara que la versi&oacute;n del PDF de sortida és 1.7.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureSubFilter</code>:</li>
  <ul>
  	<li>Subfiltro declarat. Per defecte s'utilitza el de les signatures b&aacute;sicas (adbe.pkcs7.detached). Pot usar-se la cadena "ETSI.CAdES.detached" per a crear signes BES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>
  	<li>Raz&oacute;n per la qual es realitza la signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Ciutat en la qual es realitza la signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerContact</code>:</li>
  <ul>
  	<li>Informaci&oacute;n de contacte del signant.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Llistat de rols declarats pel signant (separats per "|").</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la pol&iacute;tica de signatura (normalment una URL cap a la pol&iacute;tica en format XML procesable), necessari per a generar signes XAdES-EPES.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Text Base 64 amb l'empremta digital de la pol&iacute;tica de signatura. És obligatori indicar aquest parell&aacute;metre si el valor indicat en policyIdentifier no és universalment accessible. Si es dóna valor a aquest parell&aacute;metre és obligatori tambi&eacute;n donar valor al parell&aacute;metre policyIdentifierHashAlgorithm.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que l'empremta digital indicada en el parell&aacute;metre policyIdentifierHash es calcul&oacute; mitjançant l'algorisme SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL cap al document que conté una descripci&oacute;n textual de la pol&iacute;tica de signatura.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>
  	<li>Contrase&ntilde;a d'obertura del PDF. No se suporta la signatura de documents PDF xifrats amb certificats o algorisme AES-256.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>
  	<li><code>true</code>: No interromp el procés de signatura sol·licitant interacci&oacute;n de l'usuari.</li>
  	<li><code>false</code>: Mostra di&aacute;logos a l'usuari si requereix del seu autorizaci&oacute;n o alg&uacute;n dato addicional per a signar. Aquest és el valor per defecte.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permet la signatura de documents PDF certificats. El resultat podr&iacute;a invalidar signatures anteriors del PDF.</li>
  	<li><code>false</code>: Produeix un error en signar documents PDF certificats.</li>
  	<li>S'omet: En cas de detectar que el document PDF d'entrada est&aacute; certificat, s'advertir&aacute; a l'usuari que la signatura podr&iacute;a invalidar signatures anteriors i se li permetre&aacute; triar si signar o cancel·lar l'operaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permet la signatura de documents PDF certificats. El resultat podr&iacute;a invalidar signatures anteriors del PDF.</li>
  	<li><code>false</code>: Produeix un error en signar documents PDF certificats.</li>
  	<li>S'omet: En cas de detectar que el document PDF d'entrada est&aacute; certificat, s'advertir&aacute; a l'usuari que la signatura podr&iacute;a invalidar signatures anteriors i se li permetre&aacute; triar si signar o cancel·lar l'operaci&oacute;n.</li>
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
  	<li>Tama&ntilde;o m&aacute;ximo en bytes de la signatura que s'incorporarà al PDF. Per defecte, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: S'utilitza l'atribut signingCertificateV2 en les signatures.</li>
  	<li><code>false</code>: S'utilitza l'atribut signingCertificateV1 en les signatures.</li>
  	<li>S'omet: S'utilitza l'atribut signingCertificateV1 en les signatures SHA1withRSA i signingCertificateV2 en la resta.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>
  	<li><code>true</code>: No es realitzar&aacute; la comprovació de PDF Shadow Attack durant la validaci&oacute;n de les signatures prèvies.</li>
  	<li><code>false</code>: Es realitzar&aacute; la comprovació de PDF Shadow Attack durant la validaci&oacute;n de les signatures prèvies i, en cas de detectar-se, es donar&aacute; la signatura per invàlida.</li>
  	<li>S'omet: Es realitzar&aacute; la comprobaci&oacute;n de PDF Shadow Attack durant la validaci&oacute;n de les signatures prèvies i, en cas de detectar-se, es consultar&aacute; a l'usuari si s'ha de continuar amb l'operaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModifiedForm</code>:</li>
  <ul>
  	<li><code>true</code>: No es realitzar&aacute; la comprobaci&oacute;n de canvis en els formularis del document ni PDF Shadow Attack durant la validaci&oacute;n de les signatures prèvies.</li>
  	<li><code>false</code>: Es realitzar&aacute; la comprobaci&oacute;n de canvis en els formularis del document durant la validaci&oacute;n de les signatures prèvies i, en cas de detectar-se, es donar&aacute; la signatura per inv&aacute;lida.</li>
  	<li>S'omet: Es realitzar&aacute; la comprobaci&oacute;n de canvis en els formularis del document durant la validaci&oacute;n de les signatures prèvies i, en cas de detectar-se, es consultar&aacute; a l'usuari si s'ha de continuar amb l'operaci&oacute;n.</li>
  </ul>
  </ul>
