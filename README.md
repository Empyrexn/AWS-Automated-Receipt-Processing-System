# Automated AWS Receipt Processing System

## Overview

This project focuses on **automating receipt processing** using **AWS serverless and AI-powered services**.  
Manual receipt handling can be slow, prone to errors, and hard to scale. This system automatically extracts structured data from uploaded receipts and stores it for efficient record-keeping and auditing.

### Key Highlights
- **Real-time automation:** Processes new receipts immediately upon upload.
- **Scalable architecture:** Fully serverless—no infrastructure management required.
- **AI-powered extraction:** Uses Amazon Textract for OCR-based text extraction.
- **Integrated notifications:** Automatically sends processed results via email.

The architecture consists of the following layers:

| Layer | AWS Service | Description |
|--------|--------------|-------------|
| **Storage Layer** | Amazon S3 | Stores uploaded receipt images and PDFs |
| **Processing Layer** | Amazon Textract | Extracts text and structured data using OCR |
| **Database Layer** | Amazon DynamoDB | Stores structured receipt data |
| **Notification System** | Amazon SES | Sends email alerts with extracted receipt details |
| **Compute Layer** | AWS Lambda | Automates workflow and coordinates between services |

---

## Architecture Diagram

![Automated AWS Receipt Processing System](https://github.com/user-attachments/assets/3cb0bd8d-dbbd-44b8-8658-65cad6ae47ba)

*Figure 1: Serverless architecture showing automated data extraction, storage, and notification flow using AWS Lambda, S3, Textract, DynamoDB, and SES.*

### Workflow Description
1. The user uploads a receipt to the **Amazon S3** bucket.  
2. The S3 upload event **triggers an AWS Lambda** function.  
3. Lambda invokes **Amazon Textract** to extract structured data from the uploaded receipt.  
4. Textract returns the extracted text and key-value data to Lambda.  
5. Lambda processes and stores this data into **Amazon DynamoDB**.  
6. Lambda uses **Amazon SES** to send an email notification containing the processed receipt details.

---

## AWS Services Used

### 1. Amazon S3
- **Purpose:** Acts as the data ingestion and storage layer.  
- **Function:** Stores uploaded receipt images and PDFs.  
- **Integration:** Triggers AWS Lambda upon each new upload.

### 2. AWS Lambda
- **Purpose:** Core compute service that automates and orchestrates the entire workflow.  
- **Function:**  
  - Processes new receipts in real time.  
  - Calls Amazon Textract to extract text.  
  - Writes extracted data into DynamoDB.  
  - Sends notifications via SES.  
- **Security:** Configured with IAM roles granting limited permissions to required services.

### 3. Amazon Textract
- **Purpose:** AI-powered OCR service that extracts text and key-value pairs from images and PDFs.  
- **Function:** Identifies structured fields like `Date`, `Vendor`, `Amount`, and `Items`.  
- **Output:** Returns data in structured format to Lambda for further processing.

### 4. Amazon DynamoDB
- **Purpose:** Stores processed receipt data for record-keeping and querying.  
- **Example Schema:**  
  - `ReceiptID` (Primary Key)  
  - `VendorName`  
  - `Date`  
  - `TotalAmount`  
  - `Items`  

### 5. Amazon Simple Email Service (SES)
- **Purpose:** Sends automated email notifications.  
- **Function:** Notifies users with extracted receipt details or summary reports after successful processing.

### 6. AWS Identity and Access Management (IAM)
- **Purpose:** Provides secure access control between services.  
- **Function:** Configures roles and policies for Lambda, Textract, SES, and DynamoDB to ensure least-privilege permissions.

---

## Workflow Steps

1. **Upload Receipt:** User uploads a receipt image or PDF to S3.  
2. **Lambda Trigger:** S3 event invokes the AWS Lambda function.  
3. **Text Extraction:** Lambda calls Amazon Textract for OCR processing.  
4. **Data Storage:** Extracted data is stored in DynamoDB.  
5. **Email Notification:** Lambda uses Amazon SES to send confirmation and details to the user.

---

## Implementation Steps

### 1. Storage and Database Setup
- Create an **S3 bucket** for receipt uploads.  
- Create a **DynamoDB table** for structured storage of extracted data.  


### 2. Notification Setup
- Configure **Amazon SES** for email notifications.  
- Verify sender and recipient email addresses.  
- Create a simple notification template for email summaries.

### 3. Processing Setup
- Deploy an **AWS Lambda function** with the following integrations:  
- **S3**: For event triggers on upload.  
- **Textract**: For text extraction.  
- **DynamoDB**: For data storage.  
- **SES**: For email delivery.  

### 4. Integration and Testing
- Upload a sample receipt file (image or PDF) to S3.  
- Confirm:  
- Lambda execution in CloudWatch Logs.  
- Extracted data in DynamoDB.  
- Email notification received via SES.  

---

## Conclusion

This project demonstrates a **serverless, end-to-end automated receipt processing system** built entirely on AWS.  
By integrating **Amazon S3**, **AWS Lambda**, **Amazon Textract**, **Amazon DynamoDB**, and **Amazon SES**, this solution provides:

- Automated ingestion and processing  
- Scalable and event-driven architecture  
- Real-time email notifications  
- Secure, low-cost, and maintainable design  

The system can easily be extended to handle **invoices, financial documents, and business expense reports**, making it a robust solution for digital document processing in the cloud.

![image](https://github.com/user-attachments/assets/1378c5ed-6f20-46b1-b6d6-d3fe201e8da7)
![image](https://github.com/user-attachments/assets/49fe6735-941d-44ea-abb2-877f3b086357)
