# Deployment Guide: Secure OpenVPN PKI with YubiHSM and HashiCorp Vault

This guide provides a comprehensive workflow for establishing a high-security **Public Key Infrastructure (PKI)** for **OpenVPN**. By utilizing a **YubiHSM** to store and manage the Root CA private key, you ensure the core of your trust remains hardware-protected. **HashiCorp Vault** is then used as an Intermediate CA to manage lifecycle operations and issue certificates for OpenVPN clients.

---

## 1. System Preparation and Vault Installation

Prepare your host environment by disabling conflicting services and installing the Vault package from the official HashiCorp repository.

```bash
# Disable cockpit to prevent port conflicts and free resources
systemctl disable --now cockpit.socket cockpit.service

# Configure the official HashiCorp repository and install Vault
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install vault
systemctl enable --now vault.service
```

## 2. Initialize and Unseal Vault

Initialize the Vault operator to generate the initial root token and unseal keys, then unseal the instance to begin operations.

```bash
# Initialize Vault with 1 key share and threshold
vault operator init -key-shares=1 -key-threshold=1 -format=json > ~/vault-init.json

# Unseal Vault to allow operations
vault operator unseal
```

## 3. Create PKI and Provider Configuration Files

Create the necessary configuration files for OpenSSL and the PKCS#11 provider to communicate with the HSM.

### root-ca.conf
Create `root-ca.conf` to define the Root CA attributes and extensions.
```ini
[req]
distinguished_name = req_distinguished_name
x509_extensions = v3_ca
prompt = no

[req_distinguished_name]
C = HK
ST = Hong Kong
L = Hong Kong
O = Anon
OU = Anon
CN = Anon Root CA

[v3_ca]
basicConstraints = critical,CA:TRUE
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
```

### intermediate-ca.conf
Create `intermediate-ca.conf` for the Intermediate CA.
```ini
[req]
distinguished_name = req_distinguished_name
x509_extensions = v3_ca
prompt = no

[req_distinguished_name]
C = HK
ST = Hong Kong
L = Hong Kong
O = Anon
OU = Anon
CN = Anon Intermediate CA

[v3_intermediate_ca]
basicConstraints = critical,CA:TRUE
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
```

### provider.conf
Create `provider.conf` to configure the OpenSSL PKCS#11 provider and the YubiHSM module path.
```ini
HOME = .
openssl_conf = openssl_init

[openssl_init]
providers = provider_sect

[provider_sect]
default = default_sect
pkcs11 = pkcs11_sect

[default_sect]
activate = 1

[pkcs11_sect]
module = /usr/lib64/ossl-modules/pkcs11.so
pkcs11-module-path = /usr/lib64/pkcs11/yubihsm_pkcs11.so
pkcs11-module-load-behavior = early
pkcs11-module-login-behavior = always
pkcs11-module-quirks = no-deinit
pkcs11-module-token-pin = 0001password
activate = 1
```

## 4. Hardware Key Generation (YubiHSM Shell)

Access the interactive **yubihsm-shell** to generate the Root CA key. The shell will securely prompt you for the password when opening the session.

```bash
# Enter the interactive YubiHSM shell
yubihsm-shell

# Establish a connection and open a session for Auth Key 1
yubihsm> connect
yubihsm> session open 1
# Enter password when prompted

# Generate the RSA4096 asymmetric key for the Root CA
yubihsm> generate asymmetric 0 0 root-ca 1 sign-pkcs,sign-pss rsa4096

# List objects to confirm the key (ID 0x3648) was created
yubihsm> list objects 0
```

### Understanding "0001password"
In the configuration and commands, you will see the string `0001password`. This represents the required format for the **PKCS#11 engine** to authenticate with the YubiHSM:
*   **0001**: Refers to the **Object ID** (in hex) of the authentication key used for the session.
*   **password**: Is the actual passphrase for that specific authentication key.

## 5. Establish the Root CA

Generate a Certificate Signing Request (CSR) and self-sign the Root certificate using OpenSSL with the **provider.conf** file.

```bash
# Export the OpenSSL configuration to use the PKCS11 provider
export OPENSSL_CONF=$PWD/provider.conf

# Generate the Root CSR using the HSM-protected key
openssl req -new -key "pkcs11:object=root-ca;type=private;pin-value=0001password" \
-subj "/CN=root-ca" --passin pass:0001password -out rootca.csr

# Self-sign the Root CA certificate using root-ca.conf
openssl x509 -req -in rootca.csr -signkey "pkcs11:object=root-ca;type=private;pin-value=0001password" \
-out root-ca.crt -days 3650 -sha256 -extfile root-ca.conf -extensions v3_ca -passin pass:0001password
```

## 6. Configure Vault PKI Secrets Engine

Enable the PKI engine in Vault and configure the maximum Time-to-Live (TTL) and distribution URLs.

```bash
# Enable the PKI secrets engine
vault secrets enable pki

# Tune the engine for a 10-year maximum lease
vault secrets tune -max-lease-ttl=87600h pki

# Configure issuing and CRL URLs
vault write pki/config/urls \
issuing_certificates="$VAULT_ADDR/v1/pki/ca" \
crl_distribution_points="$VAULT_ADDR/v1/pki/crl"
```

## 7. Create and Sign the Intermediate CA

Generate a CSR from Vault and sign it with the Root CA on the HSM.

1. **Generate Intermediate CSR in Vault:**
   ```bash
   vault write -field=csr pki/intermediate/generate/internal \
   common_name="Anon Intermediate CA" issuer_name="intermediate-ca" \
   key_type="rsa" key_bits=4096 > intermediate-ca.csr
   ```

2. **Sign CSR with Root CA (HSM):**
   ```bash
   openssl x509 -req -in intermediate-ca.csr \
   -CAkey "pkcs11:object=root-ca;type=private;pin-value=0001password" \
   -CA root-ca.crt -out intermediate-ca.crt -CAcreateserial \
   -days 1095 -sha256 -extfile intermediate-ca.conf -extensions v3_intermediate_ca
   ```

3. **Import Certificates back into Vault:**
   ```bash
   vault write pki/intermediate/set-signed certificate=@intermediate-ca.crt
   vault write pki/issuers/import/cert pem_bundle=@root-ca.crt
   ```

4. **Set the Default Issuer:**
   ```bash
   # Use the ID returned during the import step (e.g., e35e3cb4-7e87-e8e5-92fe-8750eef02b1b)
   vault write pki/config/issuers default=e35e3cb4-7e87-e8e5-92fe-8750eef02b1b
   ```

## 8. Issue OpenVPN Client Certificates

Define a role for **OpenVPN clients** and issue a certificate for a user.

```bash
# Define the OpenVPN client role
vault write pki/roles/openvpn-client \
allow_any_name=true \
enforce_hostnames=false \
allow_ip_sans=true \
client_flag=true \
server_flag=false \
key_type="rsa" \
key_bits=4096 \
key_usage="DigitalSignature,KeyEncipherment" \
ext_key_usage="ClientAuth" \
max_ttl=8760h # 1 year max TTL \
ttl=720h # 1 month default TTL \
no_store=false \
issuer_ref="$(vault read -field=default pki/config/issuers)"

# Issue a certificate for a specific OpenVPN user
vault write -format=json pki/issue/openvpn-client common_name="jon.doe" ttl="24h"
```

# Disclaimer
This document has been made with the help of NotbookLM
