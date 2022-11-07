# Validating file transfers

Two different files are unlikely to have the same MD5 checksum. So the MD5 checksum is comparable to a digital fingerprint. We use this property to validate whether file transfers were successful.

## Initial checksum  

Sequence facilities should provide MD5 checksum, one per file.  

## (Optional) Creating checksums

```{bash}
md5sum * > md5sum.txt
```

## (Optional) Validate checksum after download  

```{bash}
md5sum --check md5sum.txt
```
