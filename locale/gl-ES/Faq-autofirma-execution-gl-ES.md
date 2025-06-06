# Problemas de execución

## Xeneral

### Non se abre Autofirma ao executar firmas desde o navegador

Se Autofirma non se arrinca cando se inicia unha operación de sinatura desde o navegador web ou se se mostra a súa imaxe _splash_ pero logo non se executa a operación, é posible que o problema sexa que o seu navegador web non se poida comunicar correctamente con Autofirma.

Autofirma e o navegador web comunícanse mediante un websocket aberto pola aplicación e cifrado cun certificado electrónico. Se este certificado electrónico non se atopa na lista de certificados de confianza da aplicación, o navegador non poderá establecer a conexión e enviar a orde de firma a Autofirma. Para liquidar este problema, verifique primeiramente que Autofirma atópase instalado no equipo. En caso de estar, abra a aplicación e execute a función restauración da instalación (Menú “`Ferramentas`” -> “`Restaurar a instalación`”).

No caso de que falle a restauración da conexión, pode instalar manualmente os certificados de confianza do usuario. Para iso, primeiramente localice o ficheiro "`Autofirma_ROOT.cer`" no seu sistema e instáleo no almacén de confianza que utilice o seu navegador.

<b><ou>Windows</ou></b>

Busque o ficheiro "`Autofirma_ROOT.cer`" no directorio:

- C:\ProgramData\Autofirma

Se non se atopase no directorio anterior, búsqueo no directorio de instalación de Autofirma. Por defecto:

- C:\Program Files\Autofirma (En equipos de 64 bits)
- C:\Program Files (x86)\Autofirma (En equipos de 32 bits)

Para instalar no almacén de Windows:

1. Faremos dobre clic sobre o ficheiro "`Autofirma_ROOT.cer`".

2. Pulsaremos o botón “Instalar certificado…” do diálogo coa información do certificado.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-1.png "Diálogo coa información do certificado")

3. Pulsaremos o botón “Seguinte”.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-2.png "Asistente de importación de certicados")

4. Seleccionaremos a opción “Colocar todos os certificados no seguinte almacén” e pulsaremos o botón “Examinar…”.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-3.png "Diálogo coa opción de selección do almacén")

5. Seleccionaremos o almacén “Entidades de certificación raíz de confianza” e pulsaremos “Aceptar”.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-4.png "Diálogo cos almacéns internos de Windows")

6. Pulsaremos o botón “Seguinte” unha vez seleccionamos o almacén ao que importar o certifciado.

7. Pulsaremos o botón “Finalizar” da nova xanela.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-5.png "Diálogo resumen da importación")

8. Finalmente, mostrarásenos o resultado de importar o certificado.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-6.png "Diálogo con resultado da importación")

Para instalar no almacén de Firefox (aínda que pode variar segundo a versión):

1. Accedemos á opción de "`Axustes`" desde o menú do navegador.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-1.png "Opción de acceso a Axustes")

2. Accedemos á apartado "`Privacidade & Seguridade`" do panel da esquerda.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-2.png "Apartado Privacidade e Seguridade")

3. Desprazámonos á sección Seguridade e pulsamos o botón "`Ver certificados`" do bloque "`Certificados`".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-3.png "Sección Certificados")

4. Accedemos á pestana "`Autoridades`" e pulsamos o botón "`Importar`".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-4.png "Pestana Autoridades do almacén de certificados")

5. Seleccionamos o ficheiro "`Autofirma_ROOT.cer`" e pulsamos o botón "`Abrir`".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-5.png "Diálogo de selección de ficheiros de Windows")

6. Marcamos a opción "`Confiar neste CA para identificar sitios web`" e pulsamos o botón "`Aceptar`".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-6.png "Diálogo coas opcións de importación de certificados")

<b><ou>Linux</ou></b>

Busque o ficheiro "`Autofirma_ROOT.cer`" no directorio:

- $HOME/.afirma/AutoFirma

Se non se atopase no directorio anterior, búsqueo no directorio de instalación de Autofirma. Por defecto:

- /usr/lib/AutoFirma/

Para instalar no almacén de Firefox, o proceso é análogo ao usado en Windows. Siga as instrucións anteriormente listadas.

Para instalar o certificado en Chrome, o proceso é o seguinte:

1. Accedemos á opción de "`Axustes`" ("`Settings`") desde o menú do navegador.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-1.png "Opción de acceso a Axustes")

2. Accedemos á apartado "`Privacidade e Seguridade`" ("`Privacy and security`") do panel da esquerda.

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-2.png "Apartado Privacidade e Seguridade")

3. Desprazámonos á sección "`Administrar certificados`" ("`Manage certificates`").

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-3.png "Opción de administración de certificados")

4. Accedemos á listaxe de certificados instalados por nós ("`Installed by you`").

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-4.png "Pantalla de certificados locais instalados")

5. Pulsamos o botón "`Importar`" ("`Import`") da sección "`Certificados de confianza`" ("`Trusted certificates`").

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-5.png "Panel de certificados importados polo usuario")

