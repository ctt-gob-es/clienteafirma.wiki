# Configuration properties of signature formats

## Signatures CAdES

The configuration properties supported by the CAdES signatures are listed below. Some of these options may have no effect in signing cases where they do not apply, such as in the case of counter-signatures.</p>

  <ul>>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>>
  	<li><code>explicit</code>:The resulting signature will not include&aacute; the signed data. If the parameter mode is not indicated, this behavior is automatically configured.</li>
  	<li><code>implicit</code>:The resulting signature will not include;the signed data. The resulting signature includes&aacute; internally a copy of the signed data. The use of this value could generate large size signatures. In cosignatures, this parameter is ignored; if the data was already contained in the original signature or if the data is not provided.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>>
  	<li>Identifier of the type of data signed.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>>
  	Textual description of the type of data signed.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>>
  	Identifier of the signature policy, needed to generate CAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	Base Chain 64 with the fingerprint of the signature policy. It is mandatory to indicate this parameter if of indic&oacute; also policyIdentifier, as it is also mandatory to give value to the parameter policyIdentifier HashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed; by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is calculated; by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-512 algorithm.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL accessible to the document (usually PDF) containing a textual description of the signature policy. This parameter is optional even if you want to generate CAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>SelectSignningCertificate</code>:</li>
  	<ul>>
  	<li><code>true</code>:Indicates that the signer's certificate should be included in the signature only.</li>
  	<li><code>false</code>:Indicates that the entire certification chain of the signing certificate should be included in the signature. Default value.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL accessible to the document (usually PDF) containing a textual description of the signature policy. This parameter is optional even if you want to generate CAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionCity</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the city in which the signature is made. The encoding must be UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionPostalCode</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the postal code where the signature is made. The encoding must be UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionCountry</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the page where the signature is made. The encoding must be UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerOnRoles</code>:</li>
  <ul>>
  	<li>Add fields to the signature with the charges attributed to the signer. The charges must be separated with the "|" car&aacute;cter (and this cannot be in the same text of ning&uacute;n charge).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>disentTypeIndications</code>:</li>
  <ul>>
  	<li>N&uacute;mer of ConflicttypeIndications to be declared. These are the reasons that are stated for the signature. The particular values are specified with both disclaimer TypeIndicationnIdentifier and disclaimer TypeIndicationnDescription, where ‘n’ goes from 0 to the value indicated in this property minus 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>>
  	<li><code>1</code>:Sets the nth (counting from zero) Disclaimer TypeIndications to be "Proof of Origin".</li>
  	<li><code>2</code>:Sets the nth (counting from zero) DiscTypeIndications to be "Reception test".</li>
  	<li><code>3</code>:Sets the n&uacute;mer n (counting from zero) Disclaimer to be "Proof of Delivery".</li>
  	<li><code>4</code>:Sets the nth(counting from zero) RangeTypeIndications to be "nth(counting from zero)".</li>
  	<li><code>5</code>:Sets the nth(counting from zero) RangeTypeIndications to be "Troubleshooting test".</li>
  	<li><code>6</code>: Sets the DiscTypeIndications (counting from zero) to "Creation test".</li>
	</ul>
  <li style="margin-top: 10pt"><code>discounttypeIndication<i><b>n</b></i>DiscounttypeQualifiers</code>:</li>
  <ul>>
  	<li>List of textual indicators separated by the car&aacute;cter '|' that are provided as additional qualifiers of the Engagement TypeIndication n&uacute;mer n (optional attribute). They are usually OID. The items in the list cannot contain the car&aacute;cter '|' (as this is used as a separator).</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>>
  	<li><code>true</code>:Include&aacute; the attribute ｟<X_2/>｠ CertificateV2 in the signature.</li>
  	<li><code>false</code> (or other value):	Include&aacute; the ｟<X_2/>｠ Certificate attribute in the signature.</li>
  	<li>Unspecified:	Sign Certificate if the signature uses a SHA1 signature algorithm and ｟<X_2/>｠ CertificateV2 for all other algorithms.</li>
	</ul>
  </ul>
  
  
