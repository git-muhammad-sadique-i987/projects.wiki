> [!NOTE]
> **Lab build.** The scenario and company name come from a guided lab environment. The implementation, the screenshots and the write-up are mine.

## Securely Connect to Your Azure Network

In today's cloud-first environment, secure remote access to resources is paramount. Point-to-Site (P2S) VPN provides a robust solution, enabling individual client machines to establish secure connections with an Azure Virtual Network. This article walks you through the implementation of a P2S VPN connection on Azure, addressing a common scenario where an on-premises user needs secure access to a virtual network in the cloud. Consider the case of Cha-Ching Credit Union, a local bank requiring a secure link between an on-premises user virtual machine and their server virtual network hosted in Azure. The solution involves deploying an Azure VPN Gateway and configuring a Point-to-Site VPN connection.
![Screen_Shot_2022-02-17_at_10 21 51_AM](https://github.com/user-attachments/assets/083801e7-548e-4d1f-82d1-46e9e6e471b6)

## Prerequisites

Before proceeding, ensure you have an active Azure subscription and access to the Azure portal. Furthermore, a pre-configured Azure Virtual Network is necessary, along with a user virtual machine that will act as the "on-premises" client. It's important to note that the creation of the Azure VPN Gateway resource can take between 30 to 45 minutes due to the infrastructure provisioning required for this highly available service.

## Generating Self-Signed Certificates

Establishing a P2S VPN connection using self-signed certificates involves generating both a root certificate and a client certificate. The root certificate serves as the foundation of trust, while the client certificate is used to authenticate the connecting user.

### A. Connect to the User VM

- Establish a connection to the designated user virtual machine.
- Use Remote Desktop Connection (RDP) with the public IP address and provided credentials for `user-vm`.
- Access the Azure portal and related documentation in an incognito or private browser window to avoid credential conflicts and ensure you are in the correct lab environment.

### B. Generate the Root Certificate

The root certificate authority is essential for validating the client certificates. On the `user-vm`, launch PowerShell and execute the following command to create a self-signed root certificate:

PowerShell

```
$cert = New-SelfSignedCertificate -Type Custom -KeySpec Signature `
-Subject "CN=P2SRootCert" -KeyExportPolicy Exportable `
-HashAlgorithm sha256 -KeyLength 2048 `
-CertStoreLocation "Cert:\\CurrentUser\\My" -KeyUsageProperty Sign -KeyUsage CertSign
```

- Utilizes the `New-SelfSignedCertificate` cmdlet with specific parameters to define the root certificate's characteristics.
- The `-Type Custom` parameter allows for detailed control over certificate properties.
- The `-KeySpec Signature` parameter designates the key for digital signature use.
- The `-Subject "CN=P2SRootCert"` sets the certificate's distinguished name for identification.
- The `-KeyExportPolicy Exportable` parameter enables the private key to be exported for client certificate signing.
- The `-HashAlgorithm sha256` parameter ensures the use of the secure SHA256 hashing algorithm.
- The `-KeyLength 2048` parameter specifies a strong 2048-bit encryption key.
- The `-CertStoreLocation "Cert:\CurrentUser\My"` parameter stores the certificate in the current user's personal certificate store.
- The `-KeyUsageProperty Sign` and `-KeyUsage CertSign` parameters indicate the certificate is intended for digital signing and signing other certificates.

### C. Generate the Client Certificate

With the root certificate created, the next step is to generate a client certificate that is signed by this root certificate. In the same PowerShell session on the `user-vm`, execute the following command:

PowerShell

```
New-SelfSignedCertificate -Type Custom -DnsName P2SChildCert -KeySpec Signature `
-Subject "CN=P2SChildCert" -KeyExportPolicy Exportable `
-HashAlgorithm sha256 -KeyLength 2048 `
-CertStoreLocation "Cert:\\CurrentUser\\My" `
-Signer $cert -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2")
```

- Uses New-SelfSignedCertificate with similar parameters as before.
- The -DnsName P2SChildCert parameter specifies a DNS name for the client certificate.
- The -Signer $cert parameter ensures the client certificate is signed by the previously created root certificate, establishing a chain of trust.
- The -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2") parameter sets the Extended Key Usage (EKU) to Client Authentication (OID 1.3.6.1.5.5.7.3.2).
- This EKU extension informs the VPN gateway of the certificate's intended use, ensuring it is used for verifying the VPN client's identity.

## Exporting and Uploading the Root Certificate

To enable the Azure VPN Gateway to trust the client certificates, the public key of the root certificate needs to be exported and uploaded to the gateway.

### A. Export the Root Certificate Public Key

- Open Certificate Manager on the user-vm by searching for "Manage user certificates" in the Windows Start menu.
- Navigate to the "Personal" folder, then to the "Certificates" folder.
- Locate the "P2SRootCert" certificate, right-click it, select "All Tasks", and choose "Export".
- In the Certificate Export Wizard, click "Next".
- Select "No, do not export the private key" and click "Next".
- Choose "Base-64 encoded X.509 (.CER)" as the export format and click "Next".
- In the "Save As" window, browse to the Desktop, enter "publickey" as the file name, and click "Save".
- Click "Next" and then "Finish" to complete the export process.
- A pop-up will confirm the successful export of the certificate.
![export_cert P2SRoot](https://github.com/user-attachments/assets/fc3d5ddf-c1f6-4692-b82f-17180bbb645e)

### B. Copy the Public Key

- Go to the Desktop on the `user-vm` and locate the "publickey.cer" file.
- Right-click the file, select "Open with...", and choose Notepad.
- Copy the entire content of the file, including the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines.
- Keeping these markers is essential for the Azure VPN gateway to correctly interpret the certificate data.
<img width="648" alt="P2SRootCertBase64" src="https://github.com/user-attachments/assets/82e12ff1-9aa9-452f-8267-00a9b8cc81fd" />

### C. Paste the Public Certificate Data on the VPN Gateway

- In the Azure portal, select the `virtualNetworkGateway` resource.
- Navigate to "Point-to-site configuration" under the "Settings" menu.
- In the "Root certificates" section, enter a descriptive name (e.g., "p2spublickey") in the "Name" field.
- Paste the copied public key into the "Public certificate data" field.
- Click "Save" at the top of the page to apply the changes.
- Multiple root certificates can be added, enabling flexible client access management and support for different certificate authorities.
<img width="955" alt="Add Pubkey to VPN Gateway" src="https://github.com/user-attachments/assets/287b643f-f60b-4c40-8496-53c28bd7023a" />

## Downloading and Installing the VPN Client

- After saving the root certificate information on the VPN Gateway, the "Download VPN client" option becomes available.
- Clicking "Download VPN client" initiates the generation of configuration and installation files, which may take some time.
- The downloaded file is named virtualNetworkGateway.zip.
- Extract the contents of the zip file.
- Copy the extracted virtualNetworkGateway folder to the desktop of the user-vm.
- Inside the folder, navigate to WindowsAmd64 and double-click VpnClientSetupAmd64.exe to start the VPN client installation.
- Approve the security warning pop-up by clicking "Yes" to proceed with installation.
- A Command Prompt window may briefly appear, indicating network configurations are being set up.
- The VPN client configuration package is essential, as it contains settings specific to the VPN gateway and root certificate, enabling seamless connection.

## Testing Connectivity

With the VPN client installed, you can now test the connectivity to the Azure Virtual Network.

### A. Connect to the VPN

- Click the Network icon in the Windows taskbar on the `user-vm`.
- Select the `servervnet` option from the list of available networks and click "Connect".
- If prompted by an "Azure VPN" pop-up, click "Connect" again.
- On the `servervnet` pop-up, click "Continue".
- Expect possible temporary disconnection or disruption of your Remote Desktop session as the VPN connection is established and network traffic is rerouted.
<img width="955" alt="Connect to VPN" src="https://github.com/user-attachments/assets/12c0b46c-bc1d-4ad6-8116-3356bb2683d7" />
<img width="956" alt="VPN Connected" src="https://github.com/user-attachments/assets/0da88376-9fbe-430c-b748-fc0c23b8e582" />

### B. Ping the Server VM

- To verify the VPN connection, attempt to ping the private IP address of the `server-vm`.
- In the Azure portal, locate the resource group and select the `servernic` resource.
- On the `servernic` "Overview" page, note or copy its private IP address (e.g., `10.1.0.4`).
- Alternatively, the private IP address may be provided directly for the `server-vm` on the lab page.
- On the `user-vm`, open PowerShell and run `ping 10.1.0.4`.
- Receiving replies from this IP address indicates that the P2S VPN connection is successfully established and confirms network connectivity between the user VM and the server VM within the Azure Virtual Network.
<img width="452" alt="Ping Succeed" src="https://github.com/user-attachments/assets/1e203615-12cd-4b78-8d54-ee6901eb86f1" />

## Security Considerations and Best Practices

- Secure the private keys of generated certificates, as they are essential for authentication.
- Use strong passwords for both the user VM and the Azure portal.
- Consider using Azure Active Directory (Azure AD) authentication for P2S VPN connections to enable centralized identity management.
- Leverage Azure AD features such as multi-factor authentication and conditional access policies for enhanced security.
- Implement Network Security Groups (NSGs) to control network traffic and enforce the principle of least privilege.
- Regularly review and update certificates to maintain the security and integrity of the VPN connection.

## Concluding thoughts

This article offers a step-by-step guide to creating a Point-to-Site VPN connection on Azure with self-signed certificates, enabling secure remote access for individual clients to your Azure Virtual Network. P2S VPN is essential for organizations needing secure connectivity for remote workers or specific on-premises users. Further exploring Azure’s advanced networking and security features will enhance your ability to implement secure, scalable cloud solutions.

## Want to Deep Dive Into ? Listen to the Podcast 🎙
https://soundcloud.com/sddi-khan/azure-p2s-vpn-your-secure?si=5f550a35c9c94fb7a39504322c3ec57a&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing
