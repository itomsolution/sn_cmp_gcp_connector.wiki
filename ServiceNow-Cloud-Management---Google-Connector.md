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

## Compute
CreateNode: https://cloud.google.com/compute/docs/reference/rest/v1/instances/insert
GetSingleNode: https://cloud.google.com/compute/docs/reference/rest/v1/instances/get
StartNode: https://cloud.google.com/compute/docs/reference/rest/v1/instances/start
StopNode: https://cloud.google.com/compute/docs/reference/rest/v1/instances/stop
DeleteNode: https://cloud.google.com/compute/docs/reference/rest/v1/instances/delete

## Network: 
CreateNetwork: https://cloud.google.com/compute/docs/reference/rest/v1/networks/insert
DeleteNetwork: https://cloud.google.com/compute/docs/reference/rest/v1/networks/delete
GetNetwork: https://cloud.google.com/compute/docs/reference/rest/v1/networks/get

## Storage:
CreateDisk: https://cloud.google.com/compute/docs/reference/rest/v1/disks/insert
DeleteDisk: https://cloud.google.com/compute/docs/reference/rest/v1/disks/delete
GetDisk: https://cloud.google.com/compute/docs/reference/rest/v1/disks/get
CreateSnapshotFromDisk: https://cloud.google.com/compute/docs/reference/rest/v1/disks/createSnapshot
ResizeDisk: https://cloud.google.com/compute/docs/reference/rest/v1/disks/resize 

## Discovery:
ListRegions
ListAvailabilityZones
ListImages
ListHardwareTypes
ListNetwork
ListSubnet
ListNodes


 



  

