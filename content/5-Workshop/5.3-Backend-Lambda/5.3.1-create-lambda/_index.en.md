---
title: "Create Lambda Function"
weight: 3
chapter: true
pre: " <b> 5.3.1. </b> "
---

# Create Lambda Function

## Deploy Numerology Backend

The core functionality of LunaGenZ is to calculate numerology metrics (e.g., Life Path Number, Expression Number, Soul Urge Number) based on user input (Full Name and Date of Birth).

## Create AWS Lambda Function

### Step 1: Access AWS Management Console
- Open **Lambda** service in AWS Management Console

### Step 2: Create New Function
- Select **Create function**
- Choose **"Author from scratch"**
- Name the function `LunaGenZ-Calculation`
- Choose appropriate runtime (e.g., **Node.js 20.x** or **Python 3.12**)
- Select **Create function**

### Step 3: Upload Source Code
- Compress your calculation logic code into a `.zip` file
- Upload this zip file to the Lambda function in the **Code source** section

## Lambda Code Example (Node.js)

```javascript
// LunaGenZ-Calculation Lambda Function
exports.handler = async (event) => {
    const { name, birthdate } = JSON.parse(event.body);
    
    // Calculate numerology metrics
    const lifePathNumber = calculateLifePath(birthdate);
    const expressionNumber = calculateExpression(name);
    const soulUrgeNumber = calculateSoulUrge(name);
    
    return {
        statusCode: 200,
        body: JSON.stringify({
            lifePathNumber,
            expressionNumber,
            soulUrgeNumber
        })
    };
};

function calculateLifePath(birthdate) {
    // Life path calculation logic
    const digits = birthdate.replace(/-/g, '');
    return digitSum(digits);
}
```

---

## Next Steps

Proceed to **Configure API Gateway** to set up the API endpoint.