## Signatures XAdES
  The configuration properties supported by the XAdES signatures are listed below. Some of these options may have no effect in signing cases where they do not apply, such as in the case of counter-signatures.</p>  
  <ul>>
  <li style="margin-top: 10pt"><code>insertEnvelopedFirmOnNodeByXPath</code>:</li>
  <ul>>
  	<li>Expresi&oacute;n XPath (v1) indicating the node under which the signature node is to be inserted in the case of an Enveloped signature. If the expression returns more than one node, only the first one is used. If the expression does not return nodes or stain; poorly constructed is thrown; an exception. This parameter only has effect on enveloped signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>>
  	<li><code>true</code>: Use an XMLDSig Manifest with the signature references instead of signing these references directly. It is ignored in the co-signature operation. This allows the destination check and fingerprints of the references to be optional.</li>
  	<li><code>false</code>: Generates the signatures normally, without Manifest (default behavior).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>>
  	<li>URI that refers to the data that is desired to be signed within a manifest signature. ‘n’ indicates the reference number of those to be signed, starting from ‘1’.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pre HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that fingerprints of the data referenced in the manifest were calculated by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>: Indicates that fingerprints of the data referenced in the manifest were calculated by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>: Indicates that fingerprints of the data referenced in the manifest were calculated by the SHA-284 algorithm.</li>
  	<li><code>SHA-512</code>: Indicates that fingerprints of the data referenced in the manifest were calculated by the SHA-512 algorithm.</li>
	</ul>
