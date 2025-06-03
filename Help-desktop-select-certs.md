# Diálogo de selección de certificados

Autofirma dispone de un diálogo de selección de certificados con una funcionalidad ampliada respecto al de Microsoft Windows 7, al que emula.
Este diálogo tiene el siguiente aspecto, con sus distintas partes numeradas:

![Diálogo de selección](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-certdialog-1-es-ES.png "Diálogo de selección")

Estas partes del diálogo son:

1. **Botón de refresco**: Recarga los certificados del almacén actual. Muy útil cuando se inserta una tarjeta inteligente tras la carga del aplicativo y queremos que el diálogo refleje este cambio. También puede usarse la tecla F5 refrescar el diálogo.
2. **Botón de cambio de almacén de certificados**: Si no queremos usar el almacén de certificados por defecto, podemos seleccionar aquí otro almacén de entre las opciones disponibles para el sistema operativo actual (PKCS#12/PFX, almacén de Firefox, DNI, etc). En el caso de Linux, no será posible cambiar entre el almacén del sistema y el del navegador (se cargará el correspondiente al navegador), aunque sí se podrá cambiar a DNIe o almacenes en fichero. Si no aparece este botón o aparece desactivado, la operación se habrá ejecutado desde una aplicación web y ésta habrá restringido el uso al almacén cargado actualmente.
3. **Botón de ayuda**: Abre el navegador Web con esta misma página de ayuda.
4. **Botón de vista de certificados**: Permite cambiar entre varias vistas de certificados. Esta opción está enfocada a usuarios que utilizan tipos de certificados de los que no pueden ver los datos relevantes mediante la vista por defecto.
5. **Línea de certificado**: Por cada certificado disponible para firmar, se muestra una línea con sus detalles.

A su vez, la línea de certificados tiene los siguientes elementos:

![Certificado](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-certdialog-2-es-ES.png "Certificado")

1. **Icono del certificado**: Algunos tipos de certificados (DNIe, FNMT, CNP, etc.) tendrá un icono personalizado para distinguirlo más fácilmente, el resto aparecerán un icono genérico.
2. **Datos del certificado**: Información extraída del certificado para permitir su identificación. Por defecto, se destacará el nombre común del propietario del certificado y se mostrará también el emisor y el uso declarado. Sin embargo, estos datos pueden cambiar según la vista de certificado seleccionada.
3. **Periodo de validez del certificado**: Intervalo de tiempo dentro del que el certificado es válido. Si el certificado se encuentra fuera del periodo de validez o está próximo a caducar, se mostrará un icono de advertencia junto al icono del certificado.
4. **Enlace para ver detalles del certificado**: Llama al visor de certificados del sistema operativo.

El primer elemento, el icono del certificado, se mostrará con distinta apariencia según el estado del periodo de validez del certificado:

![Icono del certificado](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-certdialog-icon-1.png "Icono del certificado") **Certificado en periodo de validez.**

![Icono de certificado con advertencia](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-certdialog-icon-2.png "Icono de certificado con advertencia") **Certificado próximo a caducar.**

![Icono de certificado caducado](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-certdialog-icon-3.png "Icono de certificado caducado") **Certificado caducado o aún no válido. Es posible que la aplicación configure que no se muestren este tipo de certificados.**
