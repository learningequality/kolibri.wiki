# Signing Kolibri Installers


## Windows installer
### Prequisites
- `Certificate.p12` file — the file given to us by Symantec. This is the private key that we will use to sign our executable.
- `SymantecIntermediateCertificates.cert ` — the intermediate certificates that verifies our private key, all the way to the main Symantec certificate installed on Windows machines.
- `osslsigncode` - the certificate signing tool that works on Unix machines. It’s officially hosted on [Sourceforge](https://sourceforge.net/projects/osslsigncode/), but there should be specific steps for your own OS.

### Steps
1. Run this command:
```
osslsigncode sign -pkcs12 <path to Certificate.p12> -ac <path to SymantecIntermediateCertificates.cert> -in <name of exe> -out <name of signed exe> -pass '<password to unlock Certificate.p12>'
```
2. To verify if your executable has been signed, run this command:
```
osslsigncode verify <path to signed exe>
```
This should print out the `Foundation for Learning Equality, Inc.` name in the output, that certifies that the executable has been signed by our organization.