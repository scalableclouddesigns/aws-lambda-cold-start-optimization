# AWS Lambda Cold Start Optimization

Hands-on comparison of three AWS Lambda approaches to understand cold starts, code optimization, and Provisioned Concurrency.

## What this project demonstrates

| Function | Approach | Approx. cold start |
|---|---|---:|
| `high_cold_start_function.py` | Heavy imports, 5s global delay, DynamoDB client inside handler | ~5–6s |
| `optimized_function.py` | Minimal imports, no unnecessary global work, reusable DynamoDB client | ~500ms–1s |
| `provisioned_concurrency_function.py` | Same inefficient code but pre-warmed | ~0s perceived |

## Key learnings

- Everything in Lambda global scope runs during initialization.
- Remove unused dependencies and unnecessary global processing.
- Reuse AWS SDK clients outside the handler when appropriate.
- Optimize code before using Provisioned Concurrency.
- Use CloudWatch `Init Duration` to measure cold-start impact.

## Repository structure

```text
aws-lambda-cold-start-optimization/
├── README.md
└── src/
    ├── high_cold_start_function.py
    ├── optimized_function.py
    └── provisioned_concurrency_function.py
```

## Architecture takeaway

```text
Cold Start Problem
      ↓
Measure Init Duration
      ↓
Optimize Code
      ↓
Reuse Connections
      ↓
Measure Again
      ↓
Use Provisioned Concurrency only if required
```

## Technologies

AWS Lambda, DynamoDB, CloudWatch, Python, boto3, Provisioned Concurrency

## Credits

Based on the Lambda Cold Start Challenge from Cloud Colosseum / CloudWithRaj.
