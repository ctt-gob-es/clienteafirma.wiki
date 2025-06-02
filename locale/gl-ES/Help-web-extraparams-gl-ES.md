# Propiedades de configuración dos formatos de firma

## Asinas CAdES

  <p>A continuaci&oacute;n se listan as propiedades de configuraci&oacute;n admitidas polas firmas CAdES. Algunhas destas opcións poden non ter efecto en casos de firma nas que non apliquen, como no caso das contrafirmas.</p>  
  <ul>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>
  	<li><code>explicit</code>:	A firma resultante non incluír&aacute; os datos asinados. Se non se indica o par&aacute;metro mode configúrase autom&aacute;ticamente este comportamento.</li>
  	<li><code>implicit</code>:	A firma resultante non incluír&aacute; os datos asinados. A firma resultante incluír&aacute; internamente unha copia dos datos asinados. O uso deste valor podr&iacute;a xerar firmas de gran tama&ntilde;ou. Nas cofirmas, este par&aacute;metro ignorarse&aacute; se os datos xa estaban contidos na firma orixinal ou se non se proporcionan os datos.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>Identificador do tipo de dato asinado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>
  	<li>Descripci&oacute;n textual do tipo de datos asinado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador da pol&iacute;tica de firma, necesario para xerar asinas CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadea Base 64 coa pegada dixital da pol&iacute;tica de firma. É obrigatorio indicar este par&aacute;metro se de indic&oacute; tambi&eacute;n policyIdentifier, do mesmo xeito que é obrigatorio tambi&eacute;n dar valor ao par&aacute;metro policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>XA1</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA1.</li>
  	<li><code>XA-256</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-256.</li>
  	<li><code>XA-384</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-384.</li>
  	<li><code>XA-512</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accesible cara ao documento (normalmente PDF) que contén unha descripci&oacute;n textual da pol&iacute;tica de firma. Este par&aacute;metro é opcional mesmo se se desexa xerar asinas CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>:	Indica que debe incluírse na firma &uacute;nicamente o certificado do asinante.</li>
  	<li><code>false</code>:	Indica que debe incluírse na firma toda a cadea de certificaci&oacute;n do certificado asinante. Valor por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accesible cara ao documento (normalmente PDF) que contén unha descripci&oacute;n textual da pol&iacute;tica de firma. Este par&aacute;metro é opcional mesmo se se desexa xerar asinas CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega á firma un campo coa cidade na que se realiza a firma. A codificaci&oacute;n debe ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega á firma un campo co c&oacute;digo postal onde se realiza a firma. A codificaci&oacute;n debe ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega á firma un campo co pa&iacute;s na que se realiza a firma. A codificaci&oacute;n debe ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega á firma campos cos cargos atribuídos ao asinante. Deben separarse os cargos co car&aacute;cter "|" (e este non pode estar no propio texto de ning&uacute;n cargo).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>N&uacute;mero de CommitmentTypeIndications que se van a declarar. Estes son os motivos que se declaran para a firma. Os valores concretos especifícanse con commitmentTypeIndicationnIdentifier e commitmentTypeIndicationnDescription, onde ‘n’ vai desde 0 ata o valor indicado nesta propiedade menos 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Establece que o CommitmentTypeIndications n&uacute;mero n (contando desde cero) é "Proba de orixe".</li>
  	<li><code>2</code>:	Establece que o CommitmentTypeIndications n&uacute;mero n (contando desde cero) é "Proba de recepci&oacute;n".</li>
  	<li><code>3</code>:	Establece que o CommitmentTypeIndications n&uacute;mero n (contando desde cero) é "Proba de entrega".</li>
  	<li><code>4</code>:	Establece que o CommitmentTypeIndications n&uacute;mero n (contando desde cero) é "Proba de env&iacute;ou".</li>
  	<li><code>5</code>:	Establece que o CommitmentTypeIndications n&uacute;mero n (contando desde cero) é "Proba de aprobaci&oacute;n".</li>
  	<li><code>6</code>:	Establece que o CommitmentTypeIndications n&uacute;mero n (contando desde cero) é "Proba de creaci&oacute;n".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Lista de indicadores textuais separados polo car&aacute;cter '|' que se achegan como calificadores adicionais do CommitmentTypeIndication n&uacute;mero n (atributo opcional). Normalmente son OID. Os elementos da lista non poden conter o car&aacute;cter '|' (xa que este úsase como separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>true</code>:	Incluírse&aacute; o atributo SigningCertificateV2 na firma.</li>
  	<li><code>false</code> (Ou outro valor):	Incluírse&aacute; o atributo SigningCertificate na firma.</li>
  	<li>Sen especificar:	Incluírse&aacute; SigningCertificate se a firma utiliza un algoritmo de firma XA1 e SigningCertificateV2 para o resto de algoritmos.</li>
	</ul>
  </ul>
  
  
## Firmas XAdES
  <p>A continuaci&oacute;n se listan as propiedades de configuraci&oacute;n admitidas polas firmas XAdES. Algunhas destas opcións poden non ter efecto en casos de firma nas que non apliquen, como no caso das contrafirmas.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>insertEnvelopedSignatureOnNodeByXPath</code>:</li>
  <ul>
  	<li>Expresi&oacute;n XPath (v1) que indica o nodo baixo o cal debe inserirse o nodo de firma no caso dunha firma Enveloped. Se a expresi&oacute;n devolve m&aacute;s dun nodo, úsase só o primeiro. Se a expresi&oacute;n non devolve nodos ou est&aacute; mal construída lanzarse&aacute; unha excepci&oacute;n. Este par&aacute;metro só ten efecto en firmas Enveloped.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>
  	<li><code>true</code>: Usa un Manifest de XMLDSig coas referencias de firma no canto de asinar directamente estas referencias. Ignórase na operaci&oacute;n de cofirma. Isto permite que sexa opcional a comprobaci&oacute;n do destino e pegadas dixitais das referencias.</li>
  	<li><code>false</code>: Xera as firmas normalmente, sen Manifest (comportamento por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>
  	<li>URI que referencia aos datos que se desexan sinatura dentro dunha firma manifest. ‘n’ indica o n&uacute;mero de referencia de entre as que se queren asinar, empezando en ‘1’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>precalculatedHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>XA1</code>: Indica que as pegadas dixitais dos datos referenciados no manifest calculáronse mediante o algoritmo XA1.</li>
  	<li><code>XA-256</code>: Indica que as pegadas dixitais dos datos referenciados no manifest calculáronse mediante o algoritmo XA-256.</li>
  	<li><code>XA-384</code>: Indica que as pegadas dixitais dos datos referenciados no manifest calculáronse mediante o algoritmo XA-284.</li>
  	<li><code>XA-512</code>: Indica que as pegadas dixitais dos datos referenciados no manifest calculáronse mediante o algoritmo XA-512.</li>
	</ul>
<li style="margin-top: 10pt"><code>md<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Base 64 coa pegada dixital dos datos asociados á referencia ‘n’. O algoritmo de pegada ser&aacute; o indicado en <code>precalculatedHashAlgorithm</code></li>
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>
  	<li>CONSINTA-Type dos datos asociados á referencia ‘n’ nunha firma manifest. Se non se indica este par&aacute;metro, utilizarse&aacute; o tipo ‘application/octet-stream’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>
  	<li>OID ou URN do tipo de dato asinado para a referencia n&uacute;mero ‘n’ nunha firma manifest. Este par&aacute;metro é complementario (que non excluínte) ao par&aacute;metro <code>mimetype<i><b>n</b></i></code>.</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Codificaci&oacute;n dos datos asociados á referencia n&uacute;mero ‘n’ nunha firma manifest. Un uso incorrecto deste par&aacute;metro pode provocar a generaci&oacute;n dunha firma inv&aacute;lida.</li>
  </ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyValue</code>:</li>
  	<ul>
  	<li><code>true</code>: Inclúe o nodo KeyValue dentro de KeyInfo de XAdES (comportamento por defecto).</li>
  	<li><code>false</code>: Non inclúe o nodo KeyValue dentro de KeyInfo de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyName</code>:</li>
  	<ul>
  	<li><code>true</code>: Inclúe o nodo KeyName dentro de KeyInfo de XAdES.</li>
  	<li><code>false</code>: Non inclúe o nodo KeyName dentro de KeyInfo de XAdES (comportamento por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidXpathExtraTransformsOnEnveloped</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita a inclusi&oacute;n da transformaci&oacute;n XPATH2 que normalmente se a&ntilde;ade para posibilitar as cofirmas e que elimina todas as firmas do documento para deixar &uacute;nicamente o contido. ADVERTENCIA: A cofirma dun documento no que polo menos unha das firmas non inclúe a transformaci&oacute;n XPATH, dar&aacute; lugar a un documento de firma que potencialmente ser&aacute; validado incorrectamente polos validadores de firma. Por este motivo, s&oacute;o permítese o uso deste par&aacute;metro na operaci&oacute;n de firma (non na de cofirma).</li>
  	<li><code>false</code>: Inclúe a transformaci&oacute;n XPATH2 posibilita as cofirmas eliminando todas as firmas do documento para deixar &uacute;nicamente o contido (comportamento por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>format</code>:</li>
  	<ul>
  	<li><code>XAdES Enveloping</code>: Xera firmas en formato Enveloping. Este é o formato que se utiliza por defecto cando non se indica ningún.</li>
  	<li><code>XAdES Enveloped</code>: Xera firmas en formato Enveloped.</li>
  	<li><code>XAdES Detached</code>: Xera firmas en formato Internally Detached.</li>
  	<li><code>XAdES Externally Detached</code>:Xera firmas en formato Externally Detached.</li>
	</ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que debe incluírse na firma &uacute;nicamente o certificado do asinante.</li>
  	<li><code>false</code>: Indica que debe incluírse na firma toda a cadea de certificaci&oacute;n do certificado asinante. Valor por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador da pol&iacute;tica de firma (normalmente un URL cara á pol&iacute;tica en formato XML procesable), necesario para xerar asinas XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadea Base 64 coa pegada dixital da pol&iacute;tica de firma. É obrigatorio indicar este par&aacute;metro se de indic&oacute; tambi&eacute;n policyIdentifier, do mesmo xeito que é obrigatorio tambi&eacute;n dar valor ao par&aacute;metro policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>XA1</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA1.</li>
  	<li><code>XA-256</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-256.</li>
  	<li><code>XA-384</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-384.</li>
  	<li><code>XA-512</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accesible cara ao documento (normalmente PDF) que contén unha descripci&oacute;n textual da pol&iacute;tica de firma. Este par&aacute;metro é opcional mesmo se se desexa xerar asinas XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>
  	<li>Descripci&oacute;n textual da pol&iacute;tica de firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado. Este par&aacute;metro é opcional mesmo se se desexa xerar asinas XAdES-EPES.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega á firma campos cos cargos atribuídos ao asinante. Deben separarse os cargos co car&aacute;cter "|" (e este non pode estar no propio texto de ning&uacute;n cargo). No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega á firma un campo coa cidade na que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega á firma un campo coa provincia na que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega á firma un campo co c&oacute;digo postal no que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega á firma un campo co pa&iacute;s no que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>referencesDigestMethod</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#xa1</code>:	Usa o algoritmo XA1 para o c&aacute;lculo das pegadas dixitais das referencias XML asinadas.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#xa256</code>:	Usa o algoritmo XA-256 para o c&aacute;lculo das pegadas dixitais das referencias XML asinadas.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#xa512</code>:	Usa o algoritmo XA-512 para o c&aacute;lculo das pegadas dixitais das referencias XML asinadas. Este é o comportamento por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>
  	<li>CONSINTA-Type dos datos a asinar. Se non se indica este par&aacute;metro o sistema tenta auto-detectar o tipo, establecendo o m&aacute;s aproximado (que pode non ser o estritamente correcto).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>
  	<li>URI coa codificaci&oacute;n dos datos a asinar (ver a  documentaci&oacute;n do elemento Object de XMLDSig para m&aacute;s informaci&oacute;n). Un uso incorrecto deste par&aacute;metro pode provocar a generaci&oacute;n dunha firma inv&aacute;lida. Se se proporcionan datos a asinar previamente codificados en Base64 pero se desexa sexan considerados como a súa forma descodificada, debe establecerse este valor a http://www.w3.org/2000/09/xmldsig#base64 e especificarse o tipo real no par&aacute;metro mimeType. Por exemplo, para asinar unha imaxe PNG facendo que a firma se refira á súa forma binaria directa, pode proporcionarse a imaxe directamente codificada en Base64 indicando o encoding como http://www.w3.org/2000/09/xmldsig#base64 e o mimeType como image/png. O valor debe ser sempre un URI.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>
  	<li>Codificaci&oacute;n do XML de saída. Se non se indica este valor téntase auto-detectar a partir do XML de entrada (se os datos a asinar son un XML).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>OID ou URN de tipo OID co identificador do tipo de dato asinado. Este par&aacute;metro é complementario (que non excluínte) ao par&aacute;metro mimeType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>canonicalizationAlgorithm</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/tr/2001/rec-xml-c14n-20010315</code>:	Asínase o XML con canonizado XML 1.0 inclusivo (valor por defecto). </li>
  	<li><code>http://www.w3.org/tr/2001/rec-xml-c14n-20010315#WithComments</code>:	Asínase o XML con canonizado XML 1.0  inclusivo con comentarios.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#</code>: Asínase o XML con canonizado XML 1.0 exclusivo.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#WithComments</code>: Asínase o XML con canonizado XML 1.0 exclusivo con comentarios.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:	URL de definici&oacute;n do espazo de nomes de XAdES correspondente á versi&oacute;n 1.3.2 de XAdES. Este é o valor por defecto.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:	URL de definici&oacute;n do espazo de nomes de XAdES correspondente á versi&oacute;n 1.4.1 de XAdES. Se se establece este par&aacute;metro é posible que se necesite establecer tambi&eacute;n o par&aacute;metro signedPropertiesTypeUrl para evitar incoherencias na versi&oacute;n de XAdES.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:	URL de definici&oacute;n do tipo das propiedades asinadas (Signed Properties) de XAdES. Este é o valor por defecto.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:	URL de definici&oacute;n do tipo das propiedades asinadas (Signed Properties) de XAdES v1.3.2.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:	URL de definici&oacute;n do tipo das propiedades asinadas (Signed Properties) de XAdES v1.4.1. Se se establece este par&aacute;metro é posible que se necesite establecer tambi&eacute;n o par&aacute;metro xadesNamespace para evitar incoherencias na versi&oacute;n de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>ignoreStyleSheets</code>:</li>
  	<ul>
  	<li><code>true</code>: Se se asina un XML con follas de estilo, ignora &eacute;stas dej&aacute;ndolas sen asinar.</li>
  	<li><code>false</code>: Se se asina un XML con follas de estilo, firma tambi&eacute;n as follas de estilo (valor por defecto, consultar notas adicionais sobre sinatura de follas de estilo).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>
  	<li><code>true</code>: Non declara transformacións Base64 mesmo se son necesarias.</li>
  	<li><code>false</code>: Declara as transformacións Base64 cando se codificaron internamente os datos a asinar en Base64 (valor por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita que se mostren di&aacute;logos gr&aacute;ficos adicionais ao usuario (como por exemplo, para a dereferenciaci&oacute;n de follas de estilo enlazadas con rutas relativas).</li>
  	<li><code>false</code>: Permite que se mostren di&aacute;logos gr&aacute;ficos adicionais ao usuario.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>
  	<li>N&uacute;mero de transformacións a aplicar ao contido asinado. Debe indicarse posteriormente igual n&uacute;mero de par&aacute;metros xmlTransformnType, substituíndo n por un ordinal consecutivo, comezando en 0 (ver notas adicionais sobre indicaci&oacute;n de transformacións adicionais).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>:	Indica que os datos que se proporcionan para asinar xa est&aacute;n codificados en Base64 e débese declarar esta transformaci&oacute;n adicional para que se decodifiquen antes de asinalos. Esta transformaci&oacute;n Base64 é adicional á transformaci&oacute;n necesaria para pasar os datos a trav&eacute;s dos m&eacute;todos de sinatura de Autofirma.</li>
  	<li><code>http://www.w3.org/tr/1999/rec-xpath-19991116</code>:	O contido débese procesar mediante esta transformaci&oacute;n XPATH antes de ser asinado. &uacute;nicamente é aplicable cando se asina contido XML.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:	O contido débese procesar mediante esta transformaci&oacute;n XPATH2 antes de ser asinado. &uacute;nicamente é aplicable cando se asina contido XML.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>
  	<li>Subtipo da transformaci&oacute;n n. Os valores aceptados e as súas funcionalidades dependen do valor indicado en xmlTransformnType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>
  	<li>Corpo da transformaci&oacute;n n. Os valores aceptados e as súas funcionalidades dependen dos valores indicados en xmlTransformnType e en xmlTransformnSubtype.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>
  	<li>Identificador do nodo (establecido mediante o atributo "Ide") que se desexa asinar dentro dun XML.</li>
  </ul>	
<li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>N&uacute;mero de CommitmentTypeIndications que se van a declarar. Estes son os motivos que se declaran para a firma. Os valores concretos especifícanse con commitmentTypeIndicationnIdentifier e commitmentTypeIndicationnDescription, onde ‘n’ vai desde 0 ata o valor menos 1 indicado nesta propiedade.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Establece que o CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (contando desde cero) é "Proba de orixe".</li>
  	<li><code>2</code>:	Establece que o CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (contando desde cero) é "Proba de recepci&oacute;n".</li>
  	<li><code>3</code>:	Establece que o CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (contando desde cero) é "Proba de entrega".</li>
  	<li><code>4</code>:	Establece que o CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (contando desde cero) é "Proba de env&iacute;ou".</li>
  	<li><code>5</code>:	Establece que o CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (contando desde cero) é "Proba de aprobaci&oacute;n".</li>
  	<li><code>6</code>:	Establece que o CommitmentTypeIndications n&uacute;mero <i><b>n</b></i> (contando desde cero) é "Proba de creaci&oacute;n".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>
  	<li>Establece a descripci&oacute;n do CommitmentTypeIndications n&uacute;mero <i><b>n</b></i>. Este atributo é opcional.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>DocumentationReferences</code>:</li>
  <ul>
  	<li>Lista de URL separadas polo car&aacute;cter '|' que se achegan como referencias documentais do CommitmentTypeIndication n&uacute;mero <i><b>n</b></i> (atributo opcional). O URL da lista non poden conter o car&aacute;cter '|' (xa que este úsase como separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Lista de indicadores textuais separados polo car&aacute;cter '|' que se achegan como calificadores adicionais do CommitmentTypeIndication n&uacute;mero <i><b>n</b></i> (atributo opcional). Normalmente son OID. Os elementos da lista non poden conter o car&aacute;cter '|' (xa que este úsase como separador).</li>
  </ul>
  </ul>

## Asinas Factura Electr&oacute;nica

  <p>A continuaci&oacute;n se listan as propiedades de configuraci&oacute;n admitidas polas firmas de factura electr&oacute;nica (Facturae).</p>  
  <ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega á firma un campo coa cidade na que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega á firma un campo coa provincia na que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega á firma un campo co c&oacute;digo postal no que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega á firma un campo co pa&iacute;s no que se realiza a firma. No caso de que se asine un XML, a codificaci&oacute;n do texto usado debe adecuarse ao XML asinado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>
  	<li>URL de definici&oacute;n do espazo de nomes de XAdES (o uso deste par&aacute;metro pode condicionar a declaraci&oacute;n de versi&oacute;n de XAdES). Se se establece este par&aacute;metro é posible que se necesite establecer tambi&eacute;n o par&aacute;metro signedPropertiesTypeUrl para evitar incoherencias na versi&oacute;n de XAdES.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>
  	<li>URL de definici&oacute;n do tipo das propiedades asinadas (Signed Properties) de XAdES. Se se establece este par&aacute;metro é posible que se necesite establecer tambi&eacute;n o par&aacute;metro xadesNamespace para evitar incoherencias na versi&oacute;n de XAdES. Se non se establece úsase o valor por defecto: http://uri.etsi.org/01903#SignedProperties.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  	<ul>
  	<li><code>emisor</code>:	Declara que o asinante é o emisor da factura. Este é o valor por defecto.</li>
  	<li><code>receptor</code>:	Declara que o asinante é o receptor da factura.</li>
  	<li><code>terceiro</code>:	Declara que o asinante é un terceiro con respecto á factura.</li>
  	<li><code>supplier</code>:	Declara que o asinante é o emisor da factura.</li>
  	<li><code>customer</code>:	Declara que o asinante é o receptor da factura.</li>
  	<li><code>third party</code>:	Declara que o asinante é un terceiro con respecto á factura.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>:	Identificador da pol&iacute;tica de firma 3.1. Este é o valor por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:	Pegada dixital para configurar a pol&iacute;tica de firma 3.1. Este é o valor por defecto.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>XA1</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA1.</li>
  	<li><code>XA-256</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-256.</li>
  	<li><code>XA-384</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-384.</li>
  	<li><code>XA-512</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-512.</li>
	</ul>
  </ul>

## Asinas PAdES

  <p>A continuaci&oacute;n se listan as propiedades de configuraci&oacute;n admitidas polas firmas PAdES.</p>
  <ul>  
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que debe incluírse na firma &uacute;nicamente o certificado do asinante.</li>
  	<li><code>false</code>: Indica que debe incluírse na firma toda a cadea de certificaci&oacute;n do certificado asinante. Valor por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>
  	<li><code>true</code>: Sempre crear&aacute; unha revisi&oacute;n ao asinar. Require que o documento cumpra a especificaci&oacute;n PDF 1.7 (ISO 32000-1:2008)</li>
  	<li><code>false</code>: Non crear&aacute; revisi&oacute;n na primeira firma e s&iacute; nas seguintes.</li>
	</ul>
  <li style="margin-top: 10pt"><code>signatureField</code>:</li>
  <ul>
  	<li>Nome do campo de firma preexistente no que inserir a firma.</li>
  </ul>
   <li style="margin-top: 10pt"><code>signaturePages</code>:</li>
  <ul>
  	<li>Indica as p&aacute;ginas nas que debe aparecer visible a firma.</li>
  	<li>Admite os seguintes valores:</li>
  	<ul>
	  <li><code>all</code>: Para indicar que a firma visible apareza en todas as p&aacute;ginas do documento, debérselle&aacute; de dar este valor. </li>
	  <li><code>append</code>: Se a firma visible debe de aparecer nunha nova p&aacute;gina en branco a&ntilde;adida ao final do documento, debérselle&aacute; de dar este valor.</li>
	  <li>P&aacute;gina ou listaxe de p&aacute;ginas: Nesta opci&oacute;n permítese seleccionar a p&aacute;gina ou rango de p&aacute;ginas onde aparecer&aacute; a firma
	  	visible. Se se desexa indicar unha p&aacute;gina ou varias p&aacute;ginas onde estampar a firma visible, é posible indicando p&aacute;gina a p&aacute;gina cun 
	  	separaci&oacute;n de comas (<code>1,4,7</code>: Estámpase nas p&aacute;ginas 1, 4 e 7) ou indicando un rango de p&aacute;ginas a trav&eacute;s dun gui&oacute;n 
	  	(<code>1-8</code>: Estámpase nas p&aacute;ginas desde a 1 ata a 8). Tal e como se explica no p&aacute;rrafo anterior, permítese indicar as p&aacute;ginas 
	  	cun valor negativo, onde se comezar&aacute; desde o final (<code>1,-1</code>: Estamparse&aacute; na primeira e &uacute;ltima p&aacute;gina).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada horizontal desde a esquina inferior esquerda da p&aacute;gina á esquina inferior esquerda  do campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada vertical desde a esquina inferior esquerda da p&aacute;gina á esquina inferior esquerda  do campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada horizontal desde a esquina inferior esquerda da p&aacute;gina á esquina superior dereita  do campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada vertical desde a esquina inferior esquerda da p&aacute;gina á esquina superior dereita  do campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRubricImage</code>:</li>
  <ul>
  	<li>Ruta do ficheiro coa imaxe JPEG da imaxe a mostrar aplicar na firma visible PDF. Tambi&eacute;n pode indicarse directamente a Base 64 da imaxe.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2Text</code>:</li>
  <ul>
  	<li>Texto que mostrar no campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontFamily</code>:</li>
  <ul>
  	<li><code>0</code>: O texto da firma visible mostrarse&aacute; con fonte Courier. Este é o valor por defecto.</li>
  	<li><code>1</code>: O texto da firma visible mostrarse&aacute; con fonte Helv&eacute;tica.</li>
  	<li><code>2</code>: O texto da firma visible mostrarse&aacute; con fonte Times Roman.</li>
  	<li><code>3</code>: O texto da firma visible mostrarse&aacute; con fonte Symbol.</li>
  	<li><code>4</code>: O texto da firma visible mostrarse&aacute; con fonte ZapfDingBats.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontSize</code>:</li>
  <ul>
  	<li>Tama&ntilde;ou de fonte do texto da firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontStyle</code>:</li>
  <ul>
  	<li><code>0</code>: Texto da firma visible sen estilo. Valor por defecto.</li>
  	<li><code>1</code>: Texto da firma visible en negrita.</li>
  	<li><code>2</code>: Texto da firma visible en cursiva.</li>
  	<li><code>4</code>: Texto da firma visible subliñado.</li>
  	<li><code>8</code>: Texto da firma visible tachado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontColor</code>:</li>
  <ul>
  	<li><code>black</code>: Texto da firma visible sen estilo. Valor por defecto.</li>
  	<li><code>white</code>: O texto da firma visible ser&aacute; de cor branca.</li>
  	<li><code>gray</code>: O texto da firma visible ser&aacute; de cor gris.</li>
  	<li><code>lightGray</code>: O texto da firma visible ser&aacute; de cor gris claro.</li>
  	<li><code>darkGray</code>: O texto da firma visible ser&aacute; de cor gris escuro.</li>
  	<li><code>rede</code>: O texto da firma visible ser&aacute; de cor vermella.</li>
  	<li><code>pink</code>: O texto da firma visible ser&aacute; de cor rosa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscateCertText</code>:</li>
  <ul>
  	<li><code>true</code>: Se ofuscan os identificadores de usuario extraídos do CN ou DN do certificado e mostrados na firma visible PDF. Non se ofuscan os datos dos certificados de seud&oacute;nimo. Este é o valor por defecto.</li>
  	<li><code>false</code>: Non se ofusca a informaci&oacute;n dos certificados.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>
  	<li>Criterios de ofuscaci&oacute;n dos identificadores de usuario nas firmas visibles PDF. Debe mostrar o seguinte patr&oacute;n:</li>
		<ul><li><code>carácter;longitudDigitos;posicións;desprazamento</code></li></ul>
	<li>Neste patr&oacute;n:</li>
	<ul>
	  <li><code>carácter</code>: É o car&aacute;cter que usar para ofuscar caracteres.</li>
	  <li><code>longitudDigitos</code>: N&uacute;mero m&iacute;nimo de d&iacute;gitos que debe ter unha cadea de texto para que se considere que debe ofuscarse.</li>
	  <li><code>posicións</code>: Listaxe de posicións que indica qu&eacute; caracteres deben mostrarse. A listaxe exprésase cunha sucesi&oacute;n de <code>true/false</code> separados por comas (','), onde <code>true</code> indica que o car&aacute;cter debe mostrarse e <code>false</code> que non.</li>
	  <li><code>desprazamento</code>: Indica se se admite o desprazamento de posicións da m&aacute;scara para mostrar todos os caracteres indicados (<code>true</code>) ou se esta debe respectarse (<code>false</code>).</li>
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleSignature</code>:</li>
  <ul>
  	<li><code>default</code>: Realizarse&aacute; firma visible PDF se se proporcionaron o par&aacute;metros co &aacute;rea e a p&aacute;gina de firma. Este é o valor por defecto.</li>
  	<li><code>want</code>: O usuario debe seleccionar o &aacute;rea de firma visible. En caso de cancelar o proceso:</li>
	<ul>
	  <li>Se a petici&oacute;n tambi&eacute;n inclúe o par&aacute;metros de &aacute;rea de firma visible (posici&oacute;n e p&aacute;gina), usarse&aacute;n estes par&aacute;metros e continuarse&aacute; co proceso de firma.</li>
	  <li>Se a petici&oacute;n non inclúe o par&aacute;metros de &aacute;rea de firma visible, cancelarse&aacute; o proceso de firma.</li>
    </ul>
	<li><code>optional</code>: O usuario podr&aacute; elixir se desexa incluír ou non o &aacute;rea de firma visible. En caso de cancelar o proceso:</li>
	<ul>
	  <li>Se a petici&oacute;n tambi&eacute;n inclúe o par&aacute;metros de &aacute;rea de firma visible (posici&oacute;n e p&aacute;gina), usarse&aacute;n estes par&aacute;metros e continuarse&aacute; co proceso de firma.</li>
	  <li>Se a petici&oacute;n non inclúe o par&aacute;metros de &aacute;rea de firma visible, realizarse&aacute; unha firma non visible.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleAppearance</code>:</li>
  <ul>
  	<li><code>default</code>: Aplicarse&aacute; o aspecto por defecto para a firma visible PDF ou, se se proporcionaron o par&aacute;metros de aspecto, o aspecto configurado. Este é o valor por defecto.</li>
  	<li><code>custom</code>: O usuario pode elixir o aspecto da firma visible. En caso de cancelar o proceso, usarse&aacute; o aspecto por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRotation</code>:</li>
  <ul>
  	<li><code>0</code>: Non rota o texto do campo de firma. Este é o valor por defecto.</li>
  	<li><code>90</code>: Rota 90 graos en sentido horario o texto do campo de firma. Ignorarase calquera configuración de imaxe de firma.</li>
  	<li><code>180</code>: Rota 180 graos en sentido horario o texto do campo de firma. Ignorarase calquera configuración de imaxe de firma.</li>
  	<li><code>270</code>: Rota 270 graos en sentido horario o texto do campo de firma. Ignorarase calquera configuración de imaxe de firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeQuestionMark</code>:</li>
  <ul>
  	<li><code>true</code>: Permitirse ao lector de PDF mostrar xunto á firma visible unha marca que índique o resultado obtido ao validala. A aparencia desta marca depende completamente do lector de PDF utilizado e é este o que decide se se mostra. Por exemplo, a marca podería non mostrarse cando se definise unha imaxe de fondo na firma.</li>
  	<li><code>false</code>: Non permite mostrar a marca co resultado da validación. Este é o valor por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>image</code>:</li>
  <ul>
  	<li>Ruta do ficheiro de imaxe JPEG que inserir no documento antes de asinalo. Tambi&eacute;n pode indicarse directamente a Base 64 da imaxe. Este par&aacute;metro s&oacute;o pódese utilizar na primeira sinatura do documento.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>
  	<li>N&uacute;mero da p&aacute;gina do documento PDF na que inserir a imaxe.</li>
  	<li><code>0</code>: Inserir en todas as p&aacute;ginas</li>
  	<li><code>-1</code>: Inserir imaxe na &uacute;ltima p&aacute;gina.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada horizontal desde a esquina inferior esquerda da p&aacute;gina á esquina inferior esquerda da imaxe.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada vertical desde a esquina inferior esquerda da p&aacute;gina á esquina inferior esquerda da imaxe.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada horizontal desde a esquina inferior esquerda da p&aacute;gina á esquina superior dereita da imaxe.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>N&uacute;mero enteiro coa coordenada vertical desde a esquina inferior esquerda da p&aacute;gina á esquina superior dereita da imaxe.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>
  	<li>Ruta do ficheiro co contido a a&ntilde;adir como adxunto ao PDF. Tambi&eacute;n pode indicarse directamente a Base 64 dos datos. Require establecer attachFileName.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>
  	<li>Nome do que asignar ao ficheiro adxunto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>
  	<li>Descripci&oacute;n do documento adxunto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificationLevel</code>:</li>
  <ul>
  	<li><code>0</code>: Firma sen certificar. Esta ser&iacute;a unha sinatura de aprobaci&oacute;n. É o valor por defecto.</li>
  	<li><code>1</code>: Firma certificada de autor. Tras este tipo de firma certificada, non se permite ning&uacute;n cambio posterior no documento (non se poden agregar firmas, nin encher formularios).</li>
  	<li><code>2</code>: Firma certificada de autor para formularios. Tras este tipo de firma certificada, s&oacute;o permítese o recheo dos campos de formulario (non se poden agregar firmas).</li>
  	<li><code>3</code>: Firma certificada com&uacute;n. Tras este tipo de firma certificada, s&oacute;o permítese o recheo dos campos de formulario e a creaci&oacute;n de firmas de aprobaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>compressPdf</code>:</li>
  <ul>
  	<li><code>true</code>: Comprime o PDF asinado para que ocupe menos tama&ntilde;ou. S&oacute;o aplícase se se trata dun PDF v4 ou superior. Este é o valor por defecto.</li>
  	<li><code>false</code>: Nunca se comprime o PDF asinado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>
  	<li><code>2</code>: Declárase que a versi&oacute;n do PDF de saída é 1.2.</li>
  	<li><code>3</code>: Declárase que a versi&oacute;n do PDF de saída é 1.3.</li>
  	<li><code>4</code>: Declárase que a versi&oacute;n do PDF de saída é 1.4.</li>
  	<li><code>5</code>: Declárase que a versi&oacute;n do PDF de saída é 1.5.</li>
  	<li><code>6</code>: Declárase que a versi&oacute;n do PDF de saída é 1.6.</li>
  	<li><code>7</code>: Declárase que a versi&oacute;n do PDF de saída é 1.7.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureSubFilter</code>:</li>
  <ul>
  	<li>Subfiltro declarado. Por defecto utilízase o das firmas b&aacute;sicas (adbe.pkcs7.detached). Pode usarse a cadea "ETSI.CAdES.detached" para crear asinas BES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>
  	<li>Raz&oacute;n pola que se realiza a firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Cidade na que se realiza a firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerContact</code>:</li>
  <ul>
  	<li>Informaci&oacute;n de contacto do asinante.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Listaxe de roles declarados polo asinante (separados por "|").</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador da pol&iacute;tica de firma (normalmente un URL cara á pol&iacute;tica en formato XML procesable), necesario para xerar asinas XAdES-EPES.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Texto Base 64 coa pegada dixital da pol&iacute;tica de firma. É obrigatorio indicar este par&aacute;metro se o valor indicado en policyIdentifier non é universalmente accesible. Se se dá valor a este par&aacute;metro é obrigatorio tambi&eacute;n dar valor ao par&aacute;metro policyIdentifierHashAlgorithm.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>XA1</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA1.</li>
  	<li><code>XA-256</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-256.</li>
  	<li><code>XA-384</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-384.</li>
  	<li><code>XA-512</code>:	Indica que a pegada dixital indicada no par&aacute;metro policyIdentifierHash se calcul&oacute; mediante o algoritmo XA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL cara ao documento que contén unha descripci&oacute;n textual da pol&iacute;tica de firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>
  	<li>Contrase&ntilde;a de apertura do PDF. Non se soporta a sinatura de documentos PDF cifrados con certificados ou algoritmo AES-256.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>
  	<li><code>true</code>: Non interrompe o proceso de firma solicitando interacci&oacute;n do usuario.</li>
  	<li><code>false</code>: Mostra di&aacute;logos ao usuario se require do seu autorizaci&oacute;n ou alg&uacute;n dato adicional para asinar. Este é o valor por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permite a sinatura de documentos PDF certificados. O resultado podr&iacute;a invalidar firmas anteriores do PDF.</li>
  	<li><code>false</code>: Produce un erro ao asinar documentos PDF certificados.</li>
  	<li>Se omite: En caso de detectar que o documento PDF de entrada est&aacute; certificado, advertirse&aacute; ao usuario de que a firma podr&iacute;a invalidar firmas anteriores e permitírselle&aacute; elixir se asinar ou cancelar a operaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permite a sinatura de documentos PDF certificados. O resultado podr&iacute;a invalidar firmas anteriores do PDF.</li>
  	<li><code>false</code>: Produce un erro ao asinar documentos PDF certificados.</li>
  	<li>Se omite: En caso de detectar que o documento PDF de entrada est&aacute; certificado, advertirse&aacute; ao usuario de que a firma podr&iacute;a invalidar firmas anteriores e permitírselle&aacute; elixir se asinar ou cancelar a operaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowCosigningUnregisteredSignatures</code>:</li>
  <ul>
  	<li><code>true</code>: Permite asinar documentos PDF con firmas previas non rexistradas.</li>
  	<li><code>false</code>: Non permite asinar documentos PDF con firmas previas non rexistradas.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: Utilízase o atributo signingCertificateV2 nas firmas.</li>
  	<li><code>false</code>: Utilízase o atributo signingCertificateV1 nas firmas.</li>
  	<li>Se omite: Utilízase o atributo signingCertificateV1 nas firmas XA1withRSA e signingCertificateV2 no resto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReservedSize</code>:</li>
  <ul>
  	<li>Tama&ntilde;ou m&aacute;ximo en bytes da firma que se incorporará ao PDF. Por defecto, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: Utilízase o atributo signingCertificateV2 nas firmas.</li>
  	<li><code>false</code>: Utilízase o atributo signingCertificateV1 nas firmas.</li>
  	<li>Se omite: Utilízase o atributo signingCertificateV1 nas firmas XA1withRSA e signingCertificateV2 no resto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>
  	<li><code>true</code>: Non se realizar&aacute; a comprobación de PDF Xadow Attack durante a validaci&oacute;n das firmas previas.</li>
  	<li><code>false</code>: Realizarse&aacute; a comprobación de PDF Xadow Attack durante a validaci&oacute;n das firmas previas e, en caso de detectarse, darse&aacute; a firma por inválida.</li>
  	<li>Se omite: Realizarse&aacute; a comprobaci&oacute;n de PDF Xadow Attack durante a validaci&oacute;n das firmas previas e, en caso de detectarse, consultarse&aacute; ao usuario se se debe continuar coa operaci&oacute;n.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModifiedForm</code>:</li>
  <ul>
  	<li><code>true</code>: Non se realizar&aacute; a comprobaci&oacute;n de cambios nos formularios do documento nin PDF Xadow Attack durante a validaci&oacute;n das firmas previas.</li>
  	<li><code>false</code>: Realizarse&aacute; a comprobaci&oacute;n de cambios nos formularios do documento durante a validaci&oacute;n das firmas previas e, en caso de detectarse, darse&aacute; a firma por inv&aacute;lida.</li>
  	<li>Se omite: Realizarse&aacute; a comprobaci&oacute;n de cambios nos formularios do documento durante a validaci&oacute;n das firmas previas e, en caso de detectarse, consultarse&aacute; ao usuario se se debe continuar coa operaci&oacute;n.</li>
  </ul>
  </ul>
