The algorithms using the mode **CMC** use a **message authentication code (MAC)** to check the signature of the encrypted values so that their underlying value can not be modified once encrypted.

The algorithms using the mode **GCM** instead of MAC use the **auth tag** with a length of 16, because they support AEAD.

Because of those differences the payload generated during the encryption and the checks during decryption are a bit different.


## Encryption

Independently the algorithm you may choose you will obtain a base64 encoded string containing the following JSON

```typescript
interface IPayload {
  iv: string
  value: string
  mac: string
  tag: string
}
```

The iv and value fields are always populated, while the tag and mac fields may be an empty string depending on your chosen algorithm.

The value of the iv field is the base64 representation of the **initialization vector** used during cipher.
 is generated using 16 random bytes for **CBC** mode, while 12 bytes are used using **GCM** mode.

If you choose an algorithm supporting AEAD the tag field will be populated and the mac field will be an empty field, otherwise the mac field will be populated and the tag field will be an empty string.

### MAC generation
The MAC is created hashing the concatenation of the IV with the encrypted data using the algorithm `sha256`.

## Decryption

During the decryption the following errors may rise:
- `Invalid payload.`, if the payload doesn't contain all the needed fields,
- `Invalid MAC.`, if the MAC in the payload is not equivalent to the recalculated MAC (only for `aes-128-cbc`, `aes-256-cbc` algorithms)
- `Could not decrypt the data.`, if the chosen algorithm is `aes-128-gcm` or `aes-256-gcm` and the tag is empty or is its base64 value is not 16 character length
- `Unable to use tag because the cipher algorithm does not support AEAD.`, if the tag field is populated while decrypting with `aes-128-cbc` and `aes-256-cbc`