<img width="1536" height="1024" alt="Cloud Fun Facts Generator Architecture" src="https://github.com/user-attachments/assets/caa8c375-2bb1-482e-99a7-aa122e9619f0" />

**Step 1: Create a Lambda Function**

Go to AWS Management Console → Search for Lambda.
1. Click Create function.
2. Select Author from scratch.
3. Function name: CloudFunFacts
• Runtime: Python 3.13
• Permissions: Create a new role with basic Lambda permissions.

👉 What’s happening here?
Lambda is AWS’s serverless compute service — you don’t need to manage servers, scaling, or patching.
By creating this function, you’re telling AWS: “Whenever this function is triggered, run my Python code and return the output.”
The basic Lambda role gives it permission to write logs into CloudWatch so you can debug later.

4. Click Create function.

**Step 2: Add Code**

Scroll to the Code source section and replace the default handler with:

import random
import json

def lambda_handler(event, context):
    facts = [
        "AWS S3 was launched in 2006 and still rules cloud storage.",
        "Cloud computing can save companies up to 30% on IT costs.",
        "EC2 was one of the first AWS services to change IT forever.",
        "AWS offers more than 200 services — that’s more than Starbucks drinks!",
        "Cloud lets you pay-as-you-go, just like your Netflix subscription.",
        "The name 'Amazon Web Services' was first used back in 2002.",
        "AWS data centers are so secure they require palm scanners.",
        "Netflix runs most of its infrastructure on AWS.",
        "Amazon DynamoDB can handle more than 10 trillion requests per day.",
        "AWS Lambda was launched in 2014 and started the serverless trend.",
        "Cloud reduces CO₂ emissions by optimizing energy usage.",
        "AWS regions have multiple Availability Zones for reliability.",
        "Amazon originally created S3 to solve its own scaling issues.",
        "More than 80% of Fortune 500 companies use AWS.",
        "Cloud helps startups scale globally without huge upfront costs.",
        "Amazon’s first region outside the US was launched in Ireland (2007).",
        "AWS provides free tiers so students can build projects affordably.",
        "AWS CloudFront is one of the largest CDNs in the world.",
        "Serverless means you never patch servers — AWS does it for you!",
        "AWS is the market leader in cloud with ~32% share (as of 2025)."
    ]
    
    fact = random.choice(facts)
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"fact": fact})
    }
    
👉 What this does:

Picks a random fun fact from our list.
Returns it as a JSON response with status code 200 (success).
The event and context arguments let Lambda handle inputs (like API calls) — even if we’re not using them yet.

2. Click Deploy to save the changes.

**Step 3: Test Lambda**
• Click Test → Create a new test event → Name: TestEvent.
• Leave the default JSON ({}) as-is.
• Run the test > Save and Click Invoke.
→ You should see a random fun fact returned in the response.

👉 What’s happening here?

You’re manually invoking the Lambda in the console.
AWS runs your code in a temporary environment, then destroys it (that’s the beauty of serverless).

**Step 4: Create API Gateway**
Now we’ll make this Lambda accessible through a public API endpoint.

• Go to API Gateway → Click Create API.
• Select HTTP API (simpler and cheaper than REST API).
• API Name → FunfactsAPI
• Integration → Select your Lambda function CloudFunFacts > Click Next.

• Add a route:
Method: GET
Path: /funfact

Click Next > Create.

👉 What’s happening here?

API Gateway acts as the front door to your Lambda.
When someone hits /funfact with a GET request, API Gateway forwards it to Lambda, then returns the response.


**Step 5: Copy Endpoint**
In your API → go to Stages → Select default.
Copy the Invoke URL (e.g., https://xxxxxx.execute-api.us-east-1.amazonaws.com).

Open your browser/Postman and test:
<https://xxxxxx.execute-api.us-east-1.amazonaws.com/funfact>
→ You should see something like:

{
  "fact": "The name 'Amazon Web Services' was first used back in 2002."
}


**Outcome of Stage 1**
At this point, you’ve built a fully functional serverless API:

A Python Lambda that returns random cloud facts.
An API Gateway endpoint that makes it accessible over the internet.
This is your foundation. In the next stages, we’ll:

Store facts in DynamoDB instead of hardcoding them.
Make them witty using GenAI models.
Add a frontend with Amplify so users can interact visually.


**Next Steps:**

I have completed the next steps and uploaded my document. Kindly check my **LinkedIn profile below :**
https://www.linkedin.com/in/divya-priya2026
