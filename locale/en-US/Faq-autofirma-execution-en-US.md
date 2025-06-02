# Execution problems

## General

### AutoSign does not open when running signatures from the browser

If AutoSignature does not start when a signing operation starts from the web browser or if your _splash_ image is displayed but then the operation does not run, the problem may be that your web browser cannot communicate correctly with AutoSignature.

Self-signature and the web browser are communicated through a websocket opened by the application and encrypted with an electronic certificate. If this electronic certificate is not found in the application's trusted certificate list, the browser will not be able to establish the connection and send the signing order to Automarca. To resolve this issue, first verify that AutoSignature is installed on your computer. If it is, open the application and run the installation restore function (Menu “`Tools`” -> “`Restore installation`”).

In case the connection restore fails, you can manually install the user's trust certificates. To do this, first locate the file "`Automarca _ROOT.cer`" in your system and install it in the trusted store that uses your browser.

<b><u>Windows</u></b>

Find the file "`Autosignatures _ROOT.cer`" in the directory:

- C:\ProgramData\AutoSignature

If it is not in the previous directory, look for it in the AutoSignature installation directory. By default:

- C:\Program Files\AutoSign (On 64-bit computers)
- C:\Program Files (x86)\AutoSign (On 32-bit computers)

To install it in the Windows store:

1. We will double-click on the file "`Self-Signatures _ROOT.cer`".

2. We will press the “Install certificate…” button of the dialog with the certificate information.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-1.png "Dialog with certificate information")

3. We will press the “Next” button.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-2.png "Certicate Import Wizard")

4. We will select the option “Place all certificates in the next store” and press the button “Browse…”.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-3.png "Dialog with Store Selection Option")

5. We will select the “Trusted Root Certification Entities” store and press “Accept”.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-4.png "Dialog with Windows Internal Stores")

6. We will press the “Next” button once we have selected the store to which to import the certificate.

7. We will press the “Finish” button of the new window.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-5.png "Import Summary Dialog")

8. Finally, we will be shown the result of importing the certificate.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-import-ca-6.png "Dialog with import result")

To install it in the Firefox store (although it may vary depending on the version):

1. We access the "Settings" option from the browser menu.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-1.png "Settings Access Option")

2. We access the "Privacy & Security" section of the left panel.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-2.png "Privacy and Security Section")

3. Go to the Security section and press the "View Certificates" button in the "Certificates" block.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-3.png "Certificates Section")

4. Go to the "Authorities" tab and click on the "Import" button.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-4.png "Certificate Store Authorities tab")

5. Select the file "`Autodesigne_ROOT.cer`" and press the "`Open`" button.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-5.png "Windows File Selection Dialog")

6. Select the option "Trust this CA to identify websites" and press the "Accept" button.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-windows-firefox-import-ca-6.png "Dialog with certificate import options")

<b><u>Linux</u></b>

Find the file "`Autosignatures _ROOT.cer`" in the directory:

- $HOME/.affirms/Self-Signing

If it is not in the previous directory, look for it in the AutoSignature installation directory. By default:

- /usr/lib/AutoMarca/

To install it in the Firefox store, the process is analogous to that used in Windows. Follow the instructions listed above.

To install the certificate in Chrome, the process is as follows:

1. We access the "Settings" option from the browser menu.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-1.png "Settings Access Option")

2. Go to the "Privacy and security" section of the left panel.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-2.png "Privacy and Security Section")

3. We move to the "Manage certificates" section.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-3.png "Certificate Management Option")

4. We access the list of certificates installed by us ("Installed by you").

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-4.png "Installed Local Certificate Screen")

5. Click the "Import" button in the "Trusted certificates" section.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-linux-chrome-import-ca-5.png "User Imported Certificates Panel")

6. Select the file "Self-signed \_ROOT.cer" and press "Accept".

<b><u>macOS</u></b>

Find the "`Autosign _ROOT.cer`" and "`autofirma.cer`" files in the directory:

- $HOME/Library/Application Support/Self-Signing

To install them in the system store:

1. Double-click on the file "`Autoscribe _ROOT.cer`" and insert your password to allow the import into the keychain of the system.

2. Open the context menu of the certificate "ROOT Autosignature" in the listing and click on the "Get information" option.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-macos-import-ca-1.png "Screen with certificates from trusted providers")

3. Modify the value of the "When using this certificate" listing and select the "Always trust" option.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/shared/help/desktop-macos-import-ca-2.png "Dialog with the certificate detail")

4. Close the window and authorize the operation by inserting your user password when prompted.

5. Repeat steps 1 to 4 with the "`autofirma.cer`" file, which will import the "`127.0.0.1`" certificate.

6. Close the dialog and authorize the operation by inserting your password if required.

To install it in the Firefox store, the process is analogous to that used in Windows. Follow the instructions listed above.

### Error when importing configuration options from a file

If you generate a configuration file for importing the configuration options in AutoSign and when importing it shows the error message “`The preferences file is invalid, no change will be made in the configuration`”, it is likely that the file used is not a valid XML or that has some coding problem. Verify that your configuration file is well formed and that the encoding used is correct.

## Windows

### Elliptical curve certificates from the Windows store are not shown

Some older versions of Java 8 and earlier versions of Java 11 will not allow you to upload elliptic curve certificates from the Windows store. If you are not shown your certificates in the store check:

- You are running Java 21 or higher or at least a recent version of Java 8 or 11. You can check this from the “About” panel of Self-Signature.
- That your certificate is not expired.
- That in the Windows certificate listing appears that your certificate has a private key associated with it.
  If your certificate appears when you use AutoSign directly, but not when you upload it from a web process, it is likely that the process is limiting what type of certificates can be used to sign the process and that your certificate is not among those allowed.

## Linux

###Does not open the AutoSign graphical interface

Many Linux distributions include a _headless_ version of the JRE by default. These versions do not support graphical interfaces, so the AutoSignature graphical interface cannot be opened (although you will be able to perform operations per console). If you try to open AutoSign from your system’s application launcher or if running it by console without parameters shows the warning “`You cannot create the graphical environment. The request is treated as a console call`", it is very likely to be affected by this problem.
To solve this problem, install a full JRE version such as OpenJDK, configure it to run as the default Java version (when using the `java` command from the console) and reinstall AutoSign.

### Self-Signing Help Doesn't Open

In certain environments it may happen that when viewing the help of the AutoFirm graphic interface the Firefox browser is opened and indicates that the page is not found or cannot be opened. The problem is due to the version of Firefox used, which does not allow you to open web pages on disk. It is known, for example, that this happens with the version of Firefox included by default in some versions of Ubuntu (confirmed in Ubuntu 22.04).
You can see the help of Automarca by opening from another browser the same page that you are trying to open, changing your default browser for another or replacing the pre-installed version of Firefox with the official version.

## macOS

### System password is requested in duplicate to sign

The behavior is correct. Starting with macOS Sequoia 15.3.2, the operating system requires the user to insert their password twice, once to access the certificate and once to use their signature key.

### Does not display the title of the upload and save file dialogs on macOS

New versions of macOS omit the title of file upload and save dialogs. In the event that the integrator delegates the selection and saving of generated signatures to Automarca, he should be careful to inform the user of this so that at all times he knows what operation he is performing (loading of a data file for signature, loading of a signature file for co-signature/counter-signature, saving of a generated signature…).
