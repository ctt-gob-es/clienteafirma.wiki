# Diàleg de selecció de certificats

Autofirma disposa d'un diàleg de selecció de certificats amb una funcionalitat ampliada respecte al de Microsoft Windows 7, al qual emula.
Aquest diàleg té el següent aspecte, amb les seves diferents parts numerades:

![Diàleg de selecció](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-certdialog-1-ca-ES.png "Diàleg de selecció")

Aquestes parts del diàleg són:

1. **Botó de refresc**: Recàrrega els certificats del magatzem actual. Molt útil quan s'insereix una targeta intel·ligent després de la càrrega de l'aplicatiu i volem que el diàleg reflecteixi aquest canvi. També pot usar-se la tecla F5 refrescar el diàleg.
2. **Botó de canvi de magatzem de certificats**: Si no volem usar el magatzem de certificats per defecte, podem seleccionar aquí un altre magatzem d'entre les opcions disponibles per al sistema operatiu actual (PKCS#12/PFX, magatzem de Firefox, DNI, etc). En el cas de Linux, no serà possible canviar entre el magatzem del sistema i el del navegador (es carregarà el corresponent al navegador), encara que sí que es podrà canviar a DNIe o magatzems en fitxer. Si no apareix aquest botó o apareix desactivat, l'operació s'haurà executat des d'una aplicació web i aquesta haurà restringit l'ús al magatzem carregat actualment.
3. **Botó d'ajuda**: Obre el navegador Web amb aquesta mateixa pàgina d'ajuda.
4. **Botó de vista de certificats**: Permet canviar entre diverses vistes de certificats. Aquesta opció està enfocada a usuaris que utilitzen tipus de certificats dels quals no poden veure les dades rellevants mitjançant la vista per defecte.
5. **Línia de certificat**: Per cada certificat disponible per a signar, es mostra una línia amb els seus detalls.

Al seu torn, la línia de certificats té els següents elements:

![Certificat](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/desktop-certdialog-2-ca-ES.png "Certificat")

1. **Icona del certificat**: Alguns tipus de certificats (DNIe, FNMT, CNP, etc.) tindrà una icona personalitzada per a distingir-lo més fàcilment, la resta apareixeran una icona genèrica.
2. **Dades del certificat**: Informació extreta del certificat per a permetre la seva identificació. Per defecte, es destacarà el nom comú del propietari del certificat i es mostrarà també l'emissor i l'ús declarat. No obstant això, aquestes dades poden canviar segons la vista de certificat seleccionada.
3. **Període de validesa del certificat**: Interval de temps dins del qual el certificat és vàlid. Si el certificat es troba fora del període de validesa o és pròxim a caducar, es mostrarà una icona d'advertiment al costat de la icona del certificat.
4. **Enllaç per a veure detalls del certificat**: Crida al visor de certificats del sistema operatiu.

El primer element, la icona del certificat, es mostrarà amb diferent aparença segons l'estat del període de validesa del certificat:

![Icona del certificat](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-certdialog-icon-1.png "Icona del certificat") **Certificat en període de validesa.**

![Icona de certificat amb advertiment](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-certdialog-icon-2.png "Icona de certificat amb advertiment") **Certificat pròxim a caducar.**

![Icona de certificat caducat](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-certdialog-icon-3.png "Icona de certificat caducat") **Certificat caducat o encara no vàlid. És possible que l'aplicació configuri que no es mostrin aquest tipus de certificats.**
