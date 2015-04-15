# Krypto Module 
###_The kryptonite for protect your data of nasties_



| Table of contents |
|:-------------------|
| [Context](https://github.com/nasrallahmounir/irmin/wiki/Krypto#context)|
| [Introduction](https://github.com/nasrallahmounir/irmin/wiki/Krypto#introduction)|
| [Architecture](https://github.com/nasrallahmounir/irmin/wiki/Krypto#architecture)|
| [Security](https://github.com/nasrallahmounir/irmin/wiki/Krypto#security)|
| [Meetings](https://github.com/nasrallahmounir/irmin/wiki/Krypto#meetings)|


# Context
# Introduction
# Architecture
![](http://mounirnasrallah.com/wp-content/uploads/2015/04/architecture_intern_krypto_min.jpg)
# Security

# Meetings

| Dates |
|:-------------------|
| [15 April 2015](https://github.com/nasrallahmounir/irmin/wiki/Krypto#meeting-of-15-april-2015)|

## Meeting of 15 April 2015.
_With Thomas Gazagnaire, Hannes Mehnert, Mounir Nasr Allah._

The subjects of this meeting were : 
* How retrieve the key
* How manage the different inputs and result from cipher blocks modes 
* Wich mode it's better for security and performances
* Wich difficulties we can have if we split a big blob into different blobs with the same size (and add padding if needed) 
* How restrict the different cipher blocks modes 

### How retrieve the key
Because we need to retrieve the key and it should be persistant, we can use the Irmin Config module (Ir_conf).
We need to store two values : 
* The method for retrieving the key (from file, from the command line environment, from MirageOS,...)
* The value, like the path of the file, etc... 

### How manage the different result from cipher blocks modes 

The main problem, it's that we have different inputs from each cipher blocks modes.

For instance : 

When we use ECB Mode, although it's not recommended for security reasons: 
```OCaml
val encrypt : key:key -> Cstruct.t -> Cstruct.t
val decrypt : key:key -> Cstruct.t -> Cstruct.t
```
![](http://upload.wikimedia.org/wikipedia/commons/c/c4/Ecb_encryption.png)
![](http://upload.wikimedia.org/wikipedia/commons/6/66/Ecb_decryption.png)

When we use CBC Mode, we need the value that we want to encrypt and an iv (initialization vector) :
```OCaml
type result = { message : Cstruct.t ; iv : Cstruct.t }
val encrypt : key:key -> iv:Cstruct.t -> Cstruct.t -> result
val decrypt : key:key -> iv:Cstruct.t -> Cstruct.t -> result
```
![](http://upload.wikimedia.org/wikipedia/commons/d/d3/Cbc_encryption.png)
![](http://upload.wikimedia.org/wikipedia/commons/6/66/Cbc_decryption.png)

When we use CTR, we need a seed and a counter : 
```OCaml
val stream  : key:key -> ctr:Cstruct.t -> int -> Cstruct.t
val encrypt : key:key -> ctr:Cstruct.t -> Cstruct.t -> Cstruct.t
val decrypt : key:key -> ctr:Cstruct.t -> Cstruct.t -> Cstruct.t
```
![](http://upload.wikimedia.org/wikipedia/commons/3/3f/Ctr_encryption.png)
![](http://upload.wikimedia.org/wikipedia/commons/3/34/Ctr_decryption.png)

In some case (CBC, CTR, ...), we need to store more informations for calling encrypt and decrypt functions.
We can store those informations into the Blob, they don't need to encrypt, but there are some constraint : 
* iv must be unique for each blob, it's forbidden to use the same iv for different blob. 
* ...

For that we can call the blit function from Cstruct module, and concatenate those informations into Blobs: 
```OCaml
val blit: t -> int -> t -> int -> int -> unit
(** [blit src srcoff dst dstoff len] copies [len] characters from
    cstruct [src], starting at index [srcoff], to cstruct [dst],
    starting at index [dstoff]. It works correctly even if [src] and
    [dst] are the same string, and the source and destination
    intervals overlap.
    @raise Invalid_argument if [srcoff] and [len] do not designate a
    valid segment of [src], or if [dstoff] and [len] do not designate
    a valid segment of [dst]. *)
```

### Wich mode it's better for security and performances
The best mode it's probably CTR Mode, because we shall be able to parallelise the encryption and decryption.
We have to explore the XTS mode ...

### Conclusion
Right now, we will only use the CTR mode. 