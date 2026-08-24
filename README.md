# Lab 3: Data Protection – Encryption & Key Management

## Course Information

| **Item**       | **Details**                                          |
| -------------- | ---------------------------------------------------- |
| **Course**     | IKB42603 Cloud Computing Security Essentials         |
| **Lab**        | Lab 3 – Data Protection: Encryption & Key Management |
| **Name**       | SYAZREEN BALQIS BINTI ALAN SHAHRIN                   |
| **Student ID** | 52215124322                                          |
| **Date**       | 25 August 2026                                       |

---

# Objective

The objective of Lab 3 is to understand and implement data protection techniques used in cloud computing environments. The lab demonstrates how encryption protects data at rest and in transit, how asymmetric cryptography supports secure communication and digital signatures, and how a Key Management Service (KMS) can be used to manage encryption keys.

The lab also introduces envelope encryption, per-tenant keys, cryptographic erasure, hashing, and hash chaining to demonstrate how confidentiality, secure deletion, integrity, and tamper evidence can be implemented in cloud environments.

---

# Learning Outcomes

After completing this lab, the following learning outcomes were achieved:

* Encrypt and decrypt data using symmetric AES encryption.
* Generate and use RSA public and private key pairs.
* Create and verify digital signatures.
* Protect data in transit using TLS.
* Create and use encryption keys through LocalStack KMS.
* Implement envelope encryption using a KMS-managed master key and data key.
* Apply separate encryption keys for different tenants.
* Demonstrate cryptographic erasure by disabling a key and preventing data-key recovery.
* Verify data integrity using SHA-256 hashing.
* Build a simple hash chain to make records tamper-evident.

---

# Environment Summary

| **Component**                      | **Status** | **Evidence** |
| ---------------------------------- | ---------- | ------------ |
| OpenSSL                            | Used       | Task 1–3     |
| Docker                             | Used       | Task 3       |
| LocalStack                         | Running    | Task 4–7     |
| AWS CLI                            | Configured | Task 4–7     |
| AWS KMS                            | Configured | Task 4–6     |
| AES-256 Encryption                 | Completed  | `01`–`05`    |
| RSA Encryption & Digital Signature | Completed  | `06`–`08`    |
| TLS/HTTPS                          | Completed  | `09`–`11`    |
| Envelope Encryption                | Completed  | `14`–`16`    |
| Cryptographic Erasure              | Completed  | `17`–`19`    |
| SHA-256 Integrity Verification     | Completed  | `20`–`22`    |

---

# Task 1 – Symmetric Encryption (Data at Rest)

Symmetric encryption uses the same secret key for both encryption and decryption. In this task, a sensitive patient record was created and encrypted using AES-256-CBC with PBKDF2 and a salt. The encrypted file was then decrypted and compared with the original file to verify successful recovery.

## Commands Used

```bash
echo 'Patient: Ahmad, Diagnosis: confidential' > record.txt

openssl enc -aes-256-cbc -pbkdf2 -salt -in record.txt -out record.enc

cat record.enc

openssl enc -d -aes-256-cbc -pbkdf2 -in record.enc -out record.dec.txt

diff record.txt record.dec.txt && echo 'MATCH: decryption successful'
```

## Explanation

AES is a symmetric encryption algorithm, meaning that the same secret key is required for both encryption and decryption. It is efficient and suitable for protecting large amounts of data.

The encrypted output is unreadable as plaintext, demonstrating confidentiality for data at rest. The decrypted file was compared with the original using `diff`, producing the `MATCH: decryption successful` confirmation.

### Evidence

**Figure 1.** Sample sensitive record created.

![Figure 1 - Sample sensitive record](EVIDENCE/lab3/01-samplerecord.png)

**Figure 2.** AES-256 encryption command executed.

![Figure 2 - AES encryption](EVIDENCE/lab3/02-enc-aes.png)

**Figure 3.** Encrypted record file produced.

![Figure 3 - Encrypted record](EVIDENCE/lab3/03-record-enc.png)

**Figure 4.** Encrypted record decrypted successfully.

![Figure 4 - Decrypted record](EVIDENCE/lab3/04-dec-file.png)

