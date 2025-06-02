# Configuration properties of signature formats

## Signatures CAdES

  <p>The configuration properties supported by CAdES signatures are listed below. Some of these options may have no effect in signing cases where they do not apply, such as in the case of counter-signatures.</p>  
  <ul>>
  <li style="margin-top: 15pt"><code>mode</code>:</li>
  	<ul>>
  	<li><code>explicit</code>:The resulting signature will not include the signed data. If the mode parameter is not specified, this behavior is automatically configured.</li>
  	<li><code>implicit</code>:The resulting signature will not include the signed data. The resulting signature will internally include a copy of the signed data. Using this value could generate large signatures. In cosignatures, this parameter will be ignored if the data was already contained in the original signature or if the data is not provided.</li>
	</ul>
  <li style="margin-top: 10pt"><code>contentTypeOid</code>:</li>
  <ul>>
  	<li>Identifier of the type of data signed.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentDescription</code>:</li>
  <ul>>
  	<li>Textual description of the type of data signed.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>>
  	<li>Signature policy identifier, needed to generate CAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	<li>Base Chain 64 with signature policy fingerprint. It is mandatory to indicate this parameter if policyIdentifier was also indicated, as it is also mandatory to give value to the policyIdentifier HashAlgorithm parameter.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-512 algorithm.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL accessible to the document (usually PDF) that contains a textual description of the signing policy. This parameter is optional even if you want to generate CAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>SelectSignningCertificate</code>:</li>
  	<ul>>
  	<li><code>true</code>:Indicates that only the signer's certificate should be included in the signature.</li>
  	<li><code>false</code>:Indicates that the entire certification chain of the signing certificate should be included in the signature. Default value.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL accessible to the document (usually PDF) that contains a textual description of the signing policy. This parameter is optional even if you want to generate CAdES-EPES signatures.</li>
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
  	<li>Add a field to the signature with the country in which the signature is made. The encoding must be UTF-8.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signerOnRoles</code>:</li>
  <ul>>
  	<li>Add fields to the signature with the charges attributed to the signer. The charges should be separated with the "|" character (and this cannot be in the text itself of any charge).</li>
  </ul>		
  <li style="margin-top: 10pt"><code>disentTypeIndications</code>:</li>
  <ul>>
  	<li>Number of RelationshipTypeIndications to be declared. These are the reasons that are stated for the signature. The particular values are specified with both disclaimer TypeIndicationnIdentifier and disclaimer TypeIndicationnDescription, where ‘n’ goes from 0 to the value indicated in this property minus 1.</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>>
  	<li><code>1</code>:Sets the number n (counting from zero) Disclaimer to be "Proof of Origin".</li>
  	<li><code>2</code>:Sets the number n (counting from zero) Disclaimer to "Receipt test".</li>
  	<li><code>3</code>:States that the number n (counting from zero) is "Proof of Delivery".</li>
  	<li><code>4</code>:Sets the n-number (counting from zero) PresenceTypeIndications to be "Test Submission".</li>
  	<li><code>5</code>:States that the number n (counting from zero) is "Approval test".</li>
  	<li><code>6</code>:Sets the number n (counting from zero) Disclaimer to be "Creation test".</li>
	</ul>
  <li style="margin-top: 10pt"><code>discounttypeIndication<i><b>n</b></i>DiscounttypeQualifiers</code>:</li>
  <ul>>
  	<li>List of textual indicators separated by the '|' character that are provided as additional qualifiers of the ExperienceTypeIndication number n (optional attribute). They are usually OID. The items in the list cannot contain the '|' character (as this is used as a separator).</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>>
  	<li><code>true</code>:The ｟<X_2/>｠ CertificateV2 attribute will be included in the signature.</li>
  	<li><code>false</code> (or other value):	The ｟<X_2/>｠ Certificate attribute will be included in the signature.</li>
  	<li>Unspecified:	The signature will be included if the signature uses a SHA1 signature algorithm and if the signature uses a SHA1 signature algorithm and if the signature uses a SHA1 signature algorithm.
	</ul>
  </ul>
  
  
