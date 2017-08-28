## Create a signing identity

Talking to CloudKit requires authentication. Luckily, there is a command to create the signing identity for you.

`./sputnik identity create`

This will [create a certificate](https://github.com/q231950/sputnik/blob/master/keymanager/keymanager.go#L227-L246) and place it in the `~/.sputnik/secrets` folder.

## Add public key to CloudKit Dashboard

You can print out the public key and paste the output as described in the **Storing the Server-to-Server Public Key and Getting the Key Identifier** section of [the reference](https://developer.apple.com/library/content/documentation/DataManagement/Conceptual/CloudKitWebServicesReference/SettingUpWebServices.html#//apple_ref/doc/uid/TP40015240-CH24-SW6)

Print your identity
`./sputnik identity print`

## Store the CloudKit Key ID

Once you added your public key to CloudKit's server-to-server keys you will get a Key ID for your client. You can store this key by either

`./sputnik keyid store <your key id>`

or setting the environment variable

`SPUTNIK_CLOUDKIT_KEYID`

## Remove an existing signing identity

You can remove the Sputnik signing identity by

`./sputnik identity remove`

This will remove the signing identity local to your machine (any certificate & stored key ID) - it is up to you to revoke the key in the CloudKit Dashboard.