**Figure 5.** Original and decrypted records matched successfully.

![Figure 5 - Decryption verification](EVIDENCE/lab3/05-verify-match.png)

---

# Task 2 – Asymmetric Encryption & Digital Signatures

Asymmetric cryptography uses a pair of related keys: a public key and a private key. The public key can be distributed openly, while the private key must be protected.

In this task, a 2048-bit RSA key pair was generated. The public key was used to encrypt the record and the private key was used to decrypt it. A digital signature was also generated using the private key and verified using the public key.

## Commands Used

```bash
openssl genrsa -out private.pem 2048

openssl rsa -in private.pem -pubout -out public.pem

openssl pkeyutl -encrypt -pubin -inkey public.pem -in record.txt -out record.rsa

openssl pkeyutl -decrypt -inkey private.pem -in record.rsa -out record.rsa.txt

openssl dgst -sha256 -sign private.pem -out record.sig record.txt

openssl dgst -sha256 -verify public.pem -signature record.sig record.txt
```

## Explanation

RSA provides different functions depending on which key is used. Encryption is performed with the public key and decryption with the corresponding private key. For digital signatures, the private key is used to sign the data while the public key is used to verify the signature.

The successful signature verification demonstrates that the record originated from the holder of the private key and that the contents had not been modified after signing.

### Evidence

**Figure 6.** RSA private and public keys generated.

![Figure 6 - RSA key generation](EVIDENCE/lab3/06-task-2a.png)

**Figure 7.** RSA encryption and decryption performed.

![Figure 7 - RSA encryption and decryption](EVIDENCE/lab3/07-task-2b.png)

**Figure 8.** Digital signature successfully verified.

![Figure 8 - Digital signature verification](EVIDENCE/lab3/08-task-2c.png)

---

# Task 3 – Encryption in Transit (TLS)

Transport Layer Security (TLS) protects data while it is being transmitted between systems. Without TLS, data sent through an HTTP connection could potentially be observed by an attacker monitoring the network.

In this task, a self-signed TLS certificate was generated and used with an Nginx Docker container. The sensitive record was then accessed through HTTPS using port 8443.

## Commands Used

```bash
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem \
-days 7 -nodes -subj '/CN=localhost'
```

```bash
docker run --rm -d --name tls -p 8443:443 \
-v $(pwd)/cert.pem:/etc/nginx/cert.pem \
-v $(pwd)/key.pem:/etc/nginx/key.pem \
-v $(pwd)/record.txt:/usr/share/nginx/html/record.txt nginx
```

```bash
curl -k https://localhost:8443/record.txt
```

## Explanation

The self-signed certificate establishes an encrypted TLS channel between the client and the server. The `curl -k` option was used because the certificate was self-signed and therefore not trusted by the normal certificate authority chain.

Although the record contents were returned through the HTTPS connection, the communication channel was protected by TLS encryption. This demonstrates the difference between protecting data at rest and protecting data while it is in transit.

### Evidence

**Figure 9.** Self-signed TLS certificate generated.

![Figure 9 - TLS certificate](EVIDENCE/lab3/09-task-3a.png)

**Figure 10.** Nginx TLS container running.

![Figure 10 - TLS Docker container](EVIDENCE/lab3/10-task-3b.png)

**Figure 11.** Record accessed successfully over HTTPS.

![Figure 11 - HTTPS connection](EVIDENCE/lab3/11-task-3c.png)

---

# Task 4 – Create and Use a KMS Master Key

A Key Management Service (KMS) provides centralized management of encryption keys. In this lab, LocalStack was used to simulate AWS KMS.

A customer master key was created for Tenant A. The resulting KeyId was captured and then used to encrypt a small secret directly through KMS.

## Commands Used

```bash
EP='--endpoint-url=http://localhost:4566'
```

```bash
aws $EP kms create-key --description 'CCSE tenant-A master key'
```

```bash
KEY_A=<PASTE_KEYID>
```

```bash
aws $EP kms encrypt --key-id $KEY_A \
--plaintext "$(echo -n 'hello' | base64)" \
--query CiphertextBlob --output text
```

