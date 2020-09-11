This library helps to encrypt / decrypt and sign and verify your data. It supports both, point-to-point-encryption and end-to-end-encryption. This is not a introduction to cryptography. 

* [Point-to-point security](#point-to-point-security)
* [End-to-end security](#end-to-end-security)
* [Setup security environment](#setup-security-environment)

# Point-to-point security
An ASAP session is initiated when ASAP peers encounter each other. ASAP protocol data units are transmitted during that session from one peer to another. We call it a _point-to-point_ connection. PDUs are not encrypted or signed per default. Maybe it is not even necessary. It depends on the used protocol. If you find you protocol safe enough, you can avoid any additional security settings.

You can send encrypted and signed PDUs in any other case. 

# End-to-end security

# Setup security environment
