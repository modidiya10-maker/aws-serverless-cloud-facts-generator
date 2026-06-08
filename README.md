# ☁️ Cloud Fun Facts Generator

A serverless cloud application built on AWS that generates random cloud computing facts and enhances them using Generative AI.

The application demonstrates modern serverless architecture using AWS services including Lambda, API Gateway, DynamoDB, Amazon Bedrock, IAM, and Amplify.

---

## 🚀 Features

* Generate random cloud computing facts
* AI-enhanced responses using Amazon Bedrock
* RESTful API architecture
* Serverless backend implementation
* Responsive web interface
* Secure AWS IAM integration
* Dynamic data retrieval using DynamoDB

---

## 🏗️ Architecture

```text
Frontend (HTML/CSS/JavaScript)
            │
            ▼
      API Gateway
            │
            ▼
      AWS Lambda
       ┌─────────┐
       ▼         ▼
 DynamoDB   Amazon Bedrock
       │         │
       └────┬────┘
            ▼
        Response
```

---

## ☁️ AWS Services Used

### AWS Lambda

Used to process requests, retrieve cloud facts, and communicate with Amazon Bedrock.

### Amazon API Gateway

Provided a REST API endpoint for frontend-backend communication.

### Amazon DynamoDB

Stored and retrieved cloud fact data dynamically.

### Amazon Bedrock

Generated engaging AI-enhanced cloud facts using foundation models.

### AWS IAM

Managed secure permissions and service-to-service communication.

### AWS Amplify

Hosted and deployed the frontend application.

---

## 🛠️ Technologies

* AWS Lambda
* Amazon API Gateway
* Amazon DynamoDB
* Amazon Bedrock
* AWS IAM
* AWS Amplify
* HTML5
* CSS3
* JavaScript

---

## 💡 Challenges Solved

During development, several real-world cloud engineering issues were encountered and resolved:

* IAM permission configuration
* API Gateway integration troubleshooting
* CORS configuration
* AWS region mismatches
* Amazon Bedrock model access issues
* Frontend-backend communication debugging

---

## 📚 Learning Outcomes

Through this project I gained hands-on experience with:

* Serverless application architecture
* API development and integration
* AWS security and permissions management
* NoSQL databases with DynamoDB
* Generative AI integration using Amazon Bedrock
* Cloud deployment and troubleshooting

---

## 📁 Repository Contents

This repository contains the frontend implementation and project documentation.

The original AWS infrastructure resources were removed after project completion to avoid ongoing cloud charges. The architecture, implementation details, and learning outcomes are documented here for reference.

---

## 👩‍💻 Author

**Diya Modi**

B.Tech Information Technology Student

Learning Cloud Computing, AWS, and Modern Web Technologies