## Explanation

The KMS master key provides centralized control over cryptographic operations. Instead of storing the master key directly inside application files, the application interacts with KMS to perform encryption-related operations.

This approach improves key management because access to the master key can be controlled through the KMS service rather than distributing the key manually to every application or user.

### Evidence

**Figure 12.** Tenant A KMS master key created and KeyId captured.

![Figure 12 - KMS master key](EVIDENCE/lab3/12-task-4a.png)

**Figure 13.** Secret encrypted using the KMS master key.

![Figure 13 - KMS encryption](EVIDENCE/lab3/13-task-4b.png)

---

# Task 5 – Envelope Encryption

Envelope encryption is a key-management pattern where a data encryption key is used to encrypt the actual data, while a master key protects the data encryption key.

For this task, KMS generated an AES-256 data key. The plaintext version was used locally to encrypt the record, while the encrypted version was retained as the wrapped data key.

## Commands Used

```bash
aws $EP kms generate-data-key --key-id $KEY_A --key-spec AES_256 \
--query '[Plaintext,CiphertextBlob]' --output text
```

The plaintext data key was saved as `datakey.b64` and the encrypted data key was saved as `datakey.enc`.

```bash
base64 -d datakey.b64 > datakey.bin
```

The data was then encrypted locally:

```bash
openssl enc -aes-256-cbc -pbkdf2 \
-in record.txt \
-out record.env.enc \
-pass file:./datakey.bin
```

The plaintext data key was removed:

```bash
rm datakey.bin datakey.b64

echo 'Only the KMS-wrapped data key (datakey.enc) remains.'
```

## Explanation

Envelope encryption separates the encryption of the actual data from the protection of the encryption key.

The data is encrypted locally using the plaintext data key, which is efficient for larger files. The plaintext data key is then removed from disk, leaving only the KMS-wrapped copy.

When the data needs to be accessed again, the wrapped data key can be sent to KMS for decryption. This means the master key does not need to directly encrypt every large file and only the master key requires high-level protection.

### Evidence

**Figure 14.** KMS data key generated.

![Figure 14 - Data key generation](EVIDENCE/lab3/14-task-5a.png)

**Figure 15.** Record encrypted using the plaintext data key.

![Figure 15 - Local envelope encryption](EVIDENCE/lab3/15-task-5b.png)

**Figure 16.** Plaintext data key removed while the wrapped key remains.

![Figure 16 - Wrapped data key retained](EVIDENCE/lab3/16-task-5c.png)

---

# Task 6 – Per-Tenant Keys & Cryptographic Erasure

Separate encryption keys can be used to isolate data belonging to different tenants. This prevents one tenant's key from being used to access another tenant's protected data.

In this task, a second KMS key was created for Tenant B. Tenant A's key was then scheduled for deletion and disabled to simulate cryptographic erasure. An attempt was made to decrypt the previously wrapped data key after the Tenant A key had been disabled.

## Commands Used

```bash
aws $EP kms create-key --description 'CCSE tenant-B master key'
```

```bash
KEY_B=<PASTE_KEYID>
```

Tenant A's key was scheduled for deletion:

```bash
aws $EP kms schedule-key-deletion \
--key-id $KEY_A \
--pending-window-in-days 7
```

The key was then disabled:

```bash
aws $EP kms disable-key --key-id $KEY_A
```

The wrapped data key was then used in an attempted KMS decryption:

```bash
aws $EP kms decrypt \
--ciphertext-blob fileb://datakey.enc 2>&1 | head -3
```

## Explanation

Per-tenant keys provide logical separation between different customers or tenants. If each tenant has a separate key, compromising or disabling one tenant's key does not automatically affect the keys belonging to other tenants.

Cryptographic erasure works by destroying or making inaccessible the key required to decrypt encrypted data. Once the key protecting the data encryption key is unavailable, the encrypted data cannot be practically recovered through the original encryption process.

The failed KMS decryption demonstrates that the wrapped data key could no longer be unwrapped after Tenant A's key was disabled.

### Evidence

**Figure 17.** Separate KMS key created for Tenant B.

