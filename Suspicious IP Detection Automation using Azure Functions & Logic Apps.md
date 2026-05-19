
# Objective

To design and implement a cloud-native SOC automation workflow that:

- Accepts an IP address via HTTP request
- Checks IP reputation using VirusTotal API
- Extracts malicious detection count
- Automatically triggers an email alert if the IP is malicious
- Logs execution details for monitoring and analysis

## Architecture Flow

User / SIEM Alert  

Logic App (HTTP Trigger)  

Azure Function (CheckIP)  

VirusTotal API  

Return Malicious Count  

Condition Check  

Send Email Alert (if malicious)

## Azure Functions

Azure Functions is an event-driven compute service that:

- Runs code in response to triggers
- Supports multiple runtimes (Python, Node.js, etc.)
- Automatically scales
- Integrates with other Azure services
# Implementation Steps

## 1.Resource Group Creation

Created a dedicated resource group for project isolation.

## 2.Storage Account Creation

Storage account created for Function App backend.

```shell
az storage account create \
--name suspiciousipstorage12345 \
--location centralindia \
--resource-group SuspiciousIP-RG \
--sku Standard_LRS
```

## 3.Azure Function App Creation

Created Linux-based Function App with Python runtime.

```shell
az functionapp create \
--resource-group SuspiciousIP-RG \
--consumption-plan-location centralindia \
--runtime python \
--runtime-version 3.10 \
--functions-version 4 \
--name suspiciousipfunction12345 \
--storage-account suspiciousipstorage12345 \
--os-type Linux
```

## 4.Local Function Development

### Steps Performed:


- Initialized Python Function project
- Created HTTP Trigger function: `CheckIP`
- Set Authorization Level: Anonymous
- Installed required dependencies (`requests`)
- Configured VirusTotal API Key using environment variable
## Core Function Logic

### Input Format:


```json
{
  "ip": "8.8.8.8"
}
```

### Python Logic Summary:

- Receive HTTP request
- Extract IP address
- Send GET request to VirusTotal API
- Parse response JSON
- Extract `malicious` count
- Return structured JSON output

### Sample Response:


```json
{
  "ip": "8.8.8.8",
  "malicious_reports": 0
}
```


## 5.Azure Logic App Workflow

### Trigger:

**When an HTTP request is received**
### Action 1:

HTTP POST → Azure Function endpoint

### Action 2:



Condition check:

body('HTTP')?['malicious_reports'] > 0

### If True:

Send Email Alert

# Testing

Tested using curl:

```shell
curl -X POST "<LogicApp-HTTP-Trigger-URL>" \
-H "Content-Type: application/json" \
-d '{"ip":"8.8.8.8"}'
```

### Test Scenarios:
]
IP Address Expected Result

# Outcome

 Automated IP reputation checking  
 Real-time SOC alerting  
 Serverless cloud-native architecture  
 Integrated threat intelligence  
 Fully functional Logic App playbook

# Result

The Suspicious IP Detection system was successfully implemented using:

- Azure Functions
- Azure Logic Apps
- VirusTotal API
- Application Insights

The automation workflow executed correctly and demonstrated real-world SOC orchestration capabilities.