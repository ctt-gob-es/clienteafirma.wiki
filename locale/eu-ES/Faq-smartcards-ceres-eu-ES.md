# FNMT CERES txartelak / Langile publikoa

Autofirmak, lehenespenez, JMulticard liburutegia erabiltzen du FNMTren CERES txartelak erabiltzeko, langile publikoaren txartelak barne. Sisteman instalatutako txartel-kontrolatzaileak erabiliko dira soilik erabiltzaileak JMulticard-en erabilera mahaigaineko interfazetik desaktibatzen badu edo liburutegia kargatzean errore bat gertatzen bada (adibidez, sartutako CERES txartela ezin denean identifikatu edo elkarrizketaren bat bertan behera uzten denean). Kasu horietan, txartelaren CSP edo PKCS#11 kontrolagailua erabiliko da Autofirma Windowseko biltegira edo Mozillakora sartzen den arabera, hurrenez hurren.

FNMTren kontrolatzaile ofizialaren bertsio batzuekin lotutako hainbat arazo antzeman dira. Eguneratu CERES txartelaren kontrolatzailea arazoak saihesteko.

## Firefoxen biltegira sartzean, ez dira azaltzen txartelen ziurtagiriak

Java eta CERESeko PKCS#11 kontrolatzailearen arteko bateragarritasun-arazo bat dela eta, Autofirma ezin da bere gakoetara sartu gakoen biltegia kargatu ondoren edo txartela atera eta berriro sartu ondoren.

Mozilla Firefox-etik autofirma kargatzen duzunean hautatze-elkarrizketan zure txartelaren ziurtagiriak agertzen ez badira, egiaztatu:

- Txartela alta emanda dago Firefoxeko segurtasun-gailu gisa.

- Web nabigatzailea bera gai da zure txartelaren ziurtagiriak ikusteko.

- Txartelaren ziurtagiriak ez daude iraungita.

- Firefox, CERES txartelaren kontrolatzailea eta Autofirmaren bertsio instalatuek arkitektura berdina dute (32 edo 64 bit).

- Izapideak iraun duen bitartean, ez da txartela atera edo biltegia kargatzera behartu da, ziurtagiriak hautatzeko elkarrizketa-koadroa eguneratu botoiaren bidez.

## Firefoxetik errore bat gertatu da CERES txartelekin sinatzean

CERES txartelen (langile publikoenak barne) PKCS#11 kontrolatzailearekin bateragarritasun arazo bat dela eta, jakina da kasu jakin batzuetan txartelen ziurtagiriekin sinatzeak errore bat eragiten duela. Kasu hori arrunta da Autofirma (socket-ekin komunikatzea) duten lehenengoaren ondorengo sinaduretan. Gertatzen da, baita ere, sinadurak berehala elkarren segidan eginez gero, denak behar bezala amaitu ohi direla; aldiz, haien artean itxarote txiki bat gutxienez baldin badago, kontrolatzailea ez da gai gakoetara sartzeko eta sinadura eragiketak huts egiten du.

Arazo horrek ez du konponbiderik gaur egun. FNMTren txartelak erabiltzean Chrome edo Edge nabigatzaileak erabiltzea gomendatzen zaio erabiltzaileari. Firefox erabili nahi izanez gero, Autofirmaren 32 biteko bertsioa instalatzea gomendatzen da, arazoa minimizatzeko.

## PIN eskaera ugari hainbat sinadura-eragiketatan

CERES kontrolatzailearen bertsio batzuetan, desberdintasunak aurkitu dira PKCS#11 kontrolatzailearen portaeraren eta Windowseko biltegiaren bidez txarteleko biltegirako CSP kontrolatzailearen artean, baita kontrolatzaileen 32 eta 64 biteko inplementazioen artean ere. Erabiltzen den kontrolatzailearen arabera, gerta daiteke txartelaren PINa eskatzea sinadura-eragiketa bakoitzeko, edo behin bakarrik eskatzea eragiketa guztietarako.

Eragiketa horrek ez du zerikusirik Autofirmarekin.

## FNMTren txartel baten ziurtagiri batzuk hautatzean, sinadura-eragiketa berresteko eskatzen da

FNMTren txartelen kontrolatzaileak zehazten du, ziurtagiri batzuekin sinatzean, erabiltzaileak baimen espresua eman behar duela, eta horretarako mezu bat erakusten dio baimena eskatuz. Portaera hori txartelaren ziurtagiri batzuekin baino ez da gertatzen, eta Autofirmak ez du zerikusirik.