![Figure 17 - Tenant B key](EVIDENCE/lab3/17-task-6a.png)

**Figure 18.** Tenant A key scheduled for deletion and disabled.

![Figure 18 - Key erasure](EVIDENCE/lab3/18-task-6b.png)

**Figure 19.** KMS decryption attempt failed after key erasure.

![Figure 19 - Failed KMS decryption](EVIDENCE/lab3/19-task-6c.png)

---

# Task 7 – Integrity & Tamper-Evidence

Encryption provides confidentiality, while hashing provides a way to verify data integrity. A cryptographic hash produces a fixed-length value based on the contents of a file.

In this task, SHA-256 was used to generate a fingerprint of the original record. A modified copy was then created and hashed to demonstrate that even a small change produces a different hash value.

A simple hash chain was also created where each record includes the hash generated from the previous value.

## Commands Used

Generate the SHA-256 fingerprint:

```bash
sha256sum record.txt
```

Create a modified copy:

```bash
cp record.txt tampered.txt
echo 'x' >> tampered.txt
```

Compare both hashes:

```bash
sha256sum record.txt tampered.txt
```

Create the hash chain:

```bash
PREV=0

for line in 'login ok' 'file read' 'export data'; do \
PREV=$(echo -n "$PREV$line" | sha256sum | cut -d' ' -f1); \
echo "$line | $PREV"; \
done
```

## Explanation

The SHA-256 hash of the original file acts as a digital fingerprint. When the file is modified, its SHA-256 value changes, allowing the modification to be detected.

The hash chain extends this concept by including the previous hash when calculating the next hash. If an earlier entry is modified, the resulting hash no longer matches the subsequent chain values. This makes the log tamper-evident.

### Evidence

**Figure 20.** SHA-256 hash generated for the original record.

![Figure 20 - Original SHA-256 hash](EVIDENCE/lab3/20-task-7a.png)

**Figure 21.** SHA-256 hashes of the original and tampered files differ.

![Figure 21 - Tampered file hash](EVIDENCE/lab3/21-task-7b.png)

**Figure 22.** Hash chain successfully generated.

![Figure 22 - Hash chain](EVIDENCE/lab3/22-task-7c.png)

---

# Short Answer Questions

## Q1. Compare symmetric and asymmetric encryption: speed, key distribution, and typical use.

Symmetric encryption is generally faster and is suitable for encrypting large amounts of data. However, the same secret key is required for encryption and decryption, creating a key-distribution problem because the secret key must be securely shared with the intended recipient.

Asymmetric encryption uses a public and private key pair. The public key can be distributed openly while the private key remains protected. It is slower than symmetric encryption and is therefore commonly used for key exchange, authentication, digital signatures, and establishing secure communication channels such as TLS.

In practice, both approaches are often combined. Asymmetric cryptography can establish or protect a secret key, while symmetric encryption can efficiently protect the actual data.

---

## Q2. Why is key management described as the weakest link, not the algorithm?

Strong encryption algorithms cannot protect data if their keys are poorly managed. If an encryption key is exposed, stolen, incorrectly distributed, or permanently lost, the security provided by the encryption algorithm can be undermined.

Key management therefore includes securely generating, storing, controlling access to, rotating, disabling, and deleting encryption keys. In cloud environments, a KMS helps centralize these operations and reduces the need to manually distribute sensitive keys.

---

## Q3. Explain envelope encryption and why only the master key needs hardware-grade protection.

Envelope encryption uses a data encryption key to encrypt the actual data. The data encryption key is then encrypted, or wrapped, using a master key managed by a KMS.

The plaintext data key is used only when required and can then be removed from the local system. The encrypted data key can be stored alongside the encrypted data because it cannot be used without access to the master key.

As a result, the master key is the primary high-value cryptographic secret that requires strong protection, while data encryption keys can be generated and used for individual encryption operations.

---

## Q4. How does cryptographic erasure achieve provable deletion where overwriting cannot in the cloud?

Cryptographic erasure deletes the ability to decrypt encrypted data by removing or disabling the key required to access it.

Traditional overwriting can be difficult to guarantee in cloud environments because data may exist in replicated storage, backups, snapshots, or other underlying infrastructure that the customer cannot directly control.

