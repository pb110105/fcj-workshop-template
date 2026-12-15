---
title: "Public REST API Gateway"
date: 2026-12-09
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

## 1. Create `urban-aqi-public-api` (Regional REST API)

> **Cost tip:** Keep API Gateway Cache **disabled** (avoids ~$15/month charges) and enable **Throttling** to protect against burst spam.

1. Open **Amazon API Gateway** in **`ap-southeast-2`** → **Create API**.
2. Choose **REST API** (public, not Private) → **Build**.
3. Select **New API**:
   * **API name:** `urban-aqi-public-api`
   * **API endpoint type:** `Regional`
   * Click **Create API**.

## 2. Create `/aqi` Resource, `GET` Method & Enable CORS

1. In the **Resources** tree, select `/` → **Create resource** → set **Resource name:** `aqi` → **Create resource**.
2. Select `/aqi` → **Create method**:
   * **Method type:** `GET`
   * **Integration type:** `Lambda function`
   * **Lambda proxy integration:** **Enabled** *(required so `queryStringParameters` and CORS headers pass cleanly)*
   * **Lambda function:** `urban-aqi-query-lambda` (`ap-southeast-2`)
   * Click **Create method**.
3. Select `/aqi` → **Enable CORS**:
   * Check `GET` (and `OPTIONS`)
   * **Access-Control-Allow-Origin:** `*`
   * **Access-Control-Allow-Headers:** `Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token`
   * Click **Save**.

![API Gateway urban-aqi-public-api GET /aqi Resource](/images/5-Workshop/5.4-Api-Web/api-gateway-public-api.png)

## 3. Deploy to Stage `prod` & Configure Throttling

1. Click **Deploy API** → **Stage:** `*New stage*` → **Stage name:** `prod` → **Deploy**.
2. In **Stages → `prod`**, copy the **Invoke URL** (`https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod`).
3. Under **Default method throttling** (or **Logs and tracing → Edit**):
   * Enable Throttling: **Rate:** `10` requests/second, **Burst:** `20`.
   * Verify **API cache / Method cache** remains **Disabled**.

## 4. Test the Public REST Endpoint

```powershell
Invoke-RestMethod "https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod/aqi?city=hanoi"
Invoke-RestMethod "https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod/aqi?city=all"
```

Confirm UTF-8 Vietnamese labels, US EPA metadata (`epa.level`, `epa.color`, `epa.advice`), `history_24h`, and low `latency_ms`.
