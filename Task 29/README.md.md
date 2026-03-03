# Serverless + Event Driven Architecture (AWS + Azure)

## Objective

Implement an event-driven serverless architecture using: - Storage
Triggers - Serverless Compute - Managed NoSQL Databases - Logging &
Monitoring

This lab demonstrates real-world event-driven design patterns across AWS
and Azure.

------------------------------------------------------------------------

# PART 1 -- AWS Implementation

## Architecture Flow (AWS)

User Upload → S3 Bucket → Lambda Trigger → DynamoDB → CloudWatch Logs

------------------------------------------------------------------------

## Step 1: Create an S3 Bucket

1.  Go to AWS Console → S3
2.  Click "Create Bucket"
3.  Provide unique bucket name
4.  Keep default settings (or enable versioning if required)
5.  Create bucket

------------------------------------------------------------------------

## Step 2: Create Lambda Function with IAM Role

1.  Go to AWS Lambda → Create Function
2.  Choose "Author from scratch"
3.  Runtime: Python 3.x
4.  Create new IAM Role with:
    -   AmazonS3ReadOnlyAccess
    -   AmazonDynamoDBFullAccess
    -   CloudWatchLogsFullAccess

------------------------------------------------------------------------

## Step 3: Configure S3 Upload Trigger

1.  Open Lambda → Configuration → Triggers
2.  Add Trigger → S3
3.  Select bucket
4.  Event Type: PUT (Object Created)
5.  Save configuration

------------------------------------------------------------------------

## Step 4: Write Lambda Code to Store Data in DynamoDB

Create DynamoDB Table: - Table Name: FileUploads - Primary Key: fileName
(String)

Sample Lambda Code (Python):

import json import boto3

dynamodb = boto3.resource('dynamodb') table =
dynamodb.Table('FileUploads')

def lambda_handler(event, context): for record in event\['Records'\]:
file_name = record\['s3'\]\['object'\]\['key'\]

        table.put_item(
            Item={
                'fileName': file_name,
                'status': 'Uploaded'
            }
        )
        
    return {
        'statusCode': 200,
        'body': json.dumps('File processed successfully')
    }

------------------------------------------------------------------------

## Step 5: Enable CloudWatch Logs

1.  Open CloudWatch → Log Groups
2.  Verify Lambda log group exists
3.  Upload file to S3
4.  Confirm execution logs are generated

------------------------------------------------------------------------

# PART 2 -- Azure Implementation

## Architecture Flow (Azure)

User Upload → Azure Blob Storage → Azure Function (Blob Trigger) →
Cosmos DB → Monitor Logs

------------------------------------------------------------------------

## Step 6: Create Azure Storage Account (Blob)

1.  Azure Portal → Storage Accounts → Create
2.  Choose Resource Group
3.  Enable Blob Storage
4.  Create a container (e.g., uploads)

------------------------------------------------------------------------

## Step 7: Create Azure Function with Blob Trigger

1.  Azure Portal → Function App → Create
2.  Runtime: Python or C#
3.  Create new Function → Blob Trigger
4.  Bind to:
    -   Storage Account
    -   Container: uploads

------------------------------------------------------------------------

## Step 8: Create Cosmos DB Database

1.  Azure Portal → Cosmos DB → Create
2.  API: Core (SQL)
3.  Create Database:
    -   Database Name: FileDB
    -   Container Name: UploadLogs
    -   Partition Key: /fileName

------------------------------------------------------------------------

## Step 9: Connect Azure Function Output to Cosmos DB

Inside Function Code:

from azure.cosmos import CosmosClient import logging import os

def main(myblob): logging.info(f"Blob trigger processed file")

    endpoint = os.environ['COSMOS_ENDPOINT']
    key = os.environ['COSMOS_KEY']

    client = CosmosClient(endpoint, key)
    database = client.get_database_client('FileDB')
    container = database.get_container_client('UploadLogs')

    container.create_item({
        'id': myblob.name,
        'fileName': myblob.name,
        'status': 'Uploaded'
    })

Add Environment Variables: - COSMOS_ENDPOINT - COSMOS_KEY

------------------------------------------------------------------------

## Step 10: Test and Verification

AWS: 1. Upload file to S3 bucket 2. Verify: - Lambda executed - Entry
created in DynamoDB - Logs visible in CloudWatch

Azure: 1. Upload file to Blob container 2. Verify: - Azure Function
triggered - Entry created in Cosmos DB - Logs available in Monitor

------------------------------------------------------------------------

# Complete Traffic Flow Diagram

AWS Flow: User → S3 → Lambda → DynamoDB → CloudWatch

Azure Flow: User → Blob Storage → Azure Function → Cosmos DB → Monitor

------------------------------------------------------------------------

# Expected Outcome

✔ Fully event-driven architecture\
✔ Automatic serverless execution\
✔ No server management required\
✔ Managed NoSQL database integration\
✔ Monitoring and logging enabled

------------------------------------------------------------------------

# Key Concepts Demonstrated

-   Event-Driven Architecture
-   Serverless Computing
-   Managed Database Services
-   IAM & Role-Based Access Control
-   Cloud Monitoring & Logging
-   Cross-Cloud Implementation (AWS + Azure)

------------------------------------------------------------------------

# Conclusion

This lab demonstrates how modern cloud-native architectures use
event-driven serverless services to build scalable, secure, and
cost-efficient systems across AWS and Azure platforms.