With cryptographic erasure, the encrypted data may remain physically present, but without the required encryption key it becomes unusable. This provides a stronger logical deletion mechanism for cloud-based data.

---

## Q5. How does a hash chain make a log tamper-evident?

A hash chain links records together by including the previous hash when calculating the hash of the next record.

For example, the first record is hashed to create a value. The next record is combined with that previous hash before another SHA-256 calculation is performed. Each subsequent record therefore depends on the previous record.

If an attacker changes an earlier record, its hash changes and the following hash values will no longer match the original chain. This allows modifications to the log to be detected and makes the log tamper-evident.

---

# Challenges Encountered

One of the main practical challenges in this lab was managing the different encryption keys and ensuring that the correct key was used for each operation. The lab required careful handling of RSA private and public keys, the KMS master key, plaintext data keys, and wrapped data keys.

Another important consideration was ensuring that LocalStack and the required Docker environment were available before performing the KMS and TLS tasks. The commands also had to be executed in the correct order because later tasks depended on the keys and encrypted files created in earlier steps.

Careful verification after each operation helped ensure that encryption, decryption, signature verification, TLS communication, KMS operations, key erasure, and hash verification were completed correctly.

---

# Lessons Learned

This lab provided practical experience with multiple layers of data protection used in cloud computing.

The first three tasks demonstrated that different types of cryptography provide different security functions. AES provides efficient symmetric encryption for data at rest, while RSA provides asymmetric encryption and digital signatures. TLS protects information while it is being transmitted between systems.

The KMS exercises demonstrated that encryption alone is not sufficient without proper key management. Envelope encryption provides an efficient method for protecting large amounts of data while keeping the master key under centralized control.

The per-tenant key exercise demonstrated the importance of key isolation in multi-tenant cloud environments. Cryptographic erasure also showed how disabling or removing access to encryption keys can make encrypted data unrecoverable even when the physical encrypted data remains.

Finally, the SHA-256 and hash-chain exercises demonstrated how cryptographic hashing can be used to detect unauthorized modifications and provide tamper evidence for records and logs.

---

# Security Best-Practices Checklist

* [x] Data encrypted at rest using AES.
* [x] AES decryption successfully verified.
* [x] RSA public and private keys generated.
* [x] RSA encryption and decryption demonstrated.
* [x] Digital signature created and verified.
* [x] Data protected in transit using TLS.
* [x] KMS master key created and used.
* [x] Envelope encryption implemented.
* [x] Plaintext data key removed after use.
* [x] Separate per-tenant key created.
* [x] Cryptographic erasure demonstrated.
* [x] SHA-256 integrity verification performed.
* [x] Hash chain created for tamper evidence.

---

# Verification Commands

The following commands can be used to verify the KMS keys and RSA signature:

```bash
aws --endpoint-url=http://localhost:4566 kms list-keys
```

```bash
openssl dgst -sha256 -verify public.pem \
-signature record.sig record.txt
```

---

# References

* IKB42603 Cloud Computing Security Essentials – Lab 3 Manual.
* OpenSSL Documentation.
* AWS KMS Documentation.
* AWS CLI Documentation.
* Docker Documentation.
* LocalStack Documentation.

---

# Conclusion

Lab 3 was completed successfully and demonstrated several important data protection and key management techniques used in cloud computing environments.

Symmetric AES encryption was used to protect sensitive data at rest, while RSA encryption and digital signatures demonstrated asymmetric cryptography and data authenticity. TLS was then used to protect data in transit.

The LocalStack KMS exercises demonstrated centralized key management, envelope encryption, per-tenant keys, and cryptographic erasure. The successful failure of the KMS decryption attempt after key disabling demonstrated how access to encrypted data can be removed through key management.

Finally, SHA-256 hashing and hash chaining demonstrated how data integrity and tamper evidence can be implemented.

Overall, the lab reinforced that effective cloud data protection requires more than simply selecting a strong encryption algorithm. Secure key management, controlled access to keys, proper encryption practices, integrity verification, and secure deletion mechanisms are all essential components of a secure cloud environment.
