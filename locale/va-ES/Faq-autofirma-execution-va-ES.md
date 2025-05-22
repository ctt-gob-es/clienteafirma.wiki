# VALENCIANO - Problemas de compatibilidad
## Problema con Mozilla Firefox 58

**Requisito:** Es necesario tener instalador Autofirma 1.6.1 para poder utilizar Firefox 58 y superiores.

El navegador web Firefox basa su almacén de claves y certificados en NSS y, concretamente, en Firefox 58 se hace uso de NSS 3.34. Se han encontrado problemas de compatibilidad entre esta versión de NSS y Java que impiden que Autofirma pueda acceder al almacén de certificados internos del navegador. Este problema está relacionado con la forma en la que Firefox 58 genera los almacenes de claves.

Un usuario que desee utilizar Firefox 58 puede, como solución parcial, instalarse una versión previa de Firefox, por ejemplo, Firefox 56, instalar sus certificados en el almacén y, a continuación, actualizar el navegador. Por defecto, el propio navegador se actualizará al reiniciarlo, así que los certificados deben instalarse en el momento de abrirlo la primera vez.

Pueden descargarse versiones anteriores de Firefox desde:

 [Repositorio de versiones de Firefox](https://ftp.mozilla.org/pub/firefox/releases/)

## No se detectan tarjetas inteligentes en macOS

Muchas tarjetas inteligentes no disponen de los controladores necesarios para su uso a través del llavero de Apple (almacén utilizado por Autofirma cuando se usa a través de Safari, Chrome o como aplicación de escritorio). En el caso concreto del DNIe, Autofirma es capaz de utilizarlo por medio del controlador Java que incorpora, pero con el resto de las tarjetas no es posible.

Para utilizar tarjetas criptográficas en macOS, instale sus controladores PKCS#11 como dispositivos de seguridad en Mozilla Firefox y utilice Autofirma a través de este navegador.





