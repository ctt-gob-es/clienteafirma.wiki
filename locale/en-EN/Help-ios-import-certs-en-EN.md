# Import Certificates in iOS AutoSign

iOS devices have a key store in which user certificates can be stored. However, only Apple applications have permissions to access this store. Therefore, for example, a user can identify himself on a website with a certificate from Safari, but not with other browsers.

To solve this aspect, the Automarca App allows you to import the signature certificates directly into the application, so that you can then use those certificates to sign. To import the certificates in the Automarca App, follow the instructions below:

1. Send your keystore (.pfx/.p12) to your device via email or upload it to some cloud hosting that you have access to from your device.

2. Press the "Add New Certificate" button on the main screen of the AutoFirm App.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-1.png "AutoSign App iOS Main Screen")

3. Scroll through the wizard's screens and press the "Add Certificate" button.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-2.png "Certificate Import Wizard")

4. Select the file with the certificate you want to import into the application.

5. Insert the password for the store you want to import.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-3.png "App password insertion screen")

6. If the process ends correctly, you will be shown a dialog informing about it and the certificate will be listed on the main screen of the application.

! [](https://raw.githubusercontent.com/ctt-gob-es/clienteafirma/refs/heads/master/media/wiki/resources/help/ios-import-ca-4.png "Dialog with the message informing that the import ended correctly")