## Signatures XAdES
  <p>The configuration properties supported by the XAdES signatures are listed below. Some of these options may have no effect in signing cases where they do not apply, such as in the case of counter-signatures.</p>  
  <ul>>
  <li style="margin-top: 10pt"><code>insertEnvelopedFirmOnNodeByXPath</code>:</li>
  <ul>>
  	<li>XPath expression (v1) indicating the node under which the signature node is to be inserted in the case of an Enveloped signature. If the expression returns more than one node, only the first one is used. If the expression does not return nodes or is poorly constructed, an exception will be thrown. This parameter only has effect on Enveloped signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>useManifest</code>:</li>
  	<ul>>
  	<li><code>true</code>: Use an XMLDSig Manifest with the signature references instead of signing these references directly. It is ignored in the co-signing operation. This allows the destination check and fingerprints of the references to be optional.</li>
  	<li><code>false</code>: Generates the signatures normally, without Manifest (default behavior).</li>
	</ul>
  <li style="margin-top: 10pt"><code>uri<i><b>n</b></i></code>:</li>
  <ul>>
  	<li>URI that refers to the data that is desired to be signed within a manifest signature. ‘n’ indicates the reference number of those to be signed, starting with ‘1’.</li>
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
  	<li>Base 64 with the fingerprint of the data associated with the reference ‘n’. The fingerprint algorithm will be the one indicated in <code>HashAlgorithm</code></li>
  </ul>

  <li style="margin-top: 10pt"><code>mimetype<i><b>n</b></i></code>:</li>
  <ul>>
  	<li>MIME-Type of the data associated with the reference ‘n’ in a manifest signature. If this parameter is not indicated, the ‘application/octet-stream’ type will be used.</li>
  </ul>
  <li style="margin-top: 10pt"><code>contentTypeOid<i><b>n</b></i></code>:</li>
  <ul>>
  	<li>OID or URN of the signed datatype for reference number ‘n’ in a manifest signature. This parameter is complementary (not exclusive) to the parameter <code>mimetype<i><b>n</b></i></code>.</li>
  </ul>
  <li style="margin-top: 10pt"><code>encoding<i><b>n</b></i></code>:</li>
  <ul>>
  	Encoding the data associated with reference number ‘n’ in a manifest signature. Incorrect use of this parameter may result in the generation of an invalid signature.</li>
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
  	<li><code>true</code>: Avoids the inclusion of the XPATH2 transformation that is usually added to enable cosignatures and that removes all signatures from the document to leave only the content. WARNING: Co-signing a document in which at least one of the signatures does not include the XPATH transformation will result in a signature document that will potentially be incorrectly validated by the signature validators. For this reason, only the use of this parameter is allowed in the signing operation (not the co-signing operation).</li>
  	<li><code>false</code>: Includes XPATH2 transformation enables co-signatures by removing all signatures from the document to leave only the content (default behavior).</li>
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
  	<li><code>true</code>: Indicates that only the signer's certificate should be included in the signature.</li>
  	<li><code>false</code>: Indicates that the entire certification chain of the signing certificate should be included in the signature. Default value.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyIdentifier</code>:</li>
  <ul>>
  	<li>Signature policy identifier (usually a URL to the policy in processible XML format), needed to generate XAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	<li>Base Chain 64 with signature policy fingerprint. It is mandatory to indicate this parameter if policyIdentifier was also indicated, as it is also mandatory to give value to the policyIdentifier HashAlgorithm parameter.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-512 algorithm.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL accessible to the document (usually PDF) that contains a textual description of the signing policy. This parameter is optional even if you want to generate XAdES-EPES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyDescription</code>:</li>
  <ul>>
  	<li>Textual description of the signature policy. In the event that an XML is signed, the encoding of the used text must conform to the signed XML. This parameter is optional even if you want to generate XAdES-EPES signatures.</li>
  </ul>		
  <li style="margin-top: 10pt"><code>signerOnRoles</code>:</li>
  <ul>>
  	<li>Add fields to the signature with the charges attributed to the signer. The charges must be separated with the "|" character (and this cannot be in the text itself of any charge). In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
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
  	<li>Add a field to the signature with the country in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code> DigestMethod</code>:</li>
  	<ul>>
  	<li><code>http://www.w3.org/2000/09/xmldsig#sha1</code>:Uses the SHA1 algorithm to compute fingerprints of signed XML references.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha256</code>:Uses the SHA-256 algorithm to compute fingerprints of signed XML references.</li>
  	<li><code>http://www.w3.org/2001/04/xmlenc#sha512</code>:Uses the SHA-512 algorithm to compute fingerprints of signed XML references. This is the default behavior.</li>
	</ul>
  <li style="margin-top: 10pt"><code>mimeType</code>:</li>
  <ul>>
  	<li>MIME-Type of the data to be signed. If this parameter is not indicated, the system tries to self-detect the type, setting the closest one (which may not be the strictly correct one).</li>
  </ul>	
  <li style="margin-top: 10pt"><code>encoding</code>:</li>
  <ul>>
  	<li>URI with the encoding of the data to be signed (see the documentation of the Object element of XMLDSig for more information). An incorrect use of this parameter can lead to the generation of an invalid signature. If previously encoded data to be signed is provided in Base64 but is desired to be considered as its decoded form, this value must be set to http://www.w3.org/2000/09/xmldsig#base64 and the actual type specified in the mimeType parameter. For example, to sign a PNG image by having the signature refer to its direct binary form, the image directly encoded in Base64 can be provided with the encoding as http://www.w3.org/2000/09/xmldsig#base64 and the mimeType as image/png. The value should always be a URI.</li>
  </ul>
  <li style="margin-top: 10pt"><code>outputXmlEncoding</code>:</li>
  <ul>>
  	<li>Encoding the output XML. If this value is not indicated, try to auto-detect from the input XML (if the data to be signed is an XML).</li>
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
  	<li><code>http://uri.etsi.org/01903/v1.3.2#</code>:XAdES namespace definition URL corresponding to XAdES version 1.3.2. This is the default value.</li>
  	<li><code>http://uri.etsi.org/01903/v1.4.1#</code>:XAdES namespace definition URL corresponding to XAdES version 1.4.1. If you set this parameter you may also need to set the signedPropertiesTypeUrl parameter to avoid inconsistencies in the XAdES version.</li>
	</ul>
 <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  	<ul>>
  	<li><code>http://uri.etsi.org/01903#SignedProperties</code>:Signed Properties type definition URL of XAdES. This is the default value.</li>
  	<li><code>http://uri.etsi.org/01903/1.3.2#SignedProperties</code>:Signed Properties type definition URL of XAdES v1.3.2.</li>
  	<li><code>http://uri.etsi.org/01903/1.4.1#SignedProperties</code>:Signed Properties type definition URL of XAdES v1.4.1. If this parameter is set, the xadesNamespace parameter may also need to be set to avoid inconsistencies in the XAdES version.</li>
	</ul>
  <li style="margin-top: 10pt"><code>｟<EX_3/>｠ StyleSheets</code>:</li>
  	<ul>>
  	<li><code>true</code>: If you sign an XML with stylesheets, ignore them by leaving them unsigned.</li>
  	<li><code>false</code>: If you sign an XML with stylesheets, also sign the stylesheets (default value, refer to additional notes on stylesheets signing).</li>
	</ul>
  <li style="margin-top: 10pt"><code>avoidBase64Transforms</code>:</li>
  	<ul>>
  	<li><code>true</code>: Does not declare Base64 transformations even if they are needed.</li>
  	<li><code>false</code>: Declares Base64 transformations when the data to be signed in Base64 has been encoded internally (default value).</li>
	</ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  	<ul>>
  	<li><code>true</code>: Prevents additional graphical dialogs from being displayed to the user (such as for referencing style sheets linked to relative paths).
  	<li><code>false</code>: Allows additional graphical dialogs to be displayed to the user.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransforms</code>:</li>
  <ul>>
  	<li>Number of transformations to apply to signed content. The same number of xmlTransformnType parameters should be indicated later, replacing n with a consecutive ordinal, starting with 0 (see additional notes on indication of additional transformations).</li>
  </ul>
 <li style="margin-top: 10pt"><code>xmlTransformnType</code>:</li>
  	<ul>>
  	<li><code>http://www.w3.org/2000/09/xmldsig#base64</code>: Indicates that the data provided for signing is already encoded in Base64 and this additional transformation must be declared so that it is decoded before signing. This Base64 transformation is in addition to the transformation needed to pass the data through the AutoSign signature methods.</li>
  	<li><code>http://www.w3.org/TR/1999/REC-xpath-19991116</code>:Content must be processed by this XPATH transformation before being signed. only applies when signing XML content.</li>
  	<li><code>http://www.w3.org/2002/06/xmldsig-filter2</code>:Content must be processed by this XPATH2 transformation before being signed. only applies when signing XML content.</li>
	</ul>
  <li style="margin-top: 10pt"><code>xmlTransformnSubtype</code>:</li>
  <ul>>
  	<li>Transformation subtype n. Accepted values and their functionalities depend on the value indicated in xmlTransformnType.</li>
  </ul>
  <li style="margin-top: 10pt"><code>xmlTransformnBody</code>:</li>
  <ul>>
  	<li>Body of transformation n. Accepted values and their functionalities depend on the values indicated in xmlTransformnType and xmlTransformnSubtype.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>nodeToSign</code>:</li>
  <ul>>
  	<li>Node identifier (set by the "Id" attribute) to be signed within an XML.</li>
  </ul>	
