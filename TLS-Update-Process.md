# Overview

## Terms and Acronyms Used
| Term | Description |
| - | - |
| Secure Sockets Layer (SSL) | Previous standard for certificates and creating secure connections. Depreciated but SSL is still used to the updated protocol (TLS) and certificates |
| Transport Layer Security (TLS) | Current standard for establishing a secure connection to a user's browser (`https` protocol) | 
| CITZ Identity Management Solutions (IMS) | Team tasked with managing and generating certificates for sites owned by the Government of B.C. |
| Certification Authority (CA) | A trusted node that confirms the integrity of the public key value in a certificate |
| Certificate Signing Request (CSR) | An encoded file used as a public key to request certificates from a CA and connect certificates with a private key and distinguished name (DN) |

## Description
The `pims.gov.bc.ca` uses Transport Layer Security (TLS) to secure the connection in the user's browser. This is a requirement for the `https` protocol and a necessity for using this custom URL for the application. 

The TLS certificate expires every 6 months and must be renewed with its provider then updated in the configuration for the relevant OpenShift route.

## Requirements
1. The OpenShift command line (`oc`) is installed locally. See the documentation on DevHub on how to [install the oc command line tool](https://developer.gov.bc.ca/docs/default/component/platform-developer-docs/docs/openshift-projects-and-access/install-the-oc-command-line-tool/)
2. Login to OpenShift with `oc login` 
   - Use the dropdown at the top right of the page (should be stemming from your email address.) 
   - Select 'Copy login command' -> Developer Login -> Display Token -> copy the terminal login command (starts with `oc login`)
   - Paste into terminal of your choosing.

## Reviewing Existing Certificates

You can use your browser to view the current status of the TLS certificate. This process depends on your browser, but it often starts by clicking on the lock icon in your browser's address bar. Among other properties, you can view the issue and expiry dates.

![image](https://github.com/user-attachments/assets/80b6b8af-32f9-406d-89b7-5765bdcb1bec)

# Determining Starting Point

Use the following information to know what steps to follow to refresh the `TLS` certificates for `pims.goc.bc.ca`. 

> [!NOTE]
> Typically this process will begin about a month from the certificate's expiry date. The CITZ IMB Technical Services team will be notified by CITZ IMS. Once it's confirmed that a renewed certificate is required, they will forward the newly generated certificate files to the PIMS team contact.

If you have landed on this page because:
- You were assigned a ticket for this work but have no files or other information
  - Start with section [Requesting New Certificates](#requesting-new-certificates)
  - Then once you have received the new certificate files continue with [Steps to Rotate Certifications](#steps-to-rotate-certifications)
- You have been provided `.pem` and/or `.txt` files and need to apply them 
  - Go to section [Steps to Rotate Certifications](#steps-to-rotate-certifications)

# Requesting New Certificates

<details>

<summary>Expand for Instructions on Requesting a TLS Refresh</summary>

## Requirements
- `OpenSSL` is installed locally. 
  - This is included in Apple devices. 
  - If you are using a Windows environment for this process you may need to install `OpenSSL`.
- The IMS team requires My Service Centre requests for this work. They will have to be created before sending the `.csr` file. 
  - If the tickets do not already exist (or if you are unsure if they exist) contact the CITZ IMB Technical Services Team `<CITZIMBTechServ@gov.bc.ca>`. 

## 1. Set up Local Folders

In a local directory create a nested folder structure mimicking the following structure:

```
|- ssl-cert-refresh-<month>-<day>
   |- backup
```

This can be completed by running the following commands (remember to change `<month>` and `<day>`):

```
mkdir ssl-cert-refresh-<month>-<day>

cd ssl-cert-refresh-<month>-<day>

mkdir backup

cd backup
```

## 2. Download & Backup Previous Certificates 

2.1. Log into [OpenShift Silver cluster](https://console.apps.silver.devops.gov.bc.ca) on a browser and use the `copy login command` to log in with a terminal.

2.2. The certificates for PIMS are only used for the prod namespace. 
  - Use `oc project <projectname>` to switch to the correct namespace.

2.3. There is only one route that uses the certificates `pims-app`. This is the route we can use for the following commands.

2.4. While in the `backup` directory (and logged into `oc`) paste the following in:

```
// To get existing Certificate:
oc get route pims-app -n 354028-prod -o jsonpath='{.spec.tls.certificate}' > route.crt

// To get existing caCertificate:
oc get route pims-app -n 354028-prod -o jsonpath='{.spec.tls.caCertificate}' > caCert.crt

// To get existing Private Key:
oc get route pims-app -n 354028-prod -o jsonpath='{.spec.tls.key}' > private.key
```

This will download the three certificate files and save them locally.

## 3. Inspect the Current Certificate

Get information from the files we backed up in the previous step. This will be used when requesting the new certificates and to double check the request we create. 

The most important details are the `Subject`, `Issuer`, and `Subject Alternative Names (SANs)`. Run the following and take note of the output:

```
// To get existing Subject and Issuer:
openssl x509 -in route.crt -noout -subject -issuer


// To get existing Subject Alternative Names:
openssl x509 -in route.crt -noout -text | grep -A2 "Subject Alternative Name"
```

## 4. Generate a CSR

Navigate to the parent directory `ssl-cert-refresh-<month>-<day>`. Can be done with `cd ..`

Run the following command
- Review the information to ensure it matches what we gathered from the backed up files
- PIMS has a vanity URL for the production site (and only the production site) that should be the only URL required. 

```
openssl req -nodes -newkey rsa:2048 -keyout myserver.key -out server.csr -addext "subjectAltName=DNS:pims.gov.bc.ca, DNS:www.pims.gov.bc.ca"
```

This process will spur additional questions. Use the following (and the information copied from the previous certificates) to fill the rest of the form

| Requested | Paste | Notes |
| - | - | - |
| Country Name (2 letter code) :[AU] | CA | |
| State or Province Name (full name) :[Some-State] | British Columbia | |
| Locality Name (eg, city): [] | Victoria | |
| Organization Name (eg, company) :[Internet Widgits Pty Ltd] | Government of the Province of British Columbia | |
| Organizational Unit Name (eg, section): [] | | leave it blank |
| Common Name (eg, YOUR name): | pims.gov.bc.ca | |
| Email Address []: | | leave it blank |
| A challenge password []: | | leave it blank | 
| An optional company name []: | | leave it blank |

</br>
Once finished this command create two new files:

- `server.csr`
  - This will be sent to IMS team
- `myserver.key`
  - Private key (keep secure)
  - Used when updating the certificates

## 5. Verify the CSR

Check the `.csr` file generated against the information collected in step 3 of this section. Noting that the `Issuer` will not be set at this point and cant be checked. 

```
// to get the Subject:
openssl req -in server.csr -noout -subject

// to get the Subject Alternative Names:
openssl req -in server.csr -noout -text | grep -A2 "Subject Alternative Name"
```

If the information matches we are ready for the final step of this section.

## 6. Send Request

Send the `server.csr` file to the CITZ IMS team `<IMS@gov.bc.ca>`. They will typically reply in 1-2 days.

> [!NOTE]
> Documentation (and the email from the CITZ IMS team) will list various files with differing names and file types. `.pem` files are encoded, but can be viewed as plain text. Use the following table to align files and understand what they are.

| Description | Naming Pattern | Received | From Other Documentation |
| - | - | - | - |
| Server Certificate | `<domain>.pem` | `pims.gov.bc.ca.pem` | Server certificate/ `.pem` file |
| CA Certificate | `OV TLS CA 2.<pem\|txt>` | `Entrust OV TLS Issuing RSA CA 2.pem` | `TLSChain.txt` |
| Root Certificate | `Sectigo Public Server Root.<pem\|txt>` | `Sectigo Public Server Authentication Root R46.pem` | `TLSRoot.txt` |
| User Trusted Root | `User Trusted Root.<pem\|txt>` | `USERTrust RSA Certification Authority.pem` | `TrustedRoot.txt` |

</details>
<br/>

# Steps to Rotate Certifications

## 1. Verify New Certificates
At this point you should have the following files:
- Server Certificate
  - Usually named something similar to `pims.gov.bc.ca.<pem|txt>`
- CA Certificate
  - Usually named something similar to `OV TLS CA 2.<pem|txt>`
- Root Certificate
  - Usually named something similar to `Sectigo Public Server Root.<pem|txt>`
- Private Key
  - A `.key` file
  - Usually named either `pims.gov.bc.ca.key` or `myserver.key`
  - If you created the CSR as a part of the steps in [Requesting New Certificates](#requesting-new-certificates)
    - this file was generated in step 4
  - If you didn't create the CSR you may have to specifically request that this is generated/sent
- User Trusted Root
  - Usually named something similar to `User Trusted Root.<pem|txt>`
  - This is not required for PIMS
  - Attempting to include may break the certificate chain

Sometimes the CA Certificate and Root Certificate are pre-combined into a TLS Certificate Chain file. Usually this will be named something similar to `ca-chain.<pem|txt>` or `TLSChain.txt`. 
If the files are not already combined use the following command to combine them.

```
// General command
cat "<CA Certificate>.txt" "<Root Certificate>.txt" > ca-chain.crt

// Example with file names from most recent refresh
cat "Entrust OV TLS Issuing RSA CA 2.pem" "Sectigo Public Server Authentication Root R46.pem" > ca-chain.crt 
```

The file generated (`ca-chain.crt`) can be used as the TLS Certificate Chain file.

## 2. Backup/Download Current Configuration
The Route in OpenShift that allows for external access to the `react-app` service is titled `pims-app`. If you need to inspect it with the UI, log in to OpenShift in your browser, enter the production namespace, use Administrator view, and find it under Networking > Routes in the side menu.

Log in to the OpenShift CLI using the `copy login command` steps above.

Ensure you are in the correct namespace for PIMS production. Use `oc project <namespace>` if required.

Run the following command to download a copy of the current route configuration.

`oc get route pims-app -o yaml > pims-app.yaml`

Make a copy of this configuration. This way, we have the previous configuration if something goes wrong with the following steps.

`cp pims-app.yaml pims-app.yaml.bak`

## 3. Updating the Configuration File
In the `pims-app.yaml` file you downloaded, you should see three fields under the `tls` heading.

Take the contents of your new certificate files and replace these values in the `pims-app.yaml` file according to this table:

|File|Field|
|---|---|
|Server Certificate|certificate|
|Private Key|key|
|TLS Certificate Chain|caCertificate|

You can start each field with the `|-` syntax to indicate that you're entering a multi-line value.

For example:
```yaml
certificate: |-
  -----BEGIN CERTIFICATE-----
  [ ... ]
  -----END CERTIFICATE-----
```

## 4. Test New Configuration
Once the new certificate has been copied and pasted into the `.yaml` file, save it, then do a dry run using the following command:

`oc apply -f pims-app.yaml --dry-run=client`

If the dry run was successful, you should see the following with no errors:

`route.route.openshift.io/pims-app configured (dry run)`

As long as there are no errors continue to the next step. 

## 5. Apply New Configuration
Wait until after hours (and not on a Friday) to ensure that no users are affected. The switch should take a minute or two at most, but give yourself some extra time in case you need to reapply the old configuration file.

Apply the new `.yaml` which will update the route in OpenShift:

`oc apply -f pims-app.yaml`

If the process was successful, you will see an output similar to below:

`route.route.openshift.io/pims-app configured`

## 6. Validate Success
### Manual Checks
Please check the live site [PIMS Production](pims.gov.bc.ca) after making this update. 

- If there was an issue with the certificate, you may receive a warning when visiting `pims.gov.bc.ca`, or you may be blocked entirely.
- You should be able to inspect the certificate the same way as mentioned in the Description section, and it should contain the new expiry dates.

### SSL Server Test

Test the domain and subdomain against the ssl test by Qualys. [SSL Server Test](https://www.ssllabs.com/ssltest/) (Powered by Qualys SSL Labs). You will be prompted to enter the domain name -> `pims.gov.bc.ca`. 

If the certificates are well applied you should see an output score of `A+`

### Errors

Make note of the errors hit. 

The previous certificate should still be valid (assuming this process is completed in advance). Use the backup you created in step [#2](#2-backupdownload-current-configuration) to restore functionality until the issue can be resolved.

`oc apply -f <backup config file>`

Rerun the steps from [# 6](#6-validate-success) above to ensure the site is working. 
Leave it and either try again later or request for help from a DevOps resource. 


## 7. House Keeping

Update any steps on this page that don't reflect your experience. 

Create a new ticket on the PIMS Jira. 