<li style="margin-top: 10pt"><code>md<i><b>n</b></i></code>:</li>
  <ul>>
  	<li>Base 64 with the fingerprint of the data associated with the reference ‘n’. The fingerprint algorithm ser&aacute; the one indicated in <code>pre HashAlgorithm</code></li>
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>>
  	<li>MIME-Type of the data associated with the reference ‘n’ in a manifest signature. If this parameter is not indicated, be used; the ‘application/octet-stream’ type.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>>
  	OID or URN of the signed datatype for the reference number ‘n’ in a manifest signature. This parameter is complementary (not exclusive) to the parameter <code>mimetype<i><b>n</b></i></code>.
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>>
  	Encoding the data associated with the unique reference ‘n’ into a manifest signature. Incorrect use of this parameter may result in the generation of a valid signature.</li>
  </ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyValue</code>:</li>
  	<ul>>
  	<li><code>true</code>: Includes the KeyValue node within XAdES KeyInfo (default behavior).</li>
  	<li><code>false</code>: Does not include the KeyValue node within XAdES KeyInfo.</li>
	</ul>
  <li style="margin-top: 10pt"><code>addKeyInfoKeyName</code>:</li>
  	<ul>>
  	<li><code>true</code>: Includes the KeyName node within XAdES KeyInfo.</li>
  	<li><code>false</code>: Does not include the KeyName node within XAdES KeyInfo (default behavior).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidXpathExtraTransformsOnEnveloped</code>:</li>
  	<ul>>
  	<li><code>true</code>: Avoids the inclusion of the XPATH2 transformation that is normally called out to enable cosignatures and that removes all signatures from the document to leave the content only. WARNING: The co-signature of a document in which at least one of the signatures does not include the XPATH transformation, leading to a signature document that will potentially be validated incorrectly by the signature validators. For this reason, the use of this parameter is permitted in the signature operation (not in the co-signature operation).
  	<li><code>false</code>: Includes XPATH2 transformation enables co-signatures by removing all signatures from the document to uniquely leave the content (default behavior).</li>
	</ul>
  <li style="margin-top: 10pt"><code>format</code>:</li>
  	<ul>>
  	<li><code>XAdES Enveloping</code>: Generates signatures in Enveloping format. This is the format that is used by default when none is indicated.</li>
  	<li><code>XAdES Enveloped</code>: Generate signatures in Enveloped format.</li>
  	<li><code>XAdES Detached</code>: Generates signatures in Internally Detached format.</li>
  	<li><code>XAdES Externally Detached</code>:Generates signatures in Externally Detached format.</li>
	</ul>
  <li style="margin-top: 10pt"><code>SelectSignningCertificate</code>:</li>
  	<ul>>
  	<li><code>true</code>: Indicates that the signer's certificate should be included in the signature only.</li>
  	<li><code>false</code>: Indicates that the entire certification chain of the signing certificate should be included in the signature. Default value.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>>
  	Identifier of the signature policy (usually a URL to the policy in processible XML format), needed to generate XAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	Base Chain 64 with the fingerprint of the signature policy. It is mandatory to indicate this parameter if of indic&oacute; also policyIdentifier, as it is also mandatory to give value to the parameter policyIdentifier HashAlgorithm.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed; by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is calculated; by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-512 algorithm.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL accessible to the document (usually PDF) containing a textual description of the signature policy. This parameter is optional even if you want to generate XAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>>
  	Textual description of the signature policy. In the event that an XML is signed, the encoding of the used text must conform to the signed XML. This parameter is optional even if you want to generate XAdES-EPES signatures.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerOnRoles</code>:</li>
  <ul>>
  	<li>Add fields to the signature with the charges attributed to the signer. The charges must be separated with the "|" car&aacute;cter (and this cannot be in the same text of ning&uacute;n charge). In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionCity</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the city in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionProvince</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the province in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>firmProductionPostalCode</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the postal code in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>firmProductionCountry</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the page where the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code> DigestMethod</code>:</li>
  	<ul>>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:Uses the SHA1 algorithm to calculate fingerprints of signed XML references.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:Uses the SHA-256 algorithm to calculate fingerprints of signed XML references.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:Uses the SHA-512 algorithm for calculating fingerprints of signed XML references. This is the default behavior.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>>
  	<li>MIME-Type of the data to be signed. If this parameter is not indicated, the system tries to self-detect the type, establishing the approximate parameter (which may not be the strictly correct one).
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>>
  	URI with the encoding of the data to be signed (see the documentation of the Object element of XMLDSig for further information). Improper use of this parameter may result in the generation of a valid signature. If pre-encoded data to be signed is provided in Base64 but is desired to be considered as its decoded form, this value must be set to http://www.w3.org/2000/09/xmldsig#base64 and the actual type specified in the mimeType parameter. For example, to sign a PNG image by having the signature refer to its direct binary form, the image directly encoded in Base64 can be provided with the encoding as http://www.w3.org/2000/09/xmldsig#base64 and the mimeType as image/png. The value should always be a URI.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>>
  	Encoding the output XML. If this value is not indicated, try to auto-detect from the input XML (if the data to be signed is an XML).</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>>
  	<li>OID or URN type OID with the identifier of the type of data signed. This parameter is complementary (not exclusive) to the parameter mimeType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>canonicalizationAlgorithm</code>:</li>
  	<ul>>
  	<li><code>http://www.w3.org/TR/2001/REC-xml-c14n-20010315</code>:XML is signed with inclusive XML 1.0 canonization (default value). </li>
  	<li><code>http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments</code>:XML is signed with inclusive XML 1.0 canonization with comments.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#</code>: The XML is signed with exclusive XML 1.0 canonization.</li>
  	<li><code>http://www.w3.org/2001/10/xml-exc-c14n#WithComments</code>: The XML is signed with exclusive XML 1.0 canonization with comments.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  	<ul>>
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:Definition URL of the XAdES namespace corresponding to versi&oacute;n 1.3.2 of XAdES. This is the default value.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:definition URL of the XAdES namespace corresponding to versi&oacute;n 1.4.1 of XAdES. If you set this parameter you may also need to set the parameter signedPropertiesTypeUrl to avoid inconsistencies in the versi&oacute;n of XAdES.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:URL of definici&oacute;n type of the signed properties (Signed Properties) of XAdES. This is the default value.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:URL of definici&oacute;n of the type of the signed properties (Signed Properties) of XAdES v1.3.2.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:definici&oacute URL of the type of the signed properties (Signed Properties) of XAdES v1.4.1. If this parameter is set, the parameter xadesNamespace may also need to be set to avoid inconsistencies in the versi&oacute of XAdES.</li>
	</ul>
  <li style="margin-top: 10pt"><code>｟<EX_3/>｠ StyleSheets</code>:</li>
  	<ul>>
  	<li><code>true</code>: If you sign an XML with stylesheets, ignore unsigned dej&aacute;ndolas.</li>
  	<li><code>false</code>: If you sign an XML with stylesheets, also sign the stylesheets (default value, refer to additional notes on stylesheet signing).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>>
  	<li><code>true</code>: Does not declare Base64 transformations even if they are needed.</li>
  	<li><code>false</code>: Declares Base64 transformations when the data to be signed in Base64 has been encoded internally (default value).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>>
  	<li><code>true</code>: Prevents additional graphical logos from being displayed to the user (such as for referencing style sheets linked to relative paths).
  	<li><code>false</code>: Allows additional graphic logos to be displayed to the user.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>>
  	<li>Number of transformations to apply to the signed content. The same number of xmlTransformnType parameters should be indicated later, replacing with a consecutive ordinal, starting at 0 (see additional notes on indication of additional transformations).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>: Indicates that the data that is provided for signing is already encoded in Base64 and this additional transformation must be declared so that it is decoded before signing. This Base64 transformation is in addition to the transformation needed to pass the data through the Autosignature signature methods.
  	<li><code>http://www.w3.org/TR/1999/REC-xpath-19991116</code>: Content must be processed by this XPATH transform before being signed. This is only applicable when signing XML content.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>: The content must be processed by this XPATH2 transformation before being signed. This is only applicable when signing XML content.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>>
  	Subtype of transformation n. Accepted values and their functionalities depend on the value indicated in xmlTransformnType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>>
  	Body of the transformation n. Accepted values and their functionalities depend on the values indicated in xmlTransformnType and xmlTransformnSubtype.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>>
  	<li>Node identifier (set by the "Id" attribute) to be signed within an XML.</li>
  </ul>	
