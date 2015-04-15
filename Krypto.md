# Irmin Krypto Module (Kryptonite stuff...)
# Meeting 15th of April 2015.
With Thomas Gazagnaire, Hannes Mehnert, Mounir Nasr Allah.

The subjects of this meeting were : 
* How manage the different inputs and result from cipher blocks modes 
* Wich mode it's better for security and performances
* Wich difficulties we can have if we split a big blob into different blobs with the same size (and add padding if needed) 
* How restrict the different cipher blocks modes 

## How manage the different result from cipher blocks modes 

The main problem, it's that we have different inputs from each cipher blocks modes.

For example : 

When we use ECB Mode, although it's not recommended for security reasons: 
```OCaml
val encrypt : key:key -> Cstruct.t -> Cstruct.t
val decrypt : key:key -> Cstruct.t -> Cstruct.t
```
![](http://upload.wikimedia.org/wikipedia/commons/c/c4/Ecb_encryption.png)
![](http://upload.wikimedia.org/wikipedia/commons/6/66/Ecb_decryption.png)

When we use CBC Mode, we need the value that we want to encrypt, and an iv (initialization vector) :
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
* iv must be unique for each blob, it's forbidden to use the same iv for different values. 
* ...

For that we can call the blit function from Cstruct module concat those information into Blobs: 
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

## Wich mode it's better for security and performances


## Conclusion