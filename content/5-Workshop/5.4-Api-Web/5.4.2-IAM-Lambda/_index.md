---
title: "IAM Role & Query Lambda"
date: 2026-12-09
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

## 1. Create a Least-Privilege IAM Role (`urban-aqi-query-lambda-role`)

1. Open **IAM** in the AWS Console → **Roles** → **Create role**.
2. Select **AWS service** → **Lambda** → click **Next**.
3. Attach the AWS managed policy **`AWSLambdaBasicExecutionRole`** (allows Lambda to write logs to CloudWatch) → click **Next**.
4. Set **Role name:** `urban-aqi-query-lambda-role` → click **Create role**.
5. Open `urban-aqi-query-lambda-role` → **Permissions** tab → **Add permissions** → **Create inline policy** → switch to **JSON** and paste the read-only policy scoped strictly to `table/aqi_city`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadCityAqiTable",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:BatchGetItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-southeast-2:<ACCOUNT_ID>:table/aqi_city"
    }
  ]
}
```

6. Click **Next**, name the inline policy **`ReadAqiCityTablePolicy`**, and click **Create policy**.

![IAM Role urban-aqi-query-lambda-role with Least Privilege Policies](/images/5-Workshop/5.4-Api-Web/iam-query-lambda-role.png)

---

## 2. Create and Configure `urban-aqi-query-lambda`

1. Switch to **AWS Lambda** (verify Region is **`ap-southeast-2`**) → **Create function** → **Author from scratch**:
   * **Function name:** `urban-aqi-query-lambda`
   * **Runtime:** `Python 3.12`
   * **Architecture:** `x86_64`
   * **Execution role:** Use an existing role → **`urban-aqi-query-lambda-role`**
   * **Additional configurations:** **Do NOT enable VPC** *(avoids NAT Gateway costs)*.
2. In the **Code** tab, paste the contents of `03-api-web/lambda_query/lambda_function.py` (uses only Python standard library + built-in `boto3`) and click **Deploy**.
3. Under **Configuration → General configuration**, set **Memory** to `256 MB` and **Timeout** to `10 sec`.
4. Under **Configuration → Environment variables**, add:
   * `TABLE_NAME` = `aqi_city`
   * `CORS_ALLOW_ORIGIN` = `*` *(can be tightened to the CloudFront domain after deployment)*

### Core Logic Highlights in `lambda_function.py`

* **`classify_aqi_us_epa(aqi_value)`:** Maps numeric AQI values into the 6 official US EPA tiers (`Good` 0–50, `Moderate` 51–100, `Unhealthy for Sensitive Groups` 101–150, `Unhealthy` 151–200, `Very Unhealthy` 201–300, `Hazardous` 301+) with badge colors and Vietnamese health guidance, safely returning `unknown` for `None` or invalid values.
* **`to_json_safe(obj)` & normalizers:** Converts DynamoDB `Decimal` objects cleanly to `int`/`float` and normalizes `CURRENT` and `HISTORY_24H` items (sorted ascending and capped at 24 points).
* **`lambda_handler(event, context)`:**
  * Handles `GET /aqi?city=all` using `dynamodb.batch_get_item` across the 5 allowed cities.
  * Handles `GET /aqi?city=<city>` using `table.query(KeyConditionExpression=Key("city").eq(city))`, returning `400` for unsupported cities, `404` if data is missing, and `latency_ms` in every response.

```python
def to_json_safe(obj):
    if obj is None or isinstance(obj, (bool, str)):
        return obj
    if isinstance(obj, Decimal):
        return int(obj) if obj == obj.to_integral_value() else float(obj)
    if isinstance(obj, dict):
        return {k: to_json_safe(v) for k, v in obj.items()}
    if isinstance(obj, (list, tuple)):
        return [to_json_safe(v) for v in obj]
    return obj
```

---

## 3. Verify with Lambda Test Events

Create two test events in the Lambda **Test** tab:

1. **`test-hanoi`**:
   ```json
   {
     "httpMethod": "GET",
     "queryStringParameters": { "city": "hanoi" }
   }
   ```
   Confirm `statusCode: 200` with `current` (including `epa`), `history_24h`, and low `latency_ms`.

2. **`test-all`**:
   ```json
   {
     "httpMethod": "GET",
     "queryStringParameters": { "city": "all" }
   }
   ```
   Confirm `statusCode: 200` with the `cities` array containing all 5 cities.

![Lambda Function urban-aqi-query-lambda Overview](/images/5-Workshop/5.4-Api-Web/urban-aqi-query-lambda.png)
