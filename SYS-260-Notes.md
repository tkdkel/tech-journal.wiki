# Certificates (2/8/22)

### More about Digital Certificates
* They provide:
  * Confidentiality- contain public key used for encryption
  * Authentication- signed by trusted Certificate Authority (CA)
* Certificates must have a corresponding private key that only server or user should have
* Contain public keys plus other public info about server or user

### How CA's Work with TLS
* CA has a private/public key pair
* Client has a copy of CA public key in trusted CA list
* Server has its certificate signed by CA's private key
* Client knows that server certificate is valid by checking signature with CA public key 