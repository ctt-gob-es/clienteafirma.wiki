# Importació de certificats en Autofirma iOS

Els dispositius iOS disposen d'un magatzem de claus en el qual es poden emmagatzemar els certificats de l'usuari. No obstant això, només les aplicacions d'Apple tenen permisos per a accedir a aquest magatzem. Per això, per exemple, un usuari pot identificar-se en una Web amb certificat des de Safari, però no amb altres navegadors.

Per a solucionar aquest aspecte, Autofirma App permet importar els certificats de signatura directament en l'aplicació, per a després poder usar aquests certificats per a signar. Per a importar els certificats en Autofirma App segueixi les següents instruccions:

1. Enviï el seu magatzem de claus (.pfx/.p12) al seu dispositiu mitjançant correu electrònic o pugi-ho a algun allotjament en el núvol al qual tingui accés des del seu dispositiu.

2. Premi el botó "Afegir nou certificat" de la pantalla principal d'Autofirma App.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-1.png "Pantalla principal d'Autofirma App iOS")

3. Recorre les pantalles de l'assistent i prem el botó "Afegir certificat".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-2.png "Assistent d'importació de certificats")

4. Seleccioni el fitxer amb el certificat que vol importar en l'aplicació.

5. Insereixi la contrasenya del magatzem que desitja importar.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-3.png "Pantalla d'inserció de contrasenya de l'App")

6. Si el procés finalitza correctament, se li mostrarà un diàleg informant d'això i el certificat apareixerà llistat en la pantalla principal de l'aplicació.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-4.png "Diàleg amb el missatge que informa que la importació va finalitzar correctament")
