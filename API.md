# Security

Certain content in an API response may be signed by DSJS to ensure the integrity of the data.  For example, to reassure a game master that a die roll has not been modified by a player after it was evaluated by DSJS.  Users of DSJS can verify the integrity of the signed content by validating the appropriate signature using the DSJS public key.

The DSJS public key is provided below in PKCS#8 PEM-encoded format:

```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAq0jrZE0YAbNzI0yQkkhR
oRCVulU1/eapA28CpyQks2FPDpjPcvYdsOf5XWhjxo+ALM6uorY4rwOMF3Fv+PFL
mY6CIVdTTaXcQ0NCkCqu8j8vnFlY2xMSS1qXMjiVbzjY+y5feM9jS98WAnlHY8jD
CqEzXDNSZZCevsHgdQiVN7DQ48lvqnl9Y2Ymc+RE1Q0BUF3gW9Dz3eIrBQujmR26
bWT1PlW8weo/DxwoPj2q5cenS2XUPXvld+aYPk8OOnLYEmCPITSbfBDjEe60tc6P
VZ2Uz27Z400GJew6bBzQiap8+lZkQSTfTZ4AsYevVr6JF4iN+6v01kvWDCipColC
gQIDAQAB
-----END PUBLIC KEY-----
```

Alternatively, it can be downloaded [here](https://raw.githubusercontent.com/ssoloff/dice-server-js/master/tools/heroku/public-key.pem).

To ensure the DSJS public key you possess has not been tampered with, you can calculate its fingerprint and compare it to one of the published fingerprints below (ensure you are viewing this page via HTTPS).  The following examples assume you have saved the public key in a file named _public-key.pem_.

* Using OpenSSH
    * Command: `ssh-keygen -if public-key.pem -m pkcs8 | ssh-keygen -lf -`
    * Fingerprint: `SHA256:gpFHhCIVN3ksAR3AErZa1CO5opGMFEYCQJaEcmD4e8w`
* Using OpenSSL
    * Command: `openssl rsa -pubin -in public-key.pem -outform DER | sha256sum`
    * Fingerprint: `83743e0ace197180e8bdcb146cf93b0bf3bfb8a6fff493393bb26dbc55bb64f3`