6. Seleccionamos o ficheiro "Autofirma_ROOT.cer" e pulsamos "`Aceptar`".

<b><ou>macOS</ou></b>

Busque os ficheiros "`Autofirma_ROOT.cer`" e "`autofirma.cer`" no directorio:

- $HOME/Library/Application Support/AutoFirma

Para instalalos no almacén do sistema:

1. Facemos dobre clic sobre o ficheiro "`Autofirma_ROOT.cer`" e insira o seu contrasinal para permitir a importación no llavero do sistema.

2. Abra o menú contextual do certificado "Autofirma ROOT" na listaxe e pulse na opción "Obter información".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-macos-import-ca-1.png "Pantalla cos certificados dos provedores de confianza")

3. Modifique o valor da listaxe "Ao utilizar este certificado" e seleccione a opción "Confiar sempre".

![](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-macos-import-ca-2.png "Diálogo co detalle do certificado")

4. Peche a xanela e autorice a operación inserindo o seu contrasinal de usuario cando se lle pida.

5. Repita os pasos do 1 ao 4 co ficheiro "`autofirma.cer`", que importará o certificado "`127.0.0.1`".

6. Peche o diálogo e autorice a operación inserindo o seu contrasinal se se lle require.

Para instalar no almacén de Firefox, o proceso é análogo ao usado en Windows. Siga as instrucións anteriormente listadas.

### Erro ao importar as opcións de configuración desde un ficheiro

Se xerase un ficheiro de configuración para a importación das opcións de configuración en Autofirma e ao importalo mostrásese a mensaxe de erro “`O ficheiro de preferencias é inválido, non se realizará ningún cambio na configuración`”, é probable que o ficheiro utilizado non sexa un XML válido ou que teña algún problema de codificación. Verifique que o seu ficheiro de configuración está ben formado e que a codificación utilizada é correcta.

## Windows

### Non se mostran certificados de curva elíptica do almacén de Windows

Algunhas versións antigas de Java 8 e as primeiras versións de Java 11 non permitirán cargar certificados de curva elíptica do almacén de Windows. Se non se lle mostran os seus certificados no almacén comprobe:

- Que se está executando Java 21 ou superior ou, polo menos unha versión recente de Java 8 ou 11. Pode consultar isto desde o panel “`Acerca de`” de Autofirma.
- Que o seu certificado non está caducado.
- Que na listaxe de certificado de Windows aparece que o seu certificado ten asociado unha clave privada.
  Se o seu certificado aparece ao usar directamente Autofirma, pero non ao cargalo desde un trámite web, é probable que o trámite estea a limitar que tipo de certificados poden usarse para asinar o trámite e que o seu certificado non se atope entre os permitidos.

## Linux

### Non se abre a interface gráfica de Autofirma

Moitas distribucións de Linux inclúen por defecto unha versión _headless_ do JRE. Estas versións non soportan interfaces gráficas, polo que a interface gráfica de Autofirma non se poderá abrir (aínda que si poderá realizar operacións por consola). Se ao tenta abrir Autofirma desde o lanzador de aplicacións do seu sistema ou se ao executalo por consola sen parámetros móstrase a advertencia “`Non se pode crear a contorna grafico. Tratarse a peticion como unha chamada por consola`”, é moi probable que se vexa afectado por este problema.
Para liquidar este problema instale unha versión completa JRE como a de OpenJDK, configúrea para executala como versión de Java por defecto (ao usar o comando `java` desde a consola) e reinstale Autofirma.

### Non se abre a axuda de Autofirma

En determinadas contornas pode ocorrer que ao visualizar a axuda da interface gráfica de Autofirma ábrase o navegador Firefox e indique que non se atopa ou que non se pode abrir a páxina. O problema débese á versión de Firefox utilizada, que non permite abrir páxinas web en disco. Sábese, por exemplo, que isto ocorre coa versión de Firefox incluída por defecto nalgunhas versións de Ubuntu (confirmado en Ubuntu 22.04).
Pode ver a axuda de Autofirma abrindo desde outro navegador a mesma páxina que se tenta abrir, cambiando o seu navegador por defecto por outro ou substituíndo a versión preinstalada de Firefox pola versión oficial.

## macOS

### Pídese o contrasinal do sistema por duplicado para asinar

O comportamento é correcto. A partir de macOS Sequoia 15.3.2, o sistema operativo require que o usuario insira o seu contrasinal dúas veces, unha para acceder ao certificado e outra para usar a súa clave de firma.

### Non mostra o título dos diálogos de cargar e gardado de ficheiros en macOS

As novas versións de macOS omiten o título dos diálogos de carga e gardado de ficheiros. En caso en que o integrador delegue en Autofirma a selección e o gardado das firmas xeradas, debería ter a precaución de informar o usuario disto para que en todo momento saiba que operación está a realizar (carga dun ficheiro de datos para firma, carga dun ficheiro de firma para cofirma/contrafirma, gardado dunha firma xerada…).
