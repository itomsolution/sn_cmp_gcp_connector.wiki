# Abbreviations
GCP: Google Cloud Platform
CMP: Cloud Management Platform (ServiceNow)
  
# Overview
This connector provides automated provisioning of cloud resources in google cloud using ServiceNow Cloud Management Platform.

It uses Google REST APIs and Java SDKs for provisioning across different google cloud services e.g. Compute, Network, Storage.

# Authentication
Authentication to Google Cloud is done using a Google Cloud ServiceAccount and is based on OAUTH2. 
CMP requires below details in order to authenticate using a token.

Client Email (client_email)
Private Key (private_key)
Project Id (project_id)

# API Overview



  

