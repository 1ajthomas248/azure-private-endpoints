# LAB: AZURE PRIVATE ENDPOINTS

### OVERVIEW
This lab focuses on implementing Azure Private Endpoints to securely access Azure PaaS services without exposing them to the public internet. A Storage Account was configured with public network access fully disabled and integrated with a Private Endpoint and Private DNS. Access was validated from within the virtual network while all external access attempts were intentionally blocked.
The goal of this lab was to demonstrate enterprise-grade, zero-trust networking principles for Azure PaaS resources.

### ENVIRONMENT

Azure Services Used:

- Azure Virtual Network

- Azure Storage Account (Blob Storage)

- Azure Private Endpoint

- Azure Private DNS Zone

- Azure Virtual Machines (Linux / Ubuntu)

- Azure CLI

- Azure RBAC / SAS authentication

Virtual Network:

- VNet: vnet-enterprise-labs

- Region: East US

Subnets:

- subnet-web (VM workloads)

- default (used for private endpoint)

Virtual Machines:

- vm-web-01 (Ubuntu, internal access point)

- vm-web-02 (not directly used but part of environment)

Storage:

- Storage Account: storagenterprise

- Blob container: test

- Blob object: hello.txt

### ARCHITECTURE SUMMARY

Storage Account public network access disabled


Private Endpoint deployed into the VNet


Private DNS zone automatically created and linked


Storage access restricted to VNet-only traffic


Data access validated exclusively through internal VM


### STEPS PERFORMED

Step 1. Created an Azure Storage Account


- Region set to match the VNet


- Public network access explicitly disabled


- Connectivity restricted to Private Endpoint only

<img width="967" height="808" alt="Screenshot 2026-01-16 233459" src="https://github.com/user-attachments/assets/299e14f0-0677-4a39-aac1-d458ac23fba4" />

Step 2. Created a Private Endpoint for the Storage Account


- Target resource: Blob service


- Subnet: VNet internal subnet


- Integrated with Azure Private DNS


- Verified private IP assignment to the endpoint NIC

<img width="1009" height="861" alt="Screenshot 2026-01-16 233717" src="https://github.com/user-attachments/assets/a03e7062-6465-4b07-a874-65f74a8929c0" />

Step 3. Verified Private DNS Resolution

- From vm-web-01, confirmed that:
  - storagenterprise.blob.core.windows.net
  - resolved to a private 10.x.x.x address

<img width="2395" height="691" alt="Screenshot 2026-01-16 234254" src="https://github.com/user-attachments/assets/ec92ae81-5602-477d-a1fa-52798a0a595c" />

Step 4. Attempted Blob Upload via Azure Portal


- Upload attempt from the portal failed with 403


- Confirmed public and portal-based access was blocked as intended

<img width="1180" height="856" alt="Screenshot 2026-01-16 234807" src="https://github.com/user-attachments/assets/1f791fd9-c81a-4a7f-a693-fa1be43e869f" />

Step 5. Authenticated from vm-web-01 using Azure CLI


- Logged in with az login


- Encountered expected data-plane RBAC limitations


- Used a short-lived SAS token for controlled upload access

<img width="1115" height="445" alt="Screenshot 2026-01-17 001059" src="https://github.com/user-attachments/assets/3570e812-d233-48ec-9707-783859b03abf" />

Step 6. Uploaded Blob from Inside the VNet


- Successfully uploaded hello.txt to the test container


- Confirmed encryption at rest and private network routing

Step 7. Validated Internal Access


- Retrieved blob content from vm-web-01 using curl


- Confirmed successful access over private endpoint

<img width="1036" height="194" alt="Screenshot 2026-01-17 001251" src="https://github.com/user-attachments/assets/f004d5e0-6007-47aa-8685-b41937f02acc" />

Step 8. Validated External Access Denial


- Attempted blob access from local machine


- Received AuthorizationFailure (403)


- Confirmed zero public exposure

<img width="1110" height="225" alt="Screenshot 2026-01-17 001324" src="https://github.com/user-attachments/assets/929e32c5-19a7-4254-91dc-878a0336574f" />

### VALIDATION CHECKS

- Private DNS resolution returned private IPs only


- Blob upload succeeded only from VNet-resident VM


- Public and Azure Portal access attempts were denied


- Storage firewall and Private Endpoint enforcement verified


### LESSONS LEARNED

- Azure Private Endpoints restrict access to PaaS services at the network level, not just authentication


- Azure Portal does not automatically tunnel traffic through Private Endpoints


- Storage data-plane access requires explicit RBAC roles or SAS tokens


- Control plane permissions and data plane permissions are separate in Azure


- Private DNS integration is critical for seamless Private Endpoint usage


- Successful 403 errors from public access are a sign of correct hardening, not failure


### SECURITY TAKEAWAYS

- Eliminating public endpoints significantly reduces attack surface


- Private Endpoints are a core component of zero-trust Azure architectures


- Enterprise environments rely on internal workloads, not public clients, to access PaaS resources


- Proper validation includes confirming both successful internal access and failed external access


### FINAL OUTCOME
This lab successfully implemented and validated a secure, private-only access model for Azure Blob Storage using Private Endpoints and Private DNS. The storage account is inaccessible from the public internet while remaining fully functional for internal workloads, reflecting real-world enterprise cloud security practices.