<li style="margin-top: 10pt"><code>disentTypeIndications</code>:</li>
  <ul>>
  	<li>Number of RelationshipTypeIndications to be declared. These are the reasons that are stated for the signature. The particular values are specified with both diskTypeIndicationnIdentifier and diskTypeIndicationnDescription, where ‘n’ goes from 0 to the minus 1 value indicated in this property.</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Identifier</code>:</li>
  	<ul>>
  	<li><code>1</code>:Sets the number <i><b><n</b></i> (counting from zero) to be "Proof of origin".</li>
  	<li><code>2</code>:Sets the number <i><b><n</b></i> (counting from zero) to "Proof of receipt".</li>
  	<li><code>3</code>:Sets the number <i><b><n</b></i> (counting from zero) to "Proof of Delivery".</li>
  	<li><code>4</code>:Sets the number <i><b><n</b></i> (counting from zero) to "Sending test".</li>
  	<li><code>5</code>:States that the number <i><b>n</b></i> (counting from zero) is "Approval test".</li>
  	<li><code>6</code>:Sets the number <i><b><n</b></i> (counting from zero) to the number <i><b><n</b><i> (counting from zero) to be "Creation test".
	</ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Description</code>:</li>
  <ul>>
  	<li>Sets the description of the number <i><b>n</b></i> RangeTypeIndications. This attribute is optional.</li>
  </ul>
  <li style="margin-top: 10pt"><code>discTypeIndication<i><b>n</b></i>Documentation References</code>:</li>
  <ul>>
  	<li>List of URLs separated by the '|' character that are provided as documentary references of the RelationshipTypeIndication number <i><b>n</b></i> (optional attribute). The URLs in the list cannot contain the '|' character (as this is used as a separator).</li>
  </ul>
  <li style="margin-top: 10pt"><code>discounttypeIndication<i><b>n</b></i>DiscounttypeQualifiers</code>:</li>
  <ul>>
  	<li>List of textual indicators separated by the '|' character that are provided as additional qualifiers of the RelationshipTypeIndication number <i><b>n</b></i> (optional attribute). They are usually OID. The items in the list cannot contain the '|' character (as this is used as a separator).</li>
  </ul>
  </ul>

