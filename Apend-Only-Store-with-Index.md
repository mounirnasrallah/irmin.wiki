# Apend-Only Store with Index   
###_Converge keys from different Irmin instance !_



| Table of contents |
|:-------------------|
| [Context](https://github.com/nasrallahmounir/irmin/wiki/Krypto#context)|
| [Introduction](https://github.com/nasrallahmounir/irmin/wiki/Krypto#introduction)|
| [Architecture](https://github.com/nasrallahmounir/irmin/wiki/Krypto#architecture)|
| [Security](https://github.com/nasrallahmounir/irmin/wiki/Krypto#security)|
| [Meetings](https://github.com/nasrallahmounir/irmin/wiki/Krypto#meetings)|


# Context
Storing big datas into a blob could be a bad things, for performance reasons and security reasons :
 +If those datas could be editing, the fact that blob are into apend-only store, we have to modify recreate a new big store, and keep the old version. For example, if we have a big disk image of 2GB, and we modify 1MB in this image disk, when we want to push this new version, we've got a new blob with 2GB, so in total we have now 4GB of datas (new version + old version)
 +If an attacker want to target a specific value, and if I know aproximately the size of this value, he can try to identify wich blob has approximately the same size.   


# Introduction
In order to avoid situations described above, we decided to create a new module, called "Bucheron" (french word for woodcuter). 


# Architecture



# Security


# Meetings

| Dates |
|:-------------------|
| [15 April 2015](https://github.com/nasrallahmounir/irmin/wiki/Krypto#meeting-of-15-april-2015)|

### Conclusion
Right now, we will only use the CTR mode. 