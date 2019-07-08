Las aplicaciones Cliente @firma comparte un diálogo de selección de certificados con una funcionalidad ampliada respecto al de Microsoft Windows 7, al que emula.
Este diálogo tiene el siguiente aspecto, con sus distintas partes numeradas:


![Diálogo de selección](https://github.com/ctt-gob-es/clienteafirma/blob/master/media/wiki/dialogo-1.png?raw=true "Diálogo de selección")

Estas partes del diálogo son:
1. **Botón de refresco**: Recarga los certificados del almacén actual. Muy útil cuando se inserta una tarjeta inteligente tras la carga del aplicativo y queremos que el diálogo refleje este cambio. También puede usarse la tecla F5 refrescar el diálogo.
2. **Botón de cambio de almacén de certificados**: Si no queremos usar el almacén de certificados por defecto, podemos aquí seleccionar otro almacén de certificados, soportándose los formatos PKCS#12/PFX y Java, seleccionando el fichero de almacén en disco. A partir de la versión 1.7 también se soportará PKCS#11, seleccionando la biblioteca dinámica (.dll, .so, etc.) correspondiente. Si no aparece este botón o aparece desactivado, es posible que la aplicación web haya restringido que sólo se puede usar el almacén cargado actualmente.
3. **Botón de ayuda**: Abre el navegador Web con esta misma página de ayuda.
4. **Línea de certificado**: Por cada certificado disponible para firmar, se muestra una línea con sus detalles.

A su vez, la línea de certificados tiene los siguientes elementos:

![Certificado](https://github.com/ctt-gob-es/clienteafirma/blob/master/media/wiki/dialogo-2.png?raw=true "Certificado")

1. **Icono del certificado**: Si es un certificado común (DNIe, FNMT, CNP, etc.) tendrá un icono personalizado para distinguirlo más fácilmente, si es un certificado poco común, tendrá un icono genérico.
2. **Nombre común del certificado**: El nombre por el cual se referencia normalmente al certificado.
3. **Detalles del certificado**:
   * Emisor del certificado.
   * Uso declarado para el certificado (Autenticación, Firma, Cifrado): Es el uso que el emisor ha declarado para el certificado, y en ciertas ocasiones puede ser necesario elegir el certificado en base al uso que se quiere hacer de él.
   * Periodo de validez del certificado.
4. **Enlace para ver detalles del certificado**: Llama al visor de certificados del sistema operativo.

El primer elemento, el icono del certificado, se mostrará con distinta apariencia según el estado del periodo de validez del certificado:

![Icono del certificado](https://github.com/ctt-gob-es/clienteafirma/blob/master/media/wiki/certicon.png?raw=true "Icono del certificado") **Certificado en periodo de validez.**

![Icono de certificado con advertencia](https://github.com/ctt-gob-es/clienteafirma/blob/master/media/wiki/certicon_w.png?raw=true "Icono de certificado con advertencia") **Certificado próximo a caducar.**

![Icono de certificado caducado](https://github.com/ctt-gob-es/clienteafirma/blob/master/media/wiki/certicon_e.png?raw=true "Icono de certificado caducado") **Certificado caducado o aún no válido. Es posible que la aplicación configure que no se muestren este tipo de certificados.**
