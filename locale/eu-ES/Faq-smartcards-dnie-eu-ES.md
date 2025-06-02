# NAN elektronikoa

Autofirmak, lehenespenez, JMulticard liburutegia erabiltzen du NANe erabiltzeko. Sisteman instalatutako txartel-kontrolatzaileak erabiliko dira soilik erabiltzaileak JMulticard-en erabilera mahaigaineko interfazetik desaktibatzen badu edo liburutegia kargatzean errore bat gertatzen bada, elkarrizketa bat ezeztatzen ez denean bezala. Kasu horietan, txartelaren CSP edo PKCS#11 kontrolatzailea erabiliko da, hautatutako ziurtagiri-biltegiaren arabera.

## NANe duten sinadurek sinadura-eragiketa bakoitzeko PINa sartzea eskatzen dute

NANa eta hari euskarria ematen dioten kontrolatzaileak hainbat segurtasun-araudiren arabera garatzen dira, besteak beste, Europako EN14890 arauaren arabera. Arau horrek zehazten du NANaren PINa sinadura-eragiketa guztietan aurkeztu behar dela.

Lehenespenez, AutoFirmak zure NANe-aren PINa eskatuko du sinadura-eragiketa bakoitzeko, baina, NANe-ren kontrolatzaileak, eragiketak eta erabiltzaileak aukera ematen dutenean, zabalik eduki ahal izango duzu txartel bidezko kanal segurua, hainbat sinadura-eragiketa egiteko, PINa berriz sartu beharrik gabe. Hori gertatzen da JMulticard erabiltzen denean eta "Pasahitza gogoratu saioan" aukera markatzen denean mahaigainetik eragiketa masibo batean. Web nabigatzailetik sinaduren kasuan, sinadura eskatzen duen web aplikazioak espresuki eskatu behar du sinadura guztietarako ziurtagiri bera berrerabiltzea, aukera horrek eragina izan dezan.

Kontuan izan sinadura ugari dituen dokumentu bat berresteak sinadura eragiketa bat baino gehiago egitea ekar dezakeela, sinadura elektroniko bakarra sortu arren. Beraz, mota horretako sinadurek erabiltzaileak NANaren PINa behin baino gehiagotan sartzea eska dezakete, erabiltzaileak pasahitza gogoratzeko aukera hautatu ez badu.

## PINa sinatu aurretik eskatzea

Autofirmak txartelaren PINa eskatzen du biltegiko ziurtagiriak zerrendatu eta erabiltzaileak sinatzeko erabili nahi duen ziurtagiria adierazi aurretik. Jokabide horrek txarteletako PKCS#11 kontrolatzaileena imitatzen du, zeinetan PINa beharrezkoa baita txartelak dituen ziurtagiriak zerrendatzeko, eta logikari jarraitzen dio: erabiltzaile batek NANa irakurgailuan sartu badu, erabili nahi duelako da. Erabiltzaileak PINa sartzen duenean, bere ziurtagiriak zerrendatu eta txartelarekin kanal segurua irekitzen da, eta sinatzeko unean, kanal seguru hori erabiltzen da sinatzeko eragiketa egiteko. Ondoren, kanal segurua ixten da.

Ondoren Autofirmaren instantziatik bertatik egiten diren sinadura-eragiketek sinadura egiteko unean bakarrik eskatuko dute txartelaren PINa, eta une horretan irekiko da berriro kanal segurua txartelarekin.

Ziurtagiria aukeratzeko elkarrizketan dagokion aukeraren bidez biltegia kargatuko balitz, kontrolatzailea berrabiarazi egingo litzateke eta txartelaren PINa eskatuko luke ziurtagiriak zerrendatzeko.

## NAN elektronikoaren ziurtagiriak bistaratzen dira hautaketa-elkarrizketan, PINeko elkarrizketa bertan behera utzi ondoren

Autofirmak, oro har, JMulticard liburutegia erabiltzen du NANe erabiltzeko. Liburutegi horrek detektatzen du NANe bat sartuta dagoela irakurgailuan, eta PINa sartzeko elkarrizketa erakusten du. Erabiltzaileak elkarrizketa hori bertan behera uzten badu, JMulticard-en erabilera alde batera uzten da eta gakoen biltegiari eskuragarri dagoen ziurtagirien zerrenda eskatzen zaio. Windowseko biltegiaren kasuan, NANe kontrolatzailea sisteman instalatuta aurkituz gero, biltegiak berak NANe ziurtagiriak itzuliko dizkigu, sistemaren ziurtagirien parte gisa. Horregatik, ziurtagiriak aukeratzeko elkarrizketan agertzen jarraitzen dute.

## Ez da agertzen NANe baten sinadura-ziurtagiria

NAN elektronikoaren sinadura-ziurtagiria hautazko ziurtagiri bat da, eta ez da inoiz sartuko adingabeen NANetan, eta ez litzateke sartuko erabiltzaileak esplizituki adierazi ez duenean eduki nahi duela komisaldegian NANe emateko unean.

Autofirmak edo beste edozein softwarek zure NANaren autentifikazio-ziurtagiria ikusteko aukera ematen badizu, eta ez sinadura-ziurtagiria, jo polizia-etxera zure arazoa adierazteko.
