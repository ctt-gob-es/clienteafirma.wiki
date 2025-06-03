# Diàleg de configuració de la signatura visible PDF

Aquesta interfície permet configurar les següents propietats per a la signatura visible:

- Text a incloure en la signatura.
- Rotació del text.
- Format del text, en el qual es poden configurar els següents atributs del text:
  - Font.
  - Grandària.
  - Color.
  - Estil.
- Incloure imatge.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-panelpdf-1-ca-ES.png)

La interfície està composta de tres seccions. La primera secció consta d'una vista prèvia aproximada de com quedaran les propietats triades en l'àrea seleccionada anteriorment del document.

Per a incloure una imatge en la signatura s'ha de fer clic sobre aquesta vista prèvia, la qual cosa obrirà un menú de selecció d'arxius per a triar la imatge. També pot incloure una imatge arrossegant l'arxiu sobre el panell de vista prèvia
o a través del diàleg de selecció accessible mitjançant el botó "Examinar".
Per a llevar una imatge inclosa, s'ha de fer clic dret sobre la vista prèvia (en cas de fer clic dret sense que s'hagi inclòs cap imatge permetrà incloure en lloc de llevar).

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-panelpdf-2-ca-ES.png)

La segona secció conté l'àrea per a introduir el text que es desitgi incloure en la signatura i les propietats configurables del text.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-panelpdf-3-ca-ES.png)

Aquest àrea té un text per defecte en iniciar el diàleg que, si no és modificat, s'imprimirà en el PDF.

El text pot incloure una sèrie de paraules clau que seran substituïdes pels textos apropiats del titular o emissor del certificat de signatura:

- `$$SUBJECTCN$$`: Nom comú (CN, Common Name) dins del X.500 Principal del titular del certificat de signatura.
- `$$ISSUERCN$$`: Nom comú (CN, Common Name) dins del X.500 Principal de l'emissor del certificat de signatura.

- `$$CERTSERIAL$$`: Número de sèrie del certificat de signatura.

- `$$SIGNDATE=PATRÓ$$`: Data de la signatura, on PATRÓ ha d'indicar el format en el qual ha de mostrar-se la data, seguint l'esquema definit per Oracle per a la classe SimpleDateFormat.

- `$$GIVENNAME$$`: Nom del titular declarat en el certificat. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.6.4.

- `$$SURNAME$$`: Cognoms del titular declarat en el certificat. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida.

- `$$ORGANIZATION$$`: Organització del titular declarada en el certificat. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.6.4.

- `$$REASON$$`: Raó per la qual se signa el PDF. Aquest valor podria no aparèixer-se establert, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.6.4.

- `$$LOCATION$$`: Ciutat en la qual se signa el PDF. Aquest valor podria no aparèixer-se establert, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.6.4.

- `$$CONTACT$$`: Informació de contacte del signant del PDF. Aquest valor podria no aparèixer-se establert, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.6.4.

- `$$PSEUDONYM$$`: Pseudònim del certificat. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.9.

- `$$OU$$`: Unitat Organitzativa (OU, Organization Unit) del certificat. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.9.

- `$$OUS$$`: Unitats Organitzatives del certificat, en el cas que el certificat tingui informació sobre una o més unitats organitzatives. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.9.

- `$$TITLE$$`: Informació sobre el lloc o rol del titular del certificat. Aquest valor podria no aparèixer en el certificat, i en aquest cas, el patró se substituirà per cadena buida. Incorporat en Autofirma 1.9.

Així, per exemple, el text `Signat per $$SUBJECTCN$$ el dia $$SIGNDATE=dd/MM/yyyy$$.` resultarà finalment en el PDF com “Signat per Juan Ejemplo Español el dia 04/01/2016.” suposant que el CN del titular del certificat de signatura és "Juan Ejemplo Español" i que la signatura es realitza el "04/01/2016".

Les opcions de configuració del text aplicaran a tot el text i no a porcions concretes d'aquest.

Si la casella "Recordar configuració" està marcada, les opcions configurades ja apareixeran establertes en futures operacions de signatura visible.