<li style="margin-top: 10pt"><code>disentTypeIndications</code>:</li>
  <ul>>
  	<li>N&uacute;mer of ConflicttypeIndications to be declared. These are the reasons that are stated for the signature. The particular values are specified with both diskTypeIndicationnIdentifier and diskTypeIndicationnDescription, where ‘n’ goes from 0 to the minus 1 value indicated in this property.</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>>
  	<li><code>1</code>: Sets the n&uacute DiscTypeIndications; mer <i><b>n</b></i> (counting from zero) to be "Proof of origin".</li>
  	<li><code>2</code>:Sets the n&uacute;mer Disclaimer <i><b><n</b><i> (counting from zero) to be "Receptionist test".</li>
  	<li><code>3</code>:Sets the n&uacute;mer Disclaimer <i><b>n</b></i> (counting from zero) to be "Proof of Delivery".</li>
  	<li><code>4</code>:Sets the n&uacute DiscTypeIndications <i><b><n</b></i> (counting from zero) to be "Test of env&iacute;o".
  	<li><code>5</code>:Sets the n&uacute;mer <i><b>n</b></i> (counting from zero) to be "Approval test;n".</li>
  	<li><code>6</code>: Sets the DiscectonTypeIndications (number <i><b><n</b><i> (count from zero) to be "Creation test".
	</ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>>
  	<li> Sets the description of the JitTypeIndications n&uacute;mer <i><b>n</b></i>. This attribute is optional.</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Documentation References</code>:</li>
  <ul>>
  	<li>List of URLs separated by the car&aacute;cter '|' that are provided as documentary references of the Engagement TypeIndication n&uacute;mer <i><b>n</b></i> (optional attribute). The URLs in the list cannot contain the car&aacute;cter '|' (as this is used as a separator).</li>
  </ul>
  <li style="margin-top: 10pt"><code>discounttypeIndication<i><b>n</b></i>DiscounttypeQualifiers</code>:</li>
  <ul>>
  	<li>List of textual indicators separated by the car&aacute;cter '|' that are provided as additional qualifiers of the Engagement TypeIndication n&uacute;mer <i><b>n</b></i> (optional attribute). They are usually OID. The items in the list cannot contain the car&aacute;cter '|' (as this is used as a separator).</li>
  </ul>
  </ul>

## Signatures Invoice Electr&oacute;nica

The configuration properties supported by the electronic invoice signatures (Invoice E) are listed below.

  <ul>>
  <li style="margin-top: 10pt"><code>firmProductionCity</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the city in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionProvince</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the province in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>firmProductionPostalCode</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the postal code in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>firmProductionCountry</code>:</li>
  <ul>>
  	<li>Add to the signature a field with the page where the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>>
  	definition URL of the XAdES namespace (the use of this parameter may condition the XAdES version statement). If you set this parameter you may also need to set the parameter signedPropertiesTypeUrl to avoid inconsistencies in the versi&oacute;n of XAdES.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>>
  	<li>URL defining the type of the signed properties (Signed Properties) of XAdES. If this parameter is set, the parameter xadesNamespace may also need to be set to avoid inconsistencies in the XAdES version. If it is not set, the default value is used: http://uri.etsi.org/01903#SignedProperties.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signerOnRoles</code>:</li>
  	<ul>>
  	<li><code>issuer</code>:Declares that the signer is the issuer of the invoice. This is the default value.</li>
  	<li><code>receiver</code>:Declares that the signer is the recipient of the invoice.</li>
  	<li><code>third</code>:Declares that the signer is a third party with respect to the invoice.</li>
  	<li><code>supplier</code>:Declares that the signer is the issuer of the invoice.</li>
  	<li><code>customer</code>:Declares that the signer is the recipient of the invoice.</li>
  	<li><code>third party</code>:Declares that the signer is a third party with respect to the invoice.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>>
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>: Signature policy identifier 3.1. This is the default value.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:Fingerprint to configure signature policy 3.1. This is the default value.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed; by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is calculated; by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-512 algorithm.</li>
	</ul>
  </ul>

## Signatures PAdES

The configuration properties supported by the PAdES signatures are listed below.

  <ul>>  
  <li style="margin-top: 10pt"><code>SelectSignningCertificate</code>:</li>
  	<ul>>
  	<li><code>true</code>: Indicates that the signer's certificate should be included in the signature only.</li>
  	<li><code>false</code>: Indicates that the entire certification chain of the signing certificate should be included in the signature. Default value.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>>
  	<li><code>true</code>: Always create&aacute; a review when signing. Requires the document to comply with the specification PDF 1.7 (ISO 32000-1:2008)</li>
  	<li><code>false</code>: Do not create&aacute; check in the first signature and s&iacute; in the following.</li>
	</ul>
  <li style="margin-top: 10pt"><code>firmField</code>:</li>
  <ul>>
  	<li>Name of the pre-existing signature field in which to insert the signature.</li>
  </ul>
   <li style="margin-top: 10pt"><code>firmPages</code>:</li>
  <ul>>
  	<li>Indicates the pages where the signature should be visible.</li>
  	<li>Supports the following values:</li>
  	<ul>>
	  <li><code>all</code>: To indicate that the visible signature appears on all pages of the document, you must give this value. </li>
	  <li><code>append</code>: If the visible signature should appear on a new page, click on a blank page at the end of the document, it should be added; if this value is given.</li>
	  <li>p&aacute;gina or listing of p&aacute;gina: In this option it is allowed to select the page or range of pages where to appear; the signature
	  	Visible. If it is desired to indicate a page or several pages where to stamp the visible signature, it is possible to indicate page to page with a page. 
	  	separation of commas (<code>1,4,7</code>: Stamped on pages 1, 4 and 7) or indicating a range of pages through a guide 
	  	(<code>1-8</code>: Stamped on pages 1 through 8). As explained in the previous paragraph, the pages are allowed to be indicated. 
	  	with a negative value, where it will start; from the end (<code>1,-1</code>: It will be stamped; in the first and last page).</li>
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageLowerLeftX</code>:</li>
  <ul>>
  	Integer with the horizontal coordinate from the lower left corner of the page to the lower left corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageLowerLeftY</code>:</li>
  <ul>>
  	Integer with vertical coordinate from the lower left corner of the page to the lower left corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageUpperRightX</code>:</li>
  <ul>>
  	Integer with the horizontal coordinate from the lower left corner of the page to the upper right corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageUpperRightY</code>:</li>
  <ul>>
  	Integer with the vertical coordinate from the lower left corner of the page to the upper right corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>RubricImage</code>:</li>
  <ul>>
  	<li>File path with the JPEG image of the image to be displayed apply in the visible PDF signature. The Base 64 of the image can also be indicated directly.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2Text</code>:</li>
  <ul>>
  	<li>Text to display in the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontFamily</code>:</li>
  <ul>>
  	<li><code>0</code>: Visible signature text will be displayed; with Courier font. This is the default value.</li>
  	<li><code>1</code>: The visible signature text will be displayed; with Helv&eacute font;tica.</li>
  	<li><code>2</code>: Visible signature text will be shown&aacute; with Times Roman font.</li>
  	<li><code>3</code>: Visible signature text will be displayed; with Symbol font.</li>
  	<li><code>4</code>: Visible signature text will be shown&aacute; with ZapfDingBats font.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontSize</code>:</li>
  <ul>>
  	<li>Tama&ntilde;o of visible signature text font.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontStyle</code>:</li>
  <ul>>
  	<li><code>0</code>: Signature text visible without style. Default value.</li>
  	<li><code>1</code>: Signature text visible in bold.</li>
  	<li><code>2</code>: Signature text visible in italics.</li>
  	<li><code>4</code>: Signature text visible underlined.</li>
  	<li><code>8</code>: Visible signature text crossed out.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontColor</code>:</li>
  <ul>>
  	<li><code>black</code>: Signature text visible without style. Default value.</li>
  	<li><code>white</code>: The text of the visible signature is&aacute; white.</li>
  	<li><code>gray</code>: The text of the visible signature ser&aacute; gray.</li>
  	<li><code>lightGray</code>: The text of the visible signature ser&aacute; light gray.</li>
  	<li><code>darkGray</code>: The text of the visible signature ser&aacute; dark gray.</li>
  	<li><code>red</code>: The text of the visible signature ser&aacute; red.</li>
  	<li><code>pink</code>: The text of the visible signature ser&aacute; pink.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscatCertText</code>:</li>
  <ul>>
  	<li><code>true</code>: The user identifiers extracted from the CN or DN of the certificate and displayed in the visible signature PDF are obfuscated. The data of the minimum certificates are not obfuscated. This is the default value.</li>
  	<li><code>false</code>: Certificate information is not obfuscated.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>>
  	<li>Ofuscaci&oacute criteria of user identifiers in visible signatures PDF. It should show the following patr&oacute;n:</li>
		<ul><li><code>character;lengthDigits;positions;offset</code></li></ul>
	<li>In this patr&oacute;n:</li>
	<ul>>
	  <li><code>character</code>: It is the car&aacute;cter to use to obfuscate characters.</li>
	  <li><code>length Digits</code>: The minimum number of digits a text string must have to be considered to be obfuscated.</li>
	  <li><code>positions</code>: List of positions indicating qu&eacute; characters should be displayed. The listing is expressed with an event of <code>true/false</code> separated by commas (','), where <code>true</code> indicates that the car&aacute;cter should be displayed and <code>false</code> not.</li>
	  <li><code>offset</code>: Indicates whether the shift of positions of the m&aacute;scara is supported to show all the indicated characters (<code>true</code>) or whether this should be respected (<code>false</code>).
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>displaySignature</code>:</li>
  <ul>>
  	<li><code>default</code>: Perform&aacute; PDF visible signature if the parameters with the signature tab and the signature tab have been provided. This is the default value.</li>
  	<li><code>want</code>: The user must select the visible signature area. If you cancel the process:</li>
	<ul>>
	  If the profile also includes the visible signature parameters (posici&oacute;n and pagina), those parameters will be used and continued with the signature process.
	  If the request does not include the visible signature parameters, it is cancelled; the signature process.</li>
    </ul>
	<li><code>optional</code>: The user will be able to choose whether or not to include the visible signature area. If you cancel the process:</li>
	<ul>>
	  If the profile also includes the visible signature parameters (posici&oacute;n and pagina), those parameters will be used and continued with the signature process.
	  If the request does not include the visible signature parameters, it will be performed; a non-visible signature.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>displayAppearance</code>:</li>
  <ul>>
  	<li><code>default</code>: The default appearance for the visible PDF signature or, if the aspect parameters were provided, the configured appearance. This is the default value.</li>
  	<li><code>custom</code>: The user can choose the appearance of the visible signature. If you cancel the process, use&aacute; the default aspect.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmRotation</code>:</li>
  <ul>>
  	<li><code>0</code>: Does not rotate the signature field text. This is the default value.</li>
  	<li><code>90</code>: Rotate the signature field text 90 degrees clockwise. Any signature image settings will be ignored.</li>
  	<li><code>180</code>: Rotate the signature field text 180 degrees clockwise. Any signature image settings will be ignored.</li>
  	<li><code>270</code>: Rotate 270 degrees clockwise the signature field text. Any signature image settings will be ignored.</li>
  </ul>
  <li style="margin-top: 10pt"><code>Include questionMark</code>:</li>
  <ul>>
  	<li><code>true</code>: Allow the PDF reader to display next to the visible signature a mark indicating the result obtained by validating it. The appearance of this brand completely depends on the PDF reader used and it is this one that decides if it is displayed. For example, the mark might not be displayed when a background image is defined in the signature.</li>
  	<li><code>false</code>: Does not allow to display the mark with the result of the validation. This is the default value.</li>
  </ul>
  <li style="margin-top: 10pt"><code>image</code>:</li>
  <ul>>
  	<li>Path of the JPEG image file to insert into the document before signing it. The Base 64 of the image may also be indicated directly. This parameter can be used in the first signature of the document.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>>
  	<li>Page number of the PDF document in which to insert the image.</li>
  	<li><code>0</code>: Insert in all pages</li>
  	<li><code>-1</code>: Insert image in the last page.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>>
  	Integer with the horizontal coordinate from the lower left corner of the page to the lower left corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>>
  	Integer with the vertical coordinate from the lower left corner of the page to the lower left corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>>
  	Integer with the horizontal coordinate from the bottom left corner of the page to the top right corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>>
  	Integer with the vertical coordinate from the bottom left corner of the page to the top right corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>>
  	<li>File path with content a&ntilde;adir as attachment to PDF. The Database 64 of the data may also be indicated directly. Requires you to set attachFileName.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachFileName</code>:</li>
  <ul>>
  	<li>Name of the one to assign to the attached file.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attachDescription</code>:</li>
  <ul>>
  	<li>Description of the attached document.</li>
  </ul>
  <li style="margin-top: 10pt"><code>certificlevel</code>:</li>
  <ul>>
  	<li><code>0</code>: Uncertified signature. This will be a successful signature. It is the default value.</li>
  	<li><code>1</code>: Certified author signature. After this type of certified signature, no subsequent change in the document is allowed (you cannot add signatures, or fill out forms).</li>
  	<li><code>2</code>: Certified author signature for forms. After this type of certified signature, s&oacute;lo the filling of the form fields is allowed (you cannot add signatures).</li>
  	<li><code>3</code>: Certified firm com&uacute;n. After this type of certified signature, it is allowed to fill in the form fields and create approval signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>compressPdf</code>:</li>
  <ul>>
  	<li><code>true</code>: Compresses the signed PDF to take less size; or It applies if it is a PDF v4 or higher. This is the default value.</li>
  	<li><code>false</code>: Never compress the signed PDF.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>>
  	<li><code>2</code>: The versi&oacute;n of the output PDF is declared to be 1.2.</li>
  	<li><code>3</code>: The versi&oacute;n of the output PDF is declared to be 1.3.</li>
  	<li><code>4</code>: The versi&oacute;n of the output PDF is declared to be 1.4.</li>
  	<li><code>5</code>: The versi&oacute;n of the output PDF is declared to be 1.5.</li>
  	<li><code>6</code>: The versi&oacute;n of the output PDF is declared to be 1.6.</li>
  	<li><code>7</code>: The versi&oacute;n of the output PDF is declared to be 1.7.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmSubFilter</code>:</li>
  <ul>>
  	<li>Subfilter declared. By default the one of the b&aacute;sicas signatures (adbe.pkcs7.detached) is used. The string "ETSI.CAdES.detached" can be used to create BES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>>
  	<li>Raz&oacute;n for which the signature is made.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmProductionCity</code>:</li>
  <ul>>
  	<li>City in which the signature is made.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerContact</code>:</li>
  <ul>>
  	<li>Contact information of the signer.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerOnRoles</code>:</li>
  <ul>>
  	<li>List of roles declared by the signer (separated by "|").</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>>
  	Identifier of the signature policy (usually a URL to the policy in processible XML format), needed to generate XAdES-EPES signatures.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	<li>Text Base 64 with fingerprint of signature policy. It is mandatory to indicate this parameter if the value indicated in policyIdentifier is not universally accessible. If this parameter is given value, it is also mandatory to give value to the parameter policyIdentifier HashAlgorithm.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed; by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is calculated; by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>:Indicates that the fingerprint indicated in the policyIdentifier Hash parameter is computed by the SHA-512 algorithm.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL to the document containing a textual description of the signature policy.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>>
  	<li>PDF Opening Agreement. Signing encrypted PDF documents with certificates or AES-256 algorithm is not supported.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>>
  	<li><code>true</code>: Does not interrupt the signing process by requesting user interaction.</li>
  	<li><code>false</code>: Shows logos to the user if he requires his authorization or additional data to sign. This is the default value.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowFirmPdfs</code>:</li>
  <ul>>
  	<li><code>true</code>: Allows signing of certified PDF documents. The result could invalidate previous signatures of the PDF.</li>
  	<li><code>false</code>: Creates an error when signing certified PDF documents.</li>
  	<li>Omitted: In case of detecting that the input PDF document is certified, the user will be warned that the signature could invalidate previous signatures and be allowed to; choose whether to sign or cancel the operation.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowFirmPdfs</code>:</li>
  <ul>>
  	<li><code>true</code>: Allows signing of certified PDF documents. The result could invalidate previous signatures of the PDF.</li>
  	<li><code>false</code>: Creates an error when signing certified PDF documents.</li>
  	<li>Omitted: In case of detecting that the input PDF document is certified, the user will be warned that the signature could invalidate previous signatures and be allowed to; choose whether to sign or cancel the operation.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowCo｟<X_2/>｠ Unregistered Signatures</code>:</li>
  <ul>>
  	<li><code>true</code>: Allows you to sign PDF documents with previously unregistered signatures.</li>
  	<li><code>false</code>: Does not allow signing PDF documents with previously unregistered signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>｟<X_2/>｠ CertificateV2</code>:</li>
  <ul>>
  	<li><code>true</code>: The attribute Certificate V2 is used in signatures.</li>
  	<li><code>false</code>: The attribute of the signing is used.</li>
  	<li>Omitted: We use the attribute ｟<X_2/>｠ CertificateV1 in the signatures SHA1withRSA and SHA1withCertificate V2 in the rest.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReservedSize</code>:</li>
  <ul>>
  	<li>Tama&ntilde;o m&aacute;maximum in bytes of the signature to be incorporated into the PDF. By default, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>｟<X_2/>｠ CertificateV2</code>:</li>
  <ul>>
  	<li><code>true</code>: The attribute Certificate V2 is used in signatures.</li>
  	<li><code>false</code>: The attribute of the signing is used.</li>
  	<li>Omitted: We use the attribute ｟<X_2/>｠ CertificateV1 in the signatures SHA1withRSA and SHA1withCertificate V2 in the rest.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>>
  	<li><code>true</code>: Not performed; PDF Shadow Attack check during validation of previous signatures.</li>
  	<li><code>false</code>: It will be performed; the PDF Shadow Attack check during the validation of the previous signatures and, if detected, it will be given; the signature is invalid.</li>
  	<li>Omitted: The PDF Shadow Attack check will be carried out during the validation of the previous signatures and, if detected, the user will be consulted if the operation is to be continued.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModified Form</code>:</li>
  <ul>>
  	<li><code>true</code>: Not performed; check for changes in the document forms nor PDF Shadow Attack during validation of previous signatures.</li>
  	<li><code>false</code>: It will be performed; the check of changes in the forms of the document during the validation of the previous signatures and, if detected, it will be given; the signature by inv&aacute;lido.</li>
  	<li>Omitted: The verification of changes in the forms of the document will be carried out during the validation of the previous signatures and, if detected, the user will be consulted if the operation is to be continued.</li>
  </ul>
  </ul>
