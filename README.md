# Trung Nguyen E-commerce Website Documentation

## Table of Contents
- [Basics Knowledge](#basics-knowledge)
  - [What is Serverless Architecture?](#what-is-serverless-architecture)
  - [Functional Blocks of Cloud-Native Solutions](#functional-blocks-of-cloud-native-solutions)
  - [Project Focus](#project-focus)
  - [Core Functional Components](#core-functional-components)
  - [Project Implementation Approach](#project-implementation-approach)
- [About The Product Management System](#about-the-product-management-system)
  - [Project Overview](#project-overview)
  - [Compatibility & Data Requirements](#compatibility--data-requirements)
  - [System Architecture](#system-architecture)
    - [Architecture Components](#architecture-components)

---

## Basics Knowledge

### What is Serverless Architecture?
Serverless architecture is a cloud computing execution model where the cloud provider dynamically manages the allocation and provisioning of servers. Applications built using a serverless model do not require server management, manual scaling, or idle capacity planning. Infrastructure automatically scales on demand based on incoming traffic and executes code in stateless compute containers.

### Functional Blocks of Cloud-Native Solutions
* **Authentication and Identity Management** handles secure user registration, authentication, sign-in, and access token issuance (e.g., Bearer JWT tokens). It enforces role-based access control (RBAC) to ensure authorized access to application resources.
* **API Gateway & Routing** acts as the front door for backend services. It accepts incoming HTTPS requests, validates security tokens, routes traffic to downstream microservices, and manages API throttling and cross-origin resource sharing (CORS).
* **Compute & Business Logic** executes application logic in isolated, event-driven environments. Compute functions process incoming requests, interface with databases, invoke third-party services or AI tools, and return responses without requiring dedicated virtual machines.
* **Database & Storage Layer** provides persistent storage for relational entities, unstructured media files, and static front-end web assets. It supports high-concurrency queries, data integrity, and scalable object storage.
* **AI Orchestration & Agent Layer** extends core platform functionality by routing prompt inputs to LLM models, running contextual agents, and executing tools or backend actions automatically.
* **Observability & Monitoring** tracks application health, logs API activity, records agent trace execution, and collects performance metrics across distributed infrastructure.

### Project Focus
* **Primary Use Case:** Migration of a legacy product management and inventory system from Firebase to an AWS serverless architecture. The project automates data extraction, secures user access, and provides AI-assisted product operations while retaining the original application UI/UX.
* **Architecture Focus:** The implementation focuses on serverless, cost-effective, and highly scalable cloud patterns on AWS tailored for catalog and inventory operations:
  * **Relational Data Storage:** Transitioning unstructured Firestore documents into a structured relational schema on Amazon Aurora Serverless v2.
  * **Secure Multi-Role Access Control:** Custom user attributes (`custom:role`) integrated via Amazon Cognito to manage access tiers.
  * **AI Support Agent:** Amazon Bedrock integrated into the API layer to perform automated inventory queries and tool actions.
  * **Network Isolation:** Isolating microservices and database instances within a dedicated Virtual Private Cloud (VPC) Private Subnet.
* **Target Audience:**
  * System administrators and catalog managers handling product inventories.
  * Developers maintaining or extending Next.js serverless cloud solutions.
  * Organizations seeking migration patterns from Firebase to AWS serverless stacks.

### Core Functional Components
* **Authentication & Role Authorization** manages user sign-up, login, and JWT verification using AWS Amplify v6 and Amazon Cognito. Custom role attributes regulate UI capabilities and API route permissions.
* **Data Migration Pipeline** extracts existing Firestore documents (`product` and `inventory` collections) into normalized JSON files for import into relational database schemas.
* **Serverless Backend API** processes RESTful requests for product management, stock updates, and database transactions via AWS Lambda microservices hosted inside a private VPC subnet.
* **AI Agent Integration** leverages Amazon Bedrock to support conversational product inquiries and automated database tool invocations.
* **Observability & Log Aggregation** streams access logs, microservice execution logs, and AI agent execution traces into Amazon CloudWatch for centralized monitoring.

### Project Implementation Approach
This system leverages AWS managed services to build a serverless architecture, replacing legacy Firebase dependencies:

* **Key Implementation Strategy:**
  * **AWS Amplify Hosting:** Deployment and hosting for the Next.js (App Router) frontend with Tailwind CSS styling.
  * **Amazon Cognito:** Modernized authentication flow managing identity tokens and custom user roles (`custom:role`).
  * **Amazon API Gateway:** Managed REST HTTP endpoints handling client requests and validating JWT bearer tokens.
  * **AWS Lambda:** Serverless microservices running backend logic inside a private subnet.
  * **Amazon Aurora Serverless v2 (MySQL):** High-availability relational database storing normalized product and inventory records.
  * **Amazon Bedrock:** AI agent framework executing support prompts and tool calls against backend functions.
  * **Amazon S3:** Scalable object storage for product media assets and images.
  * **Amazon CloudWatch:** Unified logging for API access logs, Lambda execution output, and Bedrock traces.

* **Current Platform Capabilities:**
  * User registration, authentication, and session handling using AWS Amplify v6 and Cognito.
  * Product and inventory catalog browsing with preserved legacy UI/UX.
  * Relational schema separation for product details and live stock quantities.
  * AI-assisted catalog queries using Amazon Bedrock agent integrations.
  * Centralized cloud logging across API, compute, and AI tiers.

* **Current Limitations:**
  * **Schema Bounds:** Configured specifically for core `product` and `inventory` entity structures.
  * **VPC Cold Starts:** Lambda execution inside a private VPC subnet may introduce minor initial cold-start latency.
  * **Regional Deployment:** AWS resources are scoped to a single AWS region setup.

---

## About The Product Management System

### Project Overview
The Product Management System migration modernizes a legacy-hosted catalog application into a serverless AWS infrastructure. 

* **Problem Statement:**
  The legacy system relied on Firebase for authentication and unstructured Firestore storage. As operations expanded, managing multi-table transactional consistency across inventory levels, implementing fine-grained role-based access, and incorporating AI agent tools required a more flexible, cloud-native backend.

* **Solution:**
  A full migration to an AWS serverless architecture utilizing Next.js (App Router), Amazon Cognito, Amazon API Gateway, AWS Lambda, Amazon Aurora Serverless v2, and Amazon Bedrock. This architecture enforces network isolation within a VPC, maintains original client UI components, and establishes structured relational schemas.

---

### Compatibility & Data Requirements

#### Data Entities & Schema Structure
The backend separates catalog and inventory data into two normalized relational tables:
* **Product Entity:** Stores metadata including product identifier, name, category classification, detailed description, unit price, and image media links.
* **Inventory Entity:** Stores stock availability mapping directly to product identifiers alongside real-time inventory timestamp tracking.

#### Application Technical Stack
* **Frontend:** Next.js (App Router), React, Tailwind CSS
* **Authentication Library:** AWS Amplify v6 (`@aws-amplify/auth`)
* **Backend Runtime:** Node.js (AWS Lambda)
* **Database Engine:** Amazon Aurora Serverless v2 (MySQL-compatible)
* **API Specification:** REST APIs via Amazon API Gateway with Bearer JWT authorization

---

### System Architecture
<img width="851" height="596" alt="image" src="https://github.com/user-attachments/assets/52e768de-6d9f-4082-abd5-7e6877114cfe" />

#### Architecture Components

1. **Browser Client (Next.js App UI):**
   * Loads static assets and web interface hosted via AWS Amplify.
   * Authenticates against Amazon Cognito user pools.
   * Sends signed HTTP requests with Bearer JWT tokens to Amazon API Gateway.
   * Retrieves product imagery directly from Amazon S3.

2. **Edge & Authentication Services:**
   * **AWS Amplify:** Hosts the Next.js App Router application frontend.
   * **Amazon Cognito:** Handles user management, authentication tokens, and user role claims (`custom:role`).
   * **Amazon S3:** Stores static media and product images.

3. **API & AI Orchestration Layer:**
   * **Amazon API Gateway:** Validates incoming user JWT tokens against Cognito and routes validated API traffic.
   * **Amazon Bedrock:** Serves as the AI agent interface, accepting support prompts from API Gateway and triggering Lambda functions to query or update system state.

4. **VPC Network & Private Subnet:**
   * **AWS Lambda:** Executes business logic in response to API requests or Bedrock tool invocations within an isolated private subnet.
   * **Amazon Aurora Serverless v2:** Manages relational `product` and `inventory` MySQL tables with auto-scaling database capacity.

5. **Observability Layer:**
   * **Amazon CloudWatch:** Collects API Gateway access logs, Lambda execution logs, and Amazon Bedrock execution traces for unified system monitoring.
