# Importación de certificados en Autofirma iOS

Los dispositivos iOS disponen de un almacén de claves en el que se pueden almacenar los certificados del usuario. Sin embargo, sólo las aplicaciones de Apple tienen permisos para acceder a este almacén. Por eso, por ejemplo, un usuario puede identificarse en una Web con certificado desde Safari, pero no con otros navegadores.

Para solventar este aspecto, Autofirma App permite importar los certificados de firma directamente en la aplicación, para después poder usar esos certificados para firmar. Para importar los certificados en Autofirma App siga las siguientes instrucciones:

1. Envíe su almacén de claves (.pfx/.p12) a su dispositivo mediante correo electrónico o súbalo a algún alojamiento en la nube al que tenga acceso desde su dispositivo.

2. Pulse el botón "Añadir nuevo certificado" de la pantalla principal de Autofirma App.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-1.png "Pantalla principal de Autofirma App iOS")

3. Recorre las pantallas del asistente y pulsa el botón "Añadir certificado".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-2.png "Asistente de importación de certificados")

4. Seleccione el fichero con el certificado que quiere importar en la aplicación.

5. Inserte la contraseña del almacén que desea importar.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-3.png "Pantalla de inserción de contraseña de la App")

6. Si el proceso finaliza correctamente, se le mostrará un diálogo informando de ello y el certificado aparecerá listado en la pantalla principal de la aplicación.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-4.png "Diálogo con el mensaje que informa que la importación finalizó correctamente")