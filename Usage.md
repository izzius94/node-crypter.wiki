With this library you can choose the approach to manage your encrypted data.
By default the default algorithm used is `aes-256-cbc`.

## Encrypt/decrypt strings on the fly
If you only need to encrypt/decrypt one single time you may use the `encrypt` and `decrypt` functions.

```typescript
/**
 * Decrypt an encrypted string
 *
 * @param encrypted The encrypted string to decrypt
 * @param key The key to use to decrypt the string, must be the same used during encryption
 * @param algorithm The algorithm to use use to decrypt the string, must be the same used during encryption
 * @returns The string decrypted
 */
export declare const decrypt: (encrypted: string, key: Buffer, algorithm?: algorithm) => string;

export declare const decrypt: (encrypted: string, key: Buffer, algorithm?: algorithm) => string;
/**
 * Enctypt a string
 *
 * @param value The value to encrypt
 * @param key The key to use to encrypt the string
 * @param algorithm The algorithm to use to encrypt the string
 * @returns The string encrypted
 */
export declare const encrypt: (value: string, key: Buffer, algorithm?: algorithm) => string;
```

As you can see the main disadvantage is that you need to specify the key and the algorithm used every time, if you need to use the same configuration multiple times you may use the `Crypter` class.

## Reusing your encryption configuration with the `Crypter` class
The `Crypter` class call behind the scene the `crypter` module with the key and the algorithm defined during initialization.
If the defined key has an invalid length an error with the message `Invalid key length.` will be thrown.

```typescript
/**
 * Initialize the class
 *
 * @param key The key used to encrypt/decrypt the strings
 * @param algorithm The algorithm used to encrypt/decrypt the strings
 */
constructor(key: Buffer, algorithm?: algorithm);

/**
 * Method to decrypt an encrypted string
 *
 * @param encrypted The string to decrypt
 * @returns The string decrypted
 */
decrypt(encrypted: string): string;

/**
 * Method to encrypt a string
 *
 * @param value The value to encrypt
 * @returns The string encrypted
 */
encrypt(value: string): string;
```