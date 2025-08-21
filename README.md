---

# **AWS Bedrock Access Gateway (OpenAI-Compatible API Proxy)**

This project deploys an **Amazon Bedrock Access Gateway** that provides **OpenAI-compatible RESTful APIs** for Bedrock models. It uses **AWS CloudFormation** to provision the infrastructure and **AWS Secrets Manager** to securely store API keys.

---

## **Features**

* OpenAI-compatible API interface for Bedrock models
* Secure API key management using AWS Secrets Manager
* Fully automated deployment with AWS CloudFormation
* Runs in your AWS environment

---

## **Architecture**

* **AWS Secrets Manager**: Stores API key for authentication.
* **AWS API Gateway**: Provides the REST API endpoint.
* **Amazon Bedrock**: Backend for foundation model inference.
* **Amazon VPC**: Secure network environment.

---

## **Prerequisites**

* AWS CLI installed and configured
* AWS account with permissions for:

  * **Secrets Manager**
  * **CloudFormation**
  * **VPC**
* Bedrock access enabled in your region

---

## **Deployment Steps**

### 1. **Create a Secret in AWS Secrets Manager**

Store your custom API key securely in **Secrets Manager**:

```bash
aws secretsmanager create-secret \
    --name "BedrockProxyAPIKey" \
    --description "API key for Bedrock Access Gateway" \
    --secret-string '{"api_key":"your-custom-api-key-here"}' \
    --region us-east-1
```

Retrieve the ARN of the created secret:

```bash
aws secretsmanager describe-secret \
    --secret-id "BedrockProxyAPIKey" \
    --region us-east-1 \
    --query 'ARN' \
    --output text
```

Save the **ARN**, you will need it in the next step.

---

### 2. **Deploy the CloudFormation Stack (Using GitHub Template URL)**

Replace `<SECRET_ARN>` with the ARN obtained in Step 1:

```bash
aws cloudformation create-stack \
    --stack-name BedrockProxyAPI \
    --template-url https://raw.githubusercontent.com/dilip8700/bedrock-rest-api-gateway/refs/heads/main/BedrockProxy.template \
    --parameters ParameterKey=ApiKeySecretArn,ParameterValue=<SECRET_ARN> \
    --capabilities CAPABILITY_IAM \
    --region us-east-1
```

Wait for the stack to complete:

```bash
aws cloudformation wait stack-create-complete \
    --stack-name BedrockProxyAPI \
    --region us-east-1
```

---

### 3. **Get the API Gateway URL**

After deployment, fetch the API endpoint:

```bash
aws cloudformation describe-stacks \
    --stack-name BedrockProxyAPI \
    --region us-east-1 \
    --query 'Stacks[0].Outputs[?OutputKey==`APIBaseUrl`].OutputValue' \
    --output text
```

---

## **Usage**

Once deployed, you can send requests to the API using the **OpenAI-compatible interface**.
Example:

```bash
curl -X POST "<API_BASE_URL>/v1/chat/completions" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer your-custom-api-key-here" \
-d '{
  "model": "anthropic.claude-3-sonnet-20240229-v1:0",
  "messages": [{"role": "user", "content": "Hello, how are you?"}]
}'
```

---

## **Cleanup**

To delete all resources created by this deployment:

```bash
aws cloudformation delete-stack \
    --stack-name BedrockProxyAPI \
    --region us-east-1
```

---

## **Repository Structure**

```
.
├── BedrockProxy.template   # CloudFormation template
└── README.md               # Documentation
```

---

## **License**

MIT License

---

