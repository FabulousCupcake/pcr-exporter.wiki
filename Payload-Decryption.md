**Observation(s):**
- The payload sent and received by the game client is encrypted (again, on top of TLS!)
- The encryption is a (very) flawed AES-CBC:
  - The 32 bytes AES key is included at the end of every payload
  - The initialization vector is based on device id and does not change for every request
  - The IV key is only used to XOR the first 16 bytes (the rest are not touched)

**This means that:**
- We can just perform AES/Rijndael decryption
- We can recover the IV key by performing a [known plaintext attack][KPA].

PCR Exporter utilizes this in the [IV Extractor](https://github.com/FabulousCupcake/pcr-exporter/blob/master/app/plugins/iv-extractor.js) plugin, using the known first 16 bytes of the response body of `/check/check_agreement` endpoint to recover the IV key and subsequently allowing complete traffic decryption.

`/check/check_agreement` is chosen as the known/reference plaintext since:
- The first 16 bytes of the response body remains the same for every request
- It is the very first request the game client sends when the game starts

[KPA]: https://en.wikipedia.org/wiki/Known-plaintext_attack