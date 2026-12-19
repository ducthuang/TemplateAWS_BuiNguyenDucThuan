---
title: "Blog 1"
date: 2026-11-24
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# DEPLOYING A WEB INTERFACE FOR A RAG SYSTEM WITH AWS AMPLIFY HOSTING AND AMAZON ROUTE 53

After completing the backend components with Amazon API Gateway, AWS Lambda, and Amazon Bedrock, the next step for our team was to publish the web interface onto the Internet so users could access and interact with the chatbot.

During development, manually rebuilding and redeploying the frontend after every UI adjustment was quite time-consuming. Therefore, our team chose **AWS Amplify Hosting** to automate the CI/CD deployment pipeline and **Amazon Route 53** to manage the custom domain.

### 1. Deploying the Frontend with AWS Amplify Hosting

AWS Amplify Hosting connects directly to a GitHub or GitLab repository. Whenever changes are pushed to the configured source branch, Amplify automatically triggers the build and deployment process.

The setup steps include:

* Access the AWS Amplify Console and create a new app.
* Connect your GitHub account.
* Select the frontend source repository and the `main` branch.
* Review the Build Settings configuration.
* Choose **Save and deploy** to start the deployment.

Once deployed successfully, Amplify provides a default domain ending in `.amplifyapp.com` to access the application. Static assets such as HTML, CSS, JavaScript, and images are distributed globally via **Amazon CloudFront**.

Additionally, the team can leverage **Web Previews** to inspect the UI of each Pull Request before merging into the `main` branch.

### 2. Configuring Environment Variables to Connect with the Backend

For the web interface to send queries to the RAG system, the frontend needs to be configured with the API Gateway endpoint URL.

In the Amplify Console, navigate to **Hosting**, select **Environment variables**, and add the variable corresponding to your frontend framework. For example, in a Vite project, you can define `VITE_API_URL` to store the API Gateway URL. This approach allows the team to switch API endpoints between development and production environments without modifying the source code directly.

An important security note is that frontend environment variables are visible to users through the browser. Therefore, sensitive credentials such as AWS Secret Access Keys or passwords must strictly be managed on the backend.

### 3. Configuring a Custom Domain with Amazon Route 53

Once the web interface is running stably, you can configure a custom domain through Amazon Route 53:

* Open your application in the AWS Amplify Console.
* Navigate to **Hosting** and select **Custom domains**.
* Click **Add domain** and enter the domain name managed on Route 53.
* Map the subdomain to the `main` branch.
* Choose **Amplify managed certificate** and complete the setup.

Amplify automatically creates the required DNS records and provisions/renews free SSL/TLS certificates via **AWS Certificate Manager (ACM)**. Once DNS propagation finishes, users can securely access the application via HTTPS using the custom domain.

### 4. End-to-End System Workflow

Based on the architecture diagram below, the deployment and user interaction flow operates in 7 steps:

* **Step 1**: Developers push source code to the `main` branch on GitHub.
* **Step 2**: AWS Amplify Hosting automatically builds and deploys the new version.
* **Step 3**: When a user accesses the custom domain, Amazon Route 53 resolves the DNS query.
* **Step 4**: Amazon CloudFront delivers the web interface to the user's browser over HTTPS.
* **Step 5**: The user enters a question and sends a request to Amazon API Gateway.
* **Step 6**: API Gateway triggers AWS Lambda to process the request and orchestrate data retrieval.
* **Step 7**: AWS Lambda invokes the foundation model on Amazon Bedrock to generate an answer based on retrieved documents and returns the result to the UI.

![Deploying a Web Interface for a RAG System with AWS Amplify Hosting and Amazon Route 53](Blog1.png)

### 5. Key Deployment Notes

A common issue occurs when the web interface deploys successfully, yet the chatbot fails to respond. In this situation, double-check the API Gateway endpoint URL, CORS configuration, and environment variables in Amplify. Specifically, when transitioning from `localhost` to a custom domain, you must update the allowed origins list in API Gateway so browsers are permitted to send requests to the backend.

With this deployment setup, whenever UI updates are needed, the team simply pushes changes to GitHub—Amplify handles all subsequent build and deployment steps, while domain routing and HTTPS certificates are managed directly within AWS, significantly reducing operational overhead.

### Community Post Screenshot

![Facebook Group Post Screenshot](baipost1.png)
![Facebook Group Post Screenshot](baipost1.2.png)
![Facebook Group Post Screenshot](baipost1.3.png)

### Link post 
* **FaceBook AWS Study group VN **:<https://www.facebook.com/groups/awsstudygroupfcj/posts/2368330297265262?locale=vi_VN>

### References

* **AWS Amplify Hosting**: <https://aws.amazon.com/amplify/hosting/>
* **Custom Domain Configuration Guide**: <https://docs.aws.amazon.com/amplify/latest/userguide/custom-domains.html>
* **Connecting Amazon Route 53**: <https://docs.aws.amazon.com/amplify/latest/userguide/to-add-a-custom-domain-managed-by-amazon-route-53.html>