## Signatures Electronic Invoice

  <p>The configuration properties supported by electronic invoice signatures (Invoice E) are listed below.</p>  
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
  	<li>Add a field to the signature with the country in which the signature is made. In the event that an XML is signed, the encoding of the used text must conform to the signed XML.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>xadesNamespace</code>:</li>
  <ul>>
  	<li>XAdES namespace definition URL (the use of this parameter may condition the XAdES version statement). If you set this parameter you may also need to set the signedPropertiesTypeUrl parameter to avoid inconsistencies in the XAdES version.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>signedPropertiesTypeUrl</code>:</li>
  <ul>>
  	<li>URL definition of the type of the signed properties (Signed Properties) of XAdES. If you set this parameter, you may also need to set the xadesNamespace parameter to avoid inconsistencies in the XAdES version. If it is not set, the default value is used: http://uri.etsi.org/01903#SignedProperties.</li>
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
  	<li><code>http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf</code>:Signature policy identifier 3.1. This is the default value.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	<li><code>Ohixl6upD6av8N7pEvDABhEL6hM=</code>:Fingerprint to configure signing policy 3.1. This is the default value.</li>
  </ul>	
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-512 algorithm.</li>
	</ul>
  </ul>

## Signatures PAdES

The configuration properties supported by the PAdES signatures are listed below.</p>

  <ul>>  
  <li style="margin-top: 10pt"><code>SelectSignningCertificate</code>:</li>
  	<ul>>
  	<li><code>true</code>: Indicates that only the signer's certificate should be included in the signature.</li>
  	<li><code>false</code>: Indicates that the entire certification chain of the signing certificate should be included in the signature. Default value.</li>
	</ul>
  <li style="margin-top: 10pt"><code>alwaysCreateRevision</code>:</li>
  	<ul>>
  	<li><code>true</code>: You will always create a revision when signing. Requires the document to meet the PDF 1.7 specification (ISO 32000-1:2008)</li>
  	<li><code>false</code>: It will not create revision in the first signature and yes in the following ones.</li>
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
	  <li><code>append</code>: If the visible signature should appear on a new blank page added at the end of the document, it should be given this value.</li>
	  <li>Page or page listing: This option allows you to select the page or range of pages where the signature will appear
	  	Visible. If you want to indicate a page or several pages where you can print the visible signature, it is possible to indicate page by page with one 
	  	comma separation (<code>1,4,7</code>: Stamped on pages 1, 4 and 7) or indicating a range of pages through a hyphen 
	  	(<code>1-8</code>: Stamped on pages from 1 to 8). As explained in the previous paragraph, it is allowed to indicate the pages 
	  	with a negative value, where it will start from the end (<code>1,-1</code>: It will be printed on the first and last page).
  	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageLowerLeftX</code>:</li>
  <ul>>
  	Integer with the horizontal coordinate from the bottom left corner of the page to the bottom left corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageLowerLeftY</code>:</li>
  <ul>>
  	Integer with the vertical coordinate from the bottom left corner of the page to the bottom left corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageUpperRightX</code>:</li>
  <ul>>
  	<li>Integer with horizontal coordinate from the bottom left corner of the page to the top right corner of the visible signature field.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmPositionOnPageUpperRightY</code>:</li>
  <ul>>
  	Integer with the vertical coordinate from the bottom left corner of the page to the top right corner of the visible signature field.</li>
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
  	<li><code>0</code>: Visible signature text will be displayed with Courier font. This is the default value.</li>
  	<li><code>1</code>: Visible signature text will be displayed with Helvetic font.</li>
  	<li><code>2</code>: Visible signature text will be displayed with Times Roman font.</li>
  	<li><code>3</code>: Visible signature text will be displayed with Symbol font.</li>
  	<li><code>4</code>: Visible signature text will be displayed with ZapfDingBats font.</li>
  </ul>
  <li style="margin-top: 10pt"><code>layer2FontSize</code>:</li>
  <ul>>
  	<li>Visible signature text font size.</li>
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
  	<li><code>white</code>: The visible signature text will be white.</li>
  	<li><code>gray</code>: The visible signature text will be gray.</li>
  	<li><code>lightGray</code>: The visible signature text will be light gray.</li>
  	<li><code>darkGray</code>: The visible signature text will be dark gray.</li>
  	<li><code>red</code>: The visible signature text will be red.</li>
  	<li><code>pink</code>: The visible signature text will be pink.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscatCertText</code>:</li>
  <ul>>
  	<li><code>true</code>: The user identifiers extracted from the CN or DN of the certificate and displayed in the visible signature PDF are obfuscated. The data of the pseudonym certificates is not obfuscated. This is the default value.</li>
  	<li><code>false</code>: Certificate information is not obfuscated.</li>
  </ul>
  <li style="margin-top: 10pt"><code>obfuscationMask</code>:</li>
  <ul>>
  	<li>Obfuscation criteria of user identifiers in visible signatures PDF. It should show the following pattern:</li>
		<ul><li><code>character;lengthDigits;positions;offset</code></li></ul>
	<li>In this pattern:</li>
	<ul>>
	  <li><code>character</code>: Is the character to use to obfuscate characters.</li>
	  <li><code>length Digits</code>: Minimum number of digits a text string must have to be considered to be obfuscated.</li>
	  <li><code>positions</code>: List of positions indicating which characters should be displayed. The listing is expressed as a string of <code>true/false</code> separated by commas (','), where <code>true</code> indicates that the character should be displayed and <code>false</code> that it does not.</li>
	  <li><code>offset</code>: Indicates whether the offset of mask positions is supported to show all the characters indicated (<code>true</code>) or whether this should be respected (<code>false</code>).
	</ul>
  </ul>
  <li style="margin-top: 10pt"><code>displaySignature</code>:</li>
  <ul>>
  	<li><code>default</code>: Visible PDF signature will be performed if parameters have been provided with the signature area and page. This is the default value.</li>
  	<li><code>want</code>: The user must select the visible signature area. If you cancel the process:</li>
	<ul>>
	  If the request also includes the visible signature area parameters (position and page), those parameters will be used and the signature process will continue.
	  <li>If the request does not include visible signature area parameters, the signing process will be canceled.</li>
    </ul>
	<li><code>optional</code>: The user will be able to choose whether or not to include the visible signature area. If you cancel the process:</li>
	<ul>>
	  If the request also includes the visible signature area parameters (position and page), those parameters will be used and the signature process will continue.
	  If the request does not include the visible signature area parameters, a non-visible signature will be performed.</li>
    </ul>
  </ul>
  <li style="margin-top: 10pt"><code>displayAppearance</code>:</li>
  <ul>>
  	<li><code>default</code>: The default appearance will be applied for the visible PDF signature or, if the appearance parameters were provided, the configured appearance. This is the default value.</li>
  	<li><code>custom</code>: The user can choose the appearance of the visible signature. If you cancel the process, the default appearance will be used.</li>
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
  	<li>Path of the JPEG image file to insert into the document before signing it. The Base 64 of the image can also be indicated directly. This parameter can only be used in the first signature of the document.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePage</code>:</li>
  <ul>>
  	<li>PDF document page number on which to insert the image.</li>
  	<li><code>0</code>: Insert into all pages</li>
  	<li><code>-1</code>: Insert image on last page.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftX</code>:</li>
  <ul>>
  	Integer with the horizontal coordinate from the bottom left corner of the page to the bottom left corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageLowerLeftY</code>:</li>
  <ul>>
  	Integer with the vertical coordinate from the bottom left corner of the page to the bottom left corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightX</code>:</li>
  <ul>>
  	<li>Integer with horizontal coordinate from the bottom left corner of the page to the top right corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>imagePositionOnPageUpperRightY</code>:</li>
  <ul>>
  	<li>Integer with vertical coordinate from the bottom left corner of the page to the top right corner of the image.</li>
  </ul>
  <li style="margin-top: 10pt"><code>attach</code>:</li>
  <ul>>
  	<li>Path of the file with the content to be added as an attachment to the PDF. The Database 64 of the data may also be indicated directly. Requires you to set attachFileName.</li>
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
  	<li><code>0</code>: Uncertified signature. This would be an approval signature. It is the default value.</li>
  	<li><code>1</code>: Certified author signature. After this type of certified signature, no subsequent changes to the document are allowed (you cannot add signatures, or fill out forms).</li>
  	<li><code>2</code>: Certified author signature for forms. After this type of certified signature, only the filling of the form fields is allowed (signatures cannot be added).</li>
  	<li><code>3</code>: Common certified signature. After this type of certified signature, only the filling of the form fields and the creation of approval signatures are allowed.</li>
  </ul>
  <li style="margin-top: 10pt"><code>compressPdf</code>:</li>
  <ul>>
  	<li><code>true</code>: Compresses the signed PDF to take up less size. It only applies if it is a PDF v4 or higher. This is the default value.</li>
  	<li><code>false</code>: Never compress the signed PDF.</li>
  </ul>
  <li style="margin-top: 10pt"><code>pdfVersion</code>:</li>
  <ul>>
  	<li><code>2</code>: The output PDF version is declared to be 1.2.</li>
  	<li><code>3</code>: The output PDF version is declared to be 1.3.</li>
  	<li><code>4</code>: The output PDF version is declared to be 1.4.</li>
  	<li><code>5</code>: The output PDF version is declared to be 1.5.</li>
  	<li><code>6</code>: The output PDF version is declared to be 1.6.</li>
  	<li><code>7</code>: The output PDF version is declared to be 1.7.</li>
  </ul>
  <li style="margin-top: 10pt"><code>firmSubFilter</code>:</li>
  <ul>>
  	<li>Subfilter declared. By default, the basic signatures (adbe.pkcs7.detached) are used. The string "ETSI.CAdES.detached" can be used to create BES signatures.</li>
  </ul>
  <li style="margin-top: 10pt"><code>signReason</code>:</li>
  <ul>>
  	<li>Reason why the signature is made.</li>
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
  	<li>Signature policy identifier (usually a URL to the policy in processible XML format), needed to generate XAdES-EPES signatures.</li>
  </ul>  
  <li style="margin-top: 10pt"><code>policyIdentifier Hash</code>:</li>
  <ul>>
  	<li>Text Base 64 with signature policy fingerprint. It is mandatory to indicate this parameter if the value indicated in policyIdentifier is not universally accessible. If this parameter is given value it is also mandatory to give value to the policyIdentifier HashAlgorithm parameter.</li>
  </ul>
  <li style="margin-top: 10pt"><code>policyIdentifier HashAlgorithm</code>:</li>
  	<ul>>
  	<li><code>SHA1</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA1 algorithm.</li>
  	<li><code>SHA-256</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-256 algorithm.</li>
  	<li><code>SHA-384</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-384 algorithm.</li>
  	<li><code>SHA-512</code>: Indicates that the fingerprint indicated in the policyIdentifier Hash parameter was calculated by the SHA-512 algorithm.</li>
	</ul>
  <li style="margin-top: 10pt"><code>policyQualifier</code>:</li>
  <ul>>
  	<li>URL to the document containing a textual description of the signing policy.</li>
  </ul>
  <li style="margin-top: 10pt"><code>ownerPassword</code>:</li>
  <ul>>
  	<li>PDF opening password. Signing encrypted PDF documents with certificates or AES-256 algorithm is not supported.</li>
  </ul>
  <li style="margin-top: 10pt"><code>headless</code>:</li>
  <ul>>
  	<li><code>true</code>: Does not interrupt the signing process by requesting user interaction.</li>
  	<li><code>false</code>: Shows dialogs to the user if he requires his authorization or some additional data to sign. This is the default value.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowFirmPdfs</code>:</li>
  <ul>>
  	<li><code>true</code>: Allows signing of certified PDF documents. The result could invalidate previous signatures of the PDF.</li>
  	<li><code>false</code>: Creates an error when signing certified PDF documents.</li>
  	<li>Omitted: In case of detecting that the input PDF document is certified, the user will be warned that the signature could invalidate previous signatures and will be allowed to choose whether to sign or cancel the operation.
  </ul>
  <li style="margin-top: 10pt"><code>allowFirmPdfs</code>:</li>
  <ul>>
  	<li><code>true</code>: Allows signing of certified PDF documents. The result could invalidate previous signatures of the PDF.</li>
  	<li><code>false</code>: Creates an error when signing certified PDF documents.</li>
  	<li>Omitted: In case of detecting that the input PDF document is certified, the user will be warned that the signature could invalidate previous signatures and will be allowed to choose whether to sign or cancel the operation.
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
  	<li>Maximum size in bytes of the signature to be incorporated into the PDF. By default, 27000.</li>
  </ul>
  <li style="margin-top: 10pt"><code>｟<X_2/>｠ CertificateV2</code>:</li>
  <ul>>
  	<li><code>true</code>: The attribute Certificate V2 is used in signatures.</li>
  	<li><code>false</code>: The attribute of the signing is used.</li>
  	<li>Omitted: We use the attribute ｟<X_2/>｠ CertificateV1 in the signatures SHA1withRSA and SHA1withCertificate V2 in the rest.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowShadowAttack</code>:</li>
  <ul>>
  	<li><code>true</code>: PDF Shadow Attack check will not be performed during validation of previous signatures.</li>
  	<li><code>false</code>: The PDF Shadow Attack check will be performed during the validation of the previous signatures and, if detected, the signature will be given as invalid.</li>
  	<li>Omitted: The PDF Shadow Attack check will be carried out during the validation of the previous signatures and, if detected, the user will be consulted if the operation should continue.</li>
  </ul>
  <li style="margin-top: 10pt"><code>allowModified Form</code>:</li>
  <ul>>
  	<li><code>true</code>: No change check will be performed on the document forms or PDF Shadow Attack during validation of previous signatures.</li>
  	<li><code>false</code>: Changes will be checked on the document forms during the validation of the previous signatures and, if detected, the signature will be given as invalid.</li>
  	<li>Omitted: Changes to the document forms will be checked during the validation of the previous signatures and, if detected, the user will be consulted if the operation should continue.</li>
  </ul>
  </ul>
