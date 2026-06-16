# Requirements

The OpenShift command line (oc) is installed locally. See the documentation on DevHub on how to [install the oc command line tool](https://developer.gov.bc.ca/docs/default/component/platform-developer-docs/docs/openshift-projects-and-access/install-the-oc-command-line-tool/)

# Description
The `pims.gov.bc.ca` uses Transport Layer Security (TLS) to secure the connection in the user's browser. This is a requirement for the `https` protocol and a necessity for using this custom URL for the application. 

> [!TIP]
> TLS is the upgraded version of Secure Sockets Layer (SSL) that fixes existing SSL vulnerabilities.
> All versions of SSL are now deprecated. There are many sources that will use some variation of TLS/SSL to refer to the updated TLS protocol and TLS certificates. 

The TLS certificate expires yearly and must be renewed with its provider then updated in the configuration for the relevant OpenShift route.

You can use your browser to view the current status of the TLS certificate. This process depends on your browser, but it often starts by clicking on the lock icon in your browser's address bar. Among other properties, you can view the issue and expiry dates.

![image](https://github.com/user-attachments/assets/80b6b8af-32f9-406d-89b7-5765bdcb1bec)

# Requesting New Certificates

Typically the process would start with [Steps to Rotate Certifications](Steps-to-Rotate-Certifications) and the developer would be provided with the new TLS certificates from the start. If that is not the case follow the steps in this section. Once complete and the new certificates are provided move onto the next section. 

<details>

<summary>Expand for Details on Requesting a TLS Refresh</summary>

## Requirements

`OpenSSL` is installed locally. This is included in Apple devices. If you are using a Windows environment for this process you may need to install `OpenSSL`.

## 1. Back up Old Certs

In a local directory create a nested folder structure mimicking the following:

```
|- ssl-cert-refresh-<month>-<day>
   |- backup-certs
```

This can be completed by running the following commands (remember to change `<month>` and `<day>`):

```
mkdir ssl-cert-refresh-<month>-<day>
cd ssl-cert-refresh-<month>-<day>
mkdir backup-certs
cd backup-certs
```

## 2. Download Previous Certificates 

Log into [OpenShift Silver cluster](https://console.apps.silver.devops.gov.bc.ca). Use the dropdown at the top right of the page (should be stemming from your email address.) Select 'Copy login command' -> Developer -> Display Token -> copy the terminal login command (starts with `oc login`) -> paste into terminal of your choosing.

The certificates for PIMS are only used for the prod namespace. Use `oc project <projectname>` to switch to the correct namespace.

There is only one route that uses the certificates `pims-app`. This is the route we can use for the following commands.

While in the `backup-certs` directory (and logged into `oc`) paste the following in (one line at a time):

```
Certificate:
oc get route pims-app -n 354028-prod -o jsonpath='{.spec.tls.certificate}' > route.crt

caCertificate:
oc get route pims-app -n 354028-prod -o jsonpath='{.spec.tls.caCertificate}' > caCert.crt

Private Key:
oc get route pims-app -n 354028-prod -o jsonpath='{.spec.tls.key}' > private.key
```

This will download the three certificate files and save them to the directory we created as `route.crt`, `caCert.crt`, and `private.key`. 

## 3. Inspect the Current Certificate

Take note of the information from the commands below. This can be used to verify information before requesting the new certificates. The most important details are the `Subject`, `Issuer`, and `Subject Alternative Names (SANs)`. Run the following lines (one at a time):

Subject and Issuer:
```
openssl x509 -in route.crt -noout -subject -issuer
```

Subject Alternative Names:
```
openssl x509 -in route.crt -noout -text | grep -A2 "Subject Alternative Name"
```

## 4. Generate a CSR

Navigate to the parent directory `ssl-cert-refresh-<month>-<day>`. Can be done with `cd ..`

Review before running the following `req` command. Because PIMS only uses a vanity URL for the production site we only need to include that URL. 

```
openssl req -nodes -newkey rsa:2048 -keyout myserver.key -out server.csr -addext "subjectAltName=DNS:pims.gov.bc.ca, DNS:www.pims.gov.bc.ca"
```

This process will spur additional questions. Use the following to fill the rest of the form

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

Once finished this will create two new files:

- server.csr
  - This will be sent to IMS team
- myserver.key
  - Private key (keep secure)

## 5. Verify the CSR

Check the `.csr` file generated against the information collected in step 3 of this section. Noting that the `Issuer` will not be set at this point and cant be checked. 

Subject:
```
openssl req -in server.csr -noout -subject
```

Subject Alternative Names:
```
openssl req -in server.csr -noout -text | grep -A2 "Subject Alternative Name"
```

If the information matches we are ready for the final step of this section.

## 6. Send Request

Send the `server.csr` file to the CITS IMS team `<IMS@gov.bc.ca>`. 

Note that the IMS team requires My Service Centre requests for this will have to be created already. If they are not contact the CITZ IMB Technical Services Team `<CITZIMBTechServ@gov.bc.ca>`. 

<br/>

</details>

<br/>

# Steps to Rotate Certifications
## 1. Expiry Notification
This process will begin about a month from the certificate's expiry date. The CITZ IMB Technical Services team will be notified by CITZ Identity Management Solutions. Once it's confirmed that a renewed certificate is required, they will forward the newly generated certificate files to the PIMS team contact.

These files should include:
- pims.gov.bc.ca.txt
- pims.gov.bc.ca.key (may have to specifically request that this is generated)
- TLSChain.txt
- TLSRoot.txt (not used)
- TrustedRoot.txt (not used)

## 2. Backup/Download Original Configuration
The Route in OpenShift that allows for external access to the `react-app` service is titled `pims-app`. If you need to inspect it with the UI, log in to OpenShift in your browser, enter the production namespace, use Administrator view, and find it under Networking > Routes in the side menu.

Log in to the OpenShift CLI. You can find this command with your temporary token after logging in to the [OpenShift portal](https://console.apps.silver.devops.gov.bc.ca/) and clicking your email at the top right, followed by *Copy login command*.

Once logged in and in the correct namespace, run the following command to download a copy of the current route configuration.

`oc get route pims-app -o yaml > pims-app.yaml`

Please consider making a copy of this configuration. This way, we have the previous configuration if something goes wrong with the following steps.

`cp pims-app.yaml pims-app.yaml.bak`

## 3. Updating the Configuration File
In the `pims-app.yaml` file you downloaded, you should see three fields under the `tls` heading.

Take the contents of your new certificate files and replace these values in the `pims-app.yaml` file according to this table:

|File|Field|
|---|---|
|pims.gov.bc.ca.txt|certificate|
|pims.gov.bc.ca.key|key|
|TLSChain.txt|caCertificate|

You can start each field with the `|-` syntax to indicate that you're entering a multi-line value.

For example:
```yaml
certificate: |-
  -----BEGIN CERTIFICATE-----
  [ ... ]
  -----END CERTIFICATE-----
```

## 4. Apply New Configuration
Once the new certificate has been copied and pasted into the `.yaml` file, save it, then do a dry run using the following command:

`oc apply -f pims-app.yaml --dry-run=client`

If the dry run was successful, you should see the following with no errors:

`route.route.openshift.io/pims-app configured (dry run)`

As long as there are no errors, apply the new `.yaml` which will update the route in OpenShift:

`oc apply -f pims-app.yaml`

If the process was successful, you will see an output similar to below:

`route.route.openshift.io/pims-app configured`

## 5. Validate Success
Please check the live site after making this update. 

If there was an issue with the certificate, you may receive a warning when visiting `pims.gov.bc.ca`, or you may be blocked entirely.

You should be able to inspect the certificate the same way as mentioned in the Description section, and it should contain the new expiry dates.

The previous certificate should still be valid assuming this process is completed in advance. Use the backup you created in step #2 to restore functionality until the issue can be resolved.

