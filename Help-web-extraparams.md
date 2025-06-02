# Propiedades de configuración de los formatos de firma

## Firmas CAdES

  <p>A continuación se listan las propiedades de configuración admitidas por las firmas CAdES. Algunas de estas opciones pueden no tener efecto en casos de firma en las que no apliquen, como en el caso de las contrafirmas.</p>  
  <ul>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>
  	<li><code>explicit</code>:	La firma resultante no incluirá los datos firmados. Si no se indica el parámetro mode se configura automáticamente este comportamiento.</li>
  	<li><code>implicit</code>:	La firma resultante no incluirá los datos firmados. La firma resultante incluirá internamente una copia de los datos firmados. El uso de este valor podría generar firmas de gran tamaño. En las cofirmas, este parámetro se ignorará si los datos ya estaban contenidos en la firma original o si no se proporcionan los datos.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>Identificador del tipo de dato firmado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>
  	<li>Descripción textual del tipo de datos firmado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la política de firma, necesario para generar firmas CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64 con la huella digital de la política de firma. Es obligatorio indicar este parámetro si de indicó también policyIdentifier, al igual que es obligatorio también dar valor al parámetro policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accesible hacia el documento (normalmente PDF) que contiene una descripción textual de la política de firma. Este parámetro es opcional incluso si se desea generar firmas CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>:	Indica que debe incluirse en la firma únicamente el certificado del firmante.</li>
  	<li><code>false</code>:	Indica que debe incluirse en la firma toda la cadena de certificación del certificado firmante. Valor por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accesible hacia el documento (normalmente PDF) que contiene una descripción textual de la política de firma. Este parámetro es opcional incluso si se desea generar firmas CAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con la ciudad en la que se realiza la firma. La codificación debe ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con el código postal en donde se realiza la firma. La codificación debe ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con el país en la que se realiza la firma. La codificación debe ser UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega a la firma campos con los cargos atribuidos al firmante. Deben separarse los cargos con el carácter "|" (y este no puede estar en el propio texto de ningún cargo).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>Número de CommitmentTypeIndications que se van a declarar. Estos son los motivos que se declaran para la firma. Los valores concretos se especifican con commitmentTypeIndicationnIdentifier y commitmentTypeIndicationnDescription, donde ‘n’ va desde 0 hasta el valor indicado en esta propiedad menos 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Establece que el CommitmentTypeIndications número n (contando desde cero) es "Prueba de origen".</li>
  	<li><code>2</code>:	Establece que el CommitmentTypeIndications número n (contando desde cero) es "Prueba de recepción".</li>
  	<li><code>3</code>:	Establece que el CommitmentTypeIndications número n (contando desde cero) es "Prueba de entrega".</li>
  	<li><code>4</code>:	Establece que el CommitmentTypeIndications número n (contando desde cero) es "Prueba de envío".</li>
  	<li><code>5</code>:	Establece que el CommitmentTypeIndications número n (contando desde cero) es "Prueba de aprobación".</li>
  	<li><code>6</code>:	Establece que el CommitmentTypeIndications número n (contando desde cero) es "Prueba de creación".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Lista de indicadores textuales separados por el carácter '|' que se aportan como calificadores adicionales del CommitmentTypeIndication número n (atributo opcional). Normalmente son OID. Los elementos de la lista no pueden contener el carácter '|' (ya que este se usa como separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>true</code>:	Se incluirá el atributo SigningCertificateV2 en la firma.</li>
  	<li><code>false</code> (U otro valor):	Se incluirá el atributo SigningCertificate en la firma.</li>
  	<li>Sin especificar:	Se incluirá SigningCertificate si la firma utiliza un algoritmo de firma SHA1 y SigningCertificateV2 para el resto de algoritmos.</li>
	</ul>
  </ul>
  
  
## Firmas XAdES
  <p>A continuación se listan las propiedades de configuración admitidas por las firmas XAdES. Algunas de estas opciones pueden no tener efecto en casos de firma en las que no apliquen, como en el caso de las contrafirmas.</p>  
  <ul>
  <li style="margin-top: 10pt"><code>insertEnvelopedSignatureOnNodeByXPath</code>:</li>
  <ul>
  	<li>Expresión XPath (v1) que indica el nodo bajo el cual debe insertarse el nodo de firma en el caso de una firma Enveloped. Si la expresión devuelve más de un nodo, se usa solo el primero. Si la expresión no devuelve nodos o está mal construida se lanzará una excepción. Este parámetro solo tiene efecto en firmas Enveloped.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>
  	<li><code>true</code>: Usa un Manifest de XMLDSig con las referencias de firma en vez de firmar directamente estas referencias. Se ignora en la operación de cofirma. Esto permite que sea opcional la comprobación del destino y huellas digitales de las referencias.</li>
  	<li><code>false</code>: Genera las firmas normalmente, sin Manifest (comportamiento por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>
  	<li>URI que referencia a los datos que se desean firma dentro de una firma manifest. ‘n’ indica el número de referencia de entre las que se quieren firmar, empezando en ‘1’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>precalculatedHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>: Indica que las huellas digitales de los datos referenciados en el manifest se calcularon mediante el algoritmo SHA1.</li>
  	<li><code>SHA-256</code>: Indica que las huellas digitales de los datos referenciados en el manifest se calcularon mediante el algoritmo SHA-256.</li>
  	<li><code>SHA-384</code>: Indica que las huellas digitales de los datos referenciados en el manifest se calcularon mediante el algoritmo SHA-284.</li>
  	<li><code>SHA-512</code>: Indica que las huellas digitales de los datos referenciados en el manifest se calcularon mediante el algoritmo SHA-512.</li>
	</ul>
<li style="margin-top: 10pt"><code>md<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Base 64 con la huella digital de los datos asociados a la referencia ‘n’. El algoritmo de huella será el indicado en <code>precalculatedHashAlgorithm</code></li>
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>
  	<li>MIME-Type de los datos asociados a la referencia ‘n’ en una firma manifest. Si no se indica este parámetro, se utilizará el tipo ‘application/octet-stream’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>
  	<li>OID o URN del tipo de dato firmado para la referencia número ‘n’ en una firma manifest. Este parámetro es complementario (que no excluyente) al parámetro <code>mimetype<i><b>n</b></i></code>.</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>
  	<li>Codificación de los datos asociados a la referencia número ‘n’ en una firma manifest. Un uso incorrecto de este parámetro puede provocar la generación de una firma inválida.</li>
  </ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyValue</code>:</li>
  	<ul>
  	<li><code>true</code>: Incluye el nodo KeyValue dentro de KeyInfo de XAdES (comportamiento por defecto).</li>
  	<li><code>false</code>: No incluye el nodo KeyValue dentro de KeyInfo de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyName</code>:</li>
  	<ul>
  	<li><code>true</code>: Incluye el nodo KeyName dentro de KeyInfo de XAdES.</li>
  	<li><code>false</code>: No incluye el nodo KeyName dentro de KeyInfo de XAdES (comportamiento por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidXpathExtraTransformsOnEnveloped</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita la inclusión de la transformación XPATH2 que normalmente se añade para posibilitar las cofirmas y que elimina todas las firmas del documento para dejar únicamente el contenido. ADVERTENCIA: La cofirma de un documento en el que al menos una de las firmas no incluye la transformación XPATH, dará lugar a un documento de firma que potencialmente será validado incorrectamente por los validadores de firma. Por este motivo, sólo se permite el uso de este parámetro en la operación de firma (no en la de cofirma).</li>
  	<li><code>false</code>: Incluye la transformación XPATH2 posibilita las cofirmas eliminando todas las firmas del documento para dejar únicamente el contenido (comportamiento por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>format</code>:</li>
  	<ul>
  	<li><code>XAdES Enveloping</code>: Genera firmas en formato Enveloping. Este es el formato que se utiliza por defecto cuando no se indica ninguno.</li>
  	<li><code>XAdES Enveloped</code>: Genera firmas en formato Enveloped.</li>
  	<li><code>XAdES Detached</code>: Genera firmas en formato Internally Detached.</li>
  	<li><code>XAdES Externally Detached</code>:Genera firmas en formato Externally Detached.</li>
	</ul>
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que debe incluirse en la firma únicamente el certificado del firmante.</li>
  	<li><code>false</code>: Indica que debe incluirse en la firma toda la cadena de certificación del certificado firmante. Valor por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la política de firma (normalmente una URL hacia la política en formato XML procesable), necesario para generar firmas XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Cadena Base 64 con la huella digital de la política de firma. Es obligatorio indicar este parámetro si de indicó también policyIdentifier, al igual que es obligatorio también dar valor al parámetro policyIdentifierHashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL accesible hacia el documento (normalmente PDF) que contiene una descripción textual de la política de firma. Este parámetro es opcional incluso si se desea generar firmas XAdES-EPES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>
  	<li>Descripción textual de la política de firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado. Este parámetro es opcional incluso si se desea generar firmas XAdES-EPES.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Agrega a la firma campos con los cargos atribuidos al firmante. Deben separarse los cargos con el carácter "|" (y este no puede estar en el propio texto de ningún cargo). En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con la ciudad en la que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con la provincia en la que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con el código postal en el que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con el país en el que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>referencesDigestMethod</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:	Usa el algoritmo SHA1 para el cálculo de las huellas digitales de las referencias XML firmadas.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:	Usa el algoritmo SHA-256 para el cálculo de las huellas digitales de las referencias XML firmadas.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:	Usa el algoritmo SHA-512 para el cálculo de las huellas digitales de las referencias XML firmadas. Este es el comportamiento por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>
  	<li>MIME-Type de los datos a firmar. Si no se indica este parámetro el sistema intenta auto-detectar el tipo, estableciendo el más aproximado (que puede no ser el estrictamente correcto).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>
  	<li>URI con la codificación de los datos a firmar (ver la  documentación del elemento Object de XMLDSig para más información). Un uso incorrecto de este parámetro puede provocar la generación de una firma inválida. Si se proporcionan datos a firmar previamente codificados en Base64 pero se desea sean considerados como su forma descodificada, debe establecerse este valor a http://www.w3.org/2000/09/xmldsig#base64 y especificarse el tipo real en el parámetro mimeType. Por ejemplo, para firmar una imagen PNG haciendo que la firma se refiera a su forma binaria directa, puede proporcionarse la imagen directamente codificada en Base64 indicando el encoding como http://www.w3.org/2000/09/xmldsig#base64 y el mimeType como image/png. El valor debe ser siempre una URI.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>
  	<li>Codificación del XML de salida. Si no se indica este valor se intenta auto-detectar a partir del XML de entrada (si los datos a firmar son un XML).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>
  	<li>OID o URN de tipo OID con el identificador del tipo de dato firmado. Este parámetro es complementario (que no excluyente) al parámetro mimeType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>canonicalizationAlgorithm</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/TR/2001/REC-xml-c14n-20010315</code>:	Se firma el XML con canonizado XML 1.0 inclusivo (valor por defecto). </li>
  	<li><code>http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments</code>:	Se firma el XML con canonizado XML 1.0  inclusivo con comentarios.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#</code>: Se firma el XML con canonizado XML 1.0 exclusivo.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#WithComments</code>: Se firma el XML con canonizado XML 1.0 exclusivo con comentarios.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:	URL de definición del espacio de nombres de XAdES correspondiente a la versión 1.3.2 de XAdES. Este es el valor por defecto.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:	URL de definición del espacio de nombres de XAdES correspondiente a la versión 1.4.1 de XAdES. Si se establece este parámetro es posible que se necesite establecer también el parámetro signedPropertiesTypeUrl para evitar incoherencias en la versión de XAdES.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:	URL de definición del tipo de las propiedades firmadas (Signed Properties) de XAdES. Este es el valor por defecto.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:	URL de definición del tipo de las propiedades firmadas (Signed Properties) de XAdES v1.3.2.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:	URL de definición del tipo de las propiedades firmadas (Signed Properties) de XAdES v1.4.1. Si se establece este parámetro es posible que se necesite establecer también el parámetro xadesNamespace para evitar incoherencias en la versión de XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>ignoreStyleSheets</code>:</li>
  	<ul>
  	<li><code>true</code>: Si se firma un XML con hojas de estilo, ignora éstas dejándolas sin firmar.</li>
  	<li><code>false</code>: Si se firma un XML con hojas de estilo, firma también las hojas de estilo (valor por defecto, consultar notas adicionales sobre firma de hojas de estilo).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>
  	<li><code>true</code>: No declara transformaciones Base64 incluso si son necesarias.</li>
  	<li><code>false</code>: Declara las transformaciones Base64 cuando se han codificado internamente los datos a firmar en Base64 (valor por defecto).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>
  	<li><code>true</code>: Evita que se muestren diálogos gráficos adicionales al usuario (como por ejemplo, para la dereferenciación de hojas de estilo enlazadas con rutas relativas).</li>
  	<li><code>false</code>: Permite que se muestren diálogos gráficos adicionales al usuario.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>
  	<li>Número de transformaciones a aplicar al contenido firmado. Debe indicarse posteriormente igual número de parámetros xmlTransformnType, sustituyendo n por un ordinal consecutivo, comenzando en 0 (ver notas adicionales sobre indicación de transformaciones adicionales).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>:	Indica que los datos que se proporcionan para firmar ya están codificados en Base64 y se debe declarar esta transformación adicional para que se decodifiquen antes de firmarlos. Esta transformación Base64 es adicional a la transformación necesaria para pasar los datos a través de los métodos de firma de Autofirma.</li>
  	<li><code>http://www.w3.org/TR/1999/REC-xpath-19991116</code>:	El contenido se debe procesar mediante esta transformación XPATH antes de ser firmado. únicamente es aplicable cuando se firma contenido XML.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:	El contenido se debe procesar mediante esta transformación XPATH2 antes de ser firmado. únicamente es aplicable cuando se firma contenido XML.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>
  	<li>Subtipo de la transformación n. Los valores aceptados y sus funcionalidades dependen del valor indicado en xmlTransformnType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>
  	<li>Cuerpo de la transformación n. Los valores aceptados y sus funcionalidades dependen del valores indicados en xmlTransformnType y en xmlTransformnSubtype.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>
  	<li>Identificador del nodo (establecido mediante el atributo "Id") que se desea firmar dentro de un XML.</li>
  </ul>	
<li style="margin-top: 10pt"><code>commitmentTypeIndications</code>:</li>
  <ul>
  	<li>Número de CommitmentTypeIndications que se van a declarar. Estos son los motivos que se declaran para la firma. Los valores concretos se especifican con commitmentTypeIndicationnIdentifier y commitmentTypeIndicationnDescription, donde ‘n’ va desde 0 hasta el valor menos 1 indicado en esta propiedad.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>
  	<li><code>1</code>:	Establece que el CommitmentTypeIndications número <i><b>n</b></i> (contando desde cero) es "Prueba de origen".</li>
  	<li><code>2</code>:	Establece que el CommitmentTypeIndications número <i><b>n</b></i> (contando desde cero) es "Prueba de recepción".</li>
  	<li><code>3</code>:	Establece que el CommitmentTypeIndications número <i><b>n</b></i> (contando desde cero) es "Prueba de entrega".</li>
  	<li><code>4</code>:	Establece que el CommitmentTypeIndications número <i><b>n</b></i> (contando desde cero) es "Prueba de envío".</li>
  	<li><code>5</code>:	Establece que el CommitmentTypeIndications número <i><b>n</b></i> (contando desde cero) es "Prueba de aprobación".</li>
  	<li><code>6</code>:	Establece que el CommitmentTypeIndications número <i><b>n</b></i> (contando desde cero) es "Prueba de creación".</li>
	</ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>
  	<li>Establece la descripción del CommitmentTypeIndications número <i><b>n</b></i>. Este atributo es opcional.</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>DocumentationReferences</code>:</li>
  <ul>
  	<li>Lista de URL separadas por el carácter '|' que se aportan como referencias documentales del CommitmentTypeIndication número <i><b>n</b></i> (atributo opcional). Las URL de la lista no pueden contener el carácter '|' (ya que este se usa como separador).</li>
  </ul>
  <li style="margin-top: 10pt"><code>commitmentTypeIndication<i><b>n</b></i>CommitmentTypeQualifiers</code>:</li>
  <ul>
  	<li>Lista de indicadores textuales separados por el carácter '|' que se aportan como calificadores adicionales del CommitmentTypeIndication número <i><b>n</b></i> (atributo opcional). Normalmente son OID. Los elementos de la lista no pueden contener el carácter '|' (ya que este se usa como separador).</li>
  </ul>
  </ul>

## Firmas Factura Electrónica

  <p>A continuación se listan las propiedades de configuración admitidas por las firmas de factura electrónica (FacturaE).</p>  
  <ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con la ciudad en la que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionProvince</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con la provincia en la que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionPostalCode</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con el código postal en el que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signatureProductionCountry</code>:</li>
  <ul>
  	<li>Agrega a la firma un campo con el país en el que se realiza la firma. En el caso de que se firme un XML, la codificación del texto usado debe adecuarse al XML firmado.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>
  	<li>URL de definición del espacio de nombres de XAdES (el uso de este parámetro puede condicionar la declaración de versión de XAdES). Si se establece este parámetro es posible que se necesite establecer también el parámetro signedPropertiesTypeUrl para evitar incoherencias en la versión de XAdES.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>
  	<li>URL de definición del tipo de las propiedades firmadas (Signed Properties) de XAdES. Si se establece este parámetro es posible que se necesite establecer también el parámetro xadesNamespace para evitar incoherencias en la versión de XAdES. Si no se establece se usa el valor por defecto: http://uri.etsi.org/01903#SignedProperties.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  	<ul>
  	<li><code>emisor</code>:	Declara que el firmante es el emisor de la factura. Este es el valor por defecto.</li>
  	<li><code>receptor</code>:	Declara que el firmante es el receptor de la factura.</li>
  	<li><code>tercero</code>:	Declara que el firmante es un tercero con respecto a la factura.</li>
  	<li><code>supplier</code>:	Declara que el firmante es el emisor de la factura.</li>
  	<li><code>customer</code>:	Declara que el firmante es el receptor de la factura.</li>
  	<li><code>third party</code>:	Declara que el firmante es un tercero con respecto a la factura.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>:	Identificador de la política de firma 3.1. Este es el valor por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:	Huella digital para configurar la política de firma 3.1. Este es el valor por defecto.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-512.</li>
	</ul>
  </ul>

## Firmas PAdES

  <p>A continuación se listan las propiedades de configuración admitidas por las firmas PAdES.</p>
  <ul>  
  <li style="margin-top: 10pt"><code>includeOnlySignningCertificate</code>:</li>
  	<ul>
  	<li><code>true</code>: Indica que debe incluirse en la firma únicamente el certificado del firmante.</li>
  	<li><code>false</code>: Indica que debe incluirse en la firma toda la cadena de certificación del certificado firmante. Valor por defecto.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>
  	<li><code>true</code>: Siempre creará una revisión al firmar. Requiere que el documento cumpla la especificación PDF 1.7 (ISO 32000-1:2008)</li>
  	<li><code>false</code>: No creará revisión en la primera firma y sí en las siguientes.</li>
	</ul>
  <li style="margin-top: 10pt"><code>signatureField</code>:</li>
  <ul>
  	<li>Nombre del campo de firma preexistente en el que insertar la firma.</li>
  </ul>
   <li style="margin-top: 10pt"><code>signaturePages</code>:</li>
  <ul>
  	<li>Indica las páginas en las que debe aparecer visible la firma.</li>
  	<li>Admite los siguientes valores:</li>
  	<ul>
	  <li><code>all</code>: Para indicar que la firma visible aparezca en todas las páginas del documento, se le deberá de dar este valor. </li>
	  <li><code>append</code>: Si la firma visible debe de aparecer en una nueva página en blanco añadida al final del documento, se le deberá de dar este valor.</li>
	  <li>Página o listado de páginas: En esta opción se permite seleccionar la página o rango de páginas donde aparecerá la firma
	  	visible. Si se desea indicar una página o varias páginas donde estampar la firma visible, es posible indicando página a página con una 
	  	separación de comas (<code>1,4,7</code>: Se estampa en las páginas 1, 4 y 7) o indicando un rango de páginas a través de un guión 
	  	(<code>1-8</code>: Se estampa en las páginas desde la 1 hasta la 8). Tal y como se explica en el párrafo anterior, se permite indicar las páginas 
	  	con un valor negativo, donde se comenzará desde el final (<code>1,-1</code>: Se estampará en la primera y última página).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Número entero con la coordenada horizontal desde la esquina inferior izquierda de la página a la esquina inferior izquierda  del campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Número entero con la coordenada vertical desde la esquina inferior izquierda de la página a la esquina inferior izquierda  del campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Número entero con la coordenada horizontal desde la esquina inferior izquierda de la página a la esquina superior derecha  del campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signaturePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Número entero con la coordenada vertical desde la esquina inferior izquierda de la página a la esquina superior derecha  del campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRubricImage</code>:</li>
  <ul>
  	<li>Ruta del fichero con la imagen JPEG de la imagen a mostrar aplicar en la firma visible PDF. También puede indicarse directamente el Base 64 de la imagen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2Text</code>:</li>
  <ul>
  	<li>Texto que mostrar en el campo de firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontFamily</code>:</li>
  <ul>
  	<li><code>0</code>: El texto de la firma visible se mostrará con fuente Courier. Este es el valor por defecto.</li>
  	<li><code>1</code>: El texto de la firma visible se mostrará con fuente Helvética.</li>
  	<li><code>2</code>: El texto de la firma visible se mostrará con fuente Times Roman.</li>
  	<li><code>3</code>: El texto de la firma visible se mostrará con fuente Symbol.</li>
  	<li><code>4</code>: El texto de la firma visible se mostrará con fuente ZapfDingBats.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontSize</code>:</li>
  <ul>
  	<li>Tamaño de fuente del texto de la firma visible.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontStyle</code>:</li>
  <ul>
  	<li><code>0</code>: Texto de la firma visible sin estilo. Valor por defecto.</li>
  	<li><code>1</code>: Texto de la firma visible en negrita.</li>
  	<li><code>2</code>: Texto de la firma visible en cursiva.</li>
  	<li><code>4</code>: Texto de la firma visible subrayado.</li>
  	<li><code>8</code>: Texto de la firma visible tachado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontColor</code>:</li>
  <ul>
  	<li><code>black</code>: Texto de la firma visible sin estilo. Valor por defecto.</li>
  	<li><code>white</code>: El texto de la firma visible será de color blanco.</li>
  	<li><code>gray</code>: El texto de la firma visible será de color gris.</li>
  	<li><code>lightGray</code>: El texto de la firma visible será de color gris claro.</li>
  	<li><code>darkGray</code>: El texto de la firma visible será de color gris oscuro.</li>
  	<li><code>red</code>: El texto de la firma visible será de color rojo.</li>
  	<li><code>pink</code>: El texto de la firma visible será de color rosa.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscateCertText</code>:</li>
  <ul>
  	<li><code>true</code>: Se ofuscan los identificadores de usuario extraidos del CN o DN del certificado y mostrados en la firma visible PDF. No se ofuscan los datos de los certificados de seudónimo. Este es el valor por defecto.</li>
  	<li><code>false</code>: No se ofusca la información de los certificados.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>
  	<li>Criterios de ofuscación de los identificadores de usuario en las firmas visibles PDF. Debe mostrar el siguiente patrón:</li>
		<ul><li><code>caracter;longitudDigitos;posiciones;desplazamiento</code></li></ul>
	<li>En este patrón:</li>
	<ul>
	  <li><code>caracter</code>: Es el carácter que usar para ofuscar caracteres.</li>
	  <li><code>longitudDigitos</code>: Número mínimo de dígitos que debe tener una cadena de texto para que se considere que debe ofuscarse.</li>
	  <li><code>posiciones</code>: Listado de posiciones que indica qué caracteres deben mostrarse. El listado se expresa con una sucesión de <code>true/false</code> separados por comas (','), en donde <code>true</code> indica que el carácter debe mostrarse y <code>false</code> que no.</li>
	  <li><code>desplazamiento</code>: Indica si se admite el desplazamiento de posiciones de la máscara para mostrar todos los caracteres indicados (<code>true</code>) o si esta debe respetarse (<code>false</code>).</li>
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleSignature</code>:</li>
  <ul>
  	<li><code>default</code>: Se realizará firma visible PDF si se han proporcionado los parámetros con el área y la página de firma. Este es el valor por defecto.</li>
  	<li><code>want</code>: El usuario debe seleccionar el área de firma visible. En caso de cancelar el proceso:</li>
	<ul>
	  <li>Si la petición también incluye los parámetros de área de firma visible (posición y página), se usarán dichos parámetros y se continuará con el proceso de firma.</li>
	  <li>Si la petición no incluye los parámetros de área de firma visible, se cancelará el proceso de firma.</li>
    </ul>
	<li><code>optional</code>: El usuario podrá elegir si desea incluir o no el área de firma visible. En caso de cancelar el proceso:</li>
	<ul>
	  <li>Si la petición también incluye los parámetros de área de firma visible (posición y página), se usarán dichos parámetros y se continuará con el proceso de firma.</li>
	  <li>Si la petición no incluye los parámetros de área de firma visible, se realizará una firma no visible.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>visibleAppearance</code>:</li>
  <ul>
  	<li><code>default</code>: Se aplicará el aspecto por defecto para la firma visible PDF o, si se proporcionaron los parámetros de aspecto, el aspecto configurado. Este es el valor por defecto.</li>
  	<li><code>custom</code>: El usuario puede elegir el aspecto de la firma visible. En caso de cancelar el proceso, se usará el aspecto por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureRotation</code>:</li>
  <ul>
  	<li><code>0</code>: No rota el texto del campo de firma. Este es el valor por defecto.</li>
  	<li><code>90</code>: Rota 90 grados en sentido horario el texto del campo de firma. Se ignorará cualquier configuración de imagen de firma.</li>
  	<li><code>180</code>: Rota 180 grados en sentido horario el texto del campo de firma. Se ignorará cualquier configuración de imagen de firma.</li>
  	<li><code>270</code>: Rota 270 grados en sentido horario el texto del campo de firma. Se ignorará cualquier configuración de imagen de firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>includeQuestionMark</code>:</li>
  <ul>
  	<li><code>true</code>: Permitirse al lector de PDF mostrar junto a la firma visible una marca que índique el resultado obtenido al validarla. La apariencia de esta marca depende completamente del lector de PDF utilizado y es este el que decide si se muestra. Por ejemplo, la marca podría no mostrarse cuando se definiese una imagen de fondo en la firma.</li>
  	<li><code>false</code>: No permite mostrar la marca con el resultado de la validación. Este es el valor por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>image</code>:</li>
  <ul>
  	<li>Ruta del fichero de imagen JPEG que insertar en el documento antes de firmarlo. También puede indicarse directamente el Base 64 de la imagen. Este parámetro sólo se puede utilizar en la primera firma del documento.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>
  	<li>Número de la página del documento PDF en la que insertar la imagen.</li>
  	<li><code>0</code>: Insertar en todas las páginas</li>
  	<li><code>-1</code>: Insertar imagen en la última página.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>
  	<li>Número entero con la coordenada horizontal desde la esquina inferior izquierda de la página a la esquina inferior izquierda de la imagen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>
  	<li>Número entero con la coordenada vertical desde la esquina inferior izquierda de la página a la esquina inferior izquierda de la imagen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>
  	<li>Número entero con la coordenada horizontal desde la esquina inferior izquierda de la página a la esquina superior derecha de la imagen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>
  	<li>Número entero con la coordenada vertical desde la esquina inferior izquierda de la página a la esquina superior derecha de la imagen.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>
  	<li>Ruta del fichero con el contenido a añadir como adjunto al PDF. También puede indicarse directamente el Base 64 de los datos. Requiere establecer attachFileName.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>
  	<li>Nombre del que asignar al fichero adjunto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>
  	<li>Descripción del documento adjunto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificationLevel</code>:</li>
  <ul>
  	<li><code>0</code>: Firma sin certificar. Esta sería una firma de aprobación. Es el valor por defecto.</li>
  	<li><code>1</code>: Firma certificada de autor. Tras este tipo de firma certificada, no se permite ningún cambio posterior en el documento (no se pueden agregar firmas, ni rellenar formularios).</li>
  	<li><code>2</code>: Firma certificada de autor para formularios. Tras este tipo de firma certificada, sólo se permite el relleno de los campos de formulario (no se pueden agregar firmas).</li>
  	<li><code>3</code>: Firma certificada común. Tras este tipo de firma certificada, sólo se permite el relleno de los campos de formulario y la creación de firmas de aprobación.</li>
  </ul>
  <li style="margin-top: 10pt"><code>compressPdf</code>:</li>
  <ul>
  	<li><code>true</code>: Comprime el PDF firmado para que ocupe menos tamaño. Sólo se aplica si se trata de un PDF v4 o superior. Este es el valor por defecto.</li>
  	<li><code>false</code>: Nunca se comprime el PDF firmado.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>
  	<li><code>2</code>: Se declara que la versión del PDF de salida es 1.2.</li>
  	<li><code>3</code>: Se declara que la versión del PDF de salida es 1.3.</li>
  	<li><code>4</code>: Se declara que la versión del PDF de salida es 1.4.</li>
  	<li><code>5</code>: Se declara que la versión del PDF de salida es 1.5.</li>
  	<li><code>6</code>: Se declara que la versión del PDF de salida es 1.6.</li>
  	<li><code>7</code>: Se declara que la versión del PDF de salida es 1.7.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureSubFilter</code>:</li>
  <ul>
  	<li>Subfiltro declarado. Por defecto se utiliza el de las firmas básicas (adbe.pkcs7.detached). Puede usarse la cadena "ETSI.CAdES.detached" para crear firmas BES.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>
  	<li>Razón por la que se realiza la firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signatureProductionCity</code>:</li>
  <ul>
  	<li>Ciudad en la que se realiza la firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerContact</code>:</li>
  <ul>
  	<li>Información de contacto del firmante.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerClaimedRoles</code>:</li>
  <ul>
  	<li>Listado de roles declarados por el firmante (separados por "|").</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>
  	<li>Identificador de la política de firma (normalmente una URL hacia la política en formato XML procesable), necesario para generar firmas XAdES-EPES.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifierHash</code>:</li>
  <ul>
  	<li>Texto Base 64 con la huella digital de la política de firma. Es obligatorio indicar este parámetro si el valor indicado en policyIdentifier no es universalmente accesible. Si se da valor a este parámetro es obligatorio también dar valor al parámetro policyIdentifierHashAlgorithm.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifierHashAlgorithm</code>:</li>
  	<ul>
  	<li><code>SHA1</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA1.</li>
  	<li><code>SHA-256</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-256.</li>
  	<li><code>SHA-384</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-384.</li>
  	<li><code>SHA-512</code>:	Indica que la huella digital indicada en el parámetro policyIdentifierHash se calculó mediante el algoritmo SHA-512.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>
  	<li>URL hacia el documento que contiene una descripción textual de la política de firma.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>
  	<li>Contraseña de apertura del PDF. No se soporta la firma de documentos PDF cifrados con certificados o algoritmo AES-256.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>
  	<li><code>true</code>: No interrumpe el proceso de firma solicitando interacción del usuario.</li>
  	<li><code>false</code>: Muestra diálogos al usuario si requiere de su autorización o algún dato adicional para firmar. Este es el valor por defecto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permite la firma de documentos PDF certificados. El resultado podría invalidar firmas anteriores del PDF.</li>
  	<li><code>false</code>: Produce un error al firmar documentos PDF certificados.</li>
  	<li>Se omite: En caso de detectar que el documento PDF de entrada está certificado, se advertirá al usuario de que la firma podría invalidar firmas anteriores y se le permitirá elegir si firmar o cancelar la operación.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowSigningCertifiedPdfs</code>:</li>
  <ul>
  	<li><code>true</code>: Permite la firma de documentos PDF certificados. El resultado podría invalidar firmas anteriores del PDF.</li>
  	<li><code>false</code>: Produce un error al firmar documentos PDF certificados.</li>
  	<li>Se omite: En caso de detectar que el documento PDF de entrada está certificado, se advertirá al usuario de que la firma podría invalidar firmas anteriores y se le permitirá elegir si firmar o cancelar la operación.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowCosigningUnregisteredSignatures</code>:</li>
  <ul>
  	<li><code>true</code>: Permite firmar documentos PDF con firmas previas no registradas.</li>
  	<li><code>false</code>: No permite firmar documentos PDF con firmas previas no registradas.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: Se utiliza el atributo signingCertificateV2 en las firmas.</li>
  	<li><code>false</code>: Se utiliza el atributo signingCertificateV1 en las firmas.</li>
  	<li>Se omite: Se utiliza el atributo signingCertificateV1 en las firmas SHA1withRSA y signingCertificateV2 en el resto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReservedSize</code>:</li>
  <ul>
  	<li>Tamaño máximo en bytes de la firma que se incorporará al PDF. Por defecto, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signingCertificateV2</code>:</li>
  <ul>
  	<li><code>true</code>: Se utiliza el atributo signingCertificateV2 en las firmas.</li>
  	<li><code>false</code>: Se utiliza el atributo signingCertificateV1 en las firmas.</li>
  	<li>Se omite: Se utiliza el atributo signingCertificateV1 en las firmas SHA1withRSA y signingCertificateV2 en el resto.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>
  	<li><code>true</code>: No se realizará la comprobación de PDF Shadow Attack durante la validación de las firmas previas.</li>
  	<li><code>false</code>: Se realizará la comprobación de PDF Shadow Attack durante la validación de las firmas previas y, en caso de detectarse, se dará la firma por inválida.</li>
  	<li>Se omite: Se realizará la comprobación de PDF Shadow Attack durante la validación de las firmas previas y, en caso de detectarse, se consultará al usuario si se debe continuar con la operación.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModifiedForm</code>:</li>
  <ul>
  	<li><code>true</code>: No se realizará la comprobación de cambios en los formularios del documento ni PDF Shadow Attack durante la validación de las firmas previas.</li>
  	<li><code>false</code>: Se realizará la comprobación de cambios en los formularios del documento durante la validación de las firmas previas y, en caso de detectarse, se dará la firma por inválida.</li>
  	<li>Se omite: Se realizará la comprobación de cambios en los formularios del documento durante la validación de las firmas previas y, en caso de detectarse, se consultará al usuario si se debe continuar con la operación.</li>
  </ul>
  </ul>
