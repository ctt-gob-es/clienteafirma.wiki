Las aplicaciones Cliente @firma comparte un diálogo de selección de certificados con una funcionalidad ampliada respecto al de Microsoft Windows 7, (al que emula.
Este diálogo tiene el siguiente aspecto, con sus distintas partes numeradas:

{{ :forja-ctt_wiki:clienteafirma:dialogo-1.png? |}}

Estas partes del diálogo son:
* Botón de refresco: Recarga los certificados del almacén actual. Muy útil cuando se inserta una tarjeta inteligente tras la carga del aplicativo y queremos que el diálogo refleje este cambio. También puede usarse la tecla F5 refrescar el diálogo.
* Botón de cambio de almacén de certificados: Si no queremos usar el almacén de certificados por defecto, podemos aquí seleccionar otro almacén de certificados, soportándose los formatos PKCS#12/PFX y Java (seleccionando el fichero de almacén en disco) y PKCS#11, seleccionando la biblioteca dinámica (.dll, .so, etc.) correspondiente. Si no aparece este botón o aparece desactivado, es posible que la aplicación web haya restringido que sólo se puede usar el almacén cargado actualmente.
* Botón de ayuda: Abre el navegador Web con esta misma página de ayuda.
* Línea de certificado: Por cada certificado disponible para firmar, se muestra una línea con sus detalles.

A su vez, la línea de certificados tiene los siguientes elementos:

{{ :forja-ctt_wiki:clienteafirma:dialogo-2.png? |}}

* Icono del certificado: Si es un certificado común (DNIe, FNMT, CNP, etc.) tendrá un icono personalizado para distinguirlo más fácilmente, si es un certificado poco común, tendrá un icono genérico.
* Nombre común del certificado: El nombre por el cual se referencia normalmente al certificado.
* Detalles del certificado:
  * Emisor del certificado.
  * Uso declarado para el certificado (Autenticación, Firma, Cifrado): Es el uso que el emisor ha declarado para el certificado, y en ciertas ocasiones puede ser necesario elegir el certificado en base al uso que se quiere hacer de él.
  * Periodo de validez del certificado.
* Enlace para ver detalles del certificado: Llama al visor de certificados del sistema operativo.

El primer elemento, el icono del certificado, se mostrará con distinta apariencia según el estado del periodo de validez del certificado:

{{:forja-ctt_wiki:clienteafirma:certicon.png? |}} 

Certificado en periodo de validez.

{{:forja-ctt_wiki:clienteafirma:certicon_w.png? |}} 

Certificado próximo a caducar.

{{:forja-ctt_wiki:clienteafirma:certicon_e.png? |}} 

Certificado caducado o aún no válido. Es posible que la aplicación configure que no se muestren este tipo de certificados.
