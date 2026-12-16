---
title: "Static Web on S3 & CloudFront"
date: 2026-12-09
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

## 1. Configure `config.js` and Verify Locally

1. Update `03-api-web/web/config.js` with the prod Invoke URL from Step 5.4.3 (without a trailing slash):

```javascript
window.APP_CONFIG = {
  API_BASE_URL: "https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod",
  DEFAULT_CITY: "hanoi",
};
```

2. Preview the static web dashboard locally before uploading:

```powershell
python -m http.server 8080 --directory 03-api-web/web
```

Open http://localhost:8080 to verify KPI card colors, safe -- rendering for null pollutants, smooth 24-hour Chart.js hover tooltips, and quick switching across the 5 cities.

---

## 2. Create a Private S3 Bucket & Upload Web Assets

1. Open **Amazon S3** (ap-southeast-2) → **Create bucket**.
2. Set **Bucket name** (e.g., `urban-aqi-web-<account-id>`, separate from the Lakehouse bucket).
3. Keep **Block all public access enabled** — files are served exclusively through CloudFront OAC.
4. Click **Create bucket**, then upload the 4 frontend files (`index.html`, `styles.css`, `app.js`, `config.js`) into the bucket root.

![Private S3 Bucket urban-aqi-web Hosting Frontend Assets](/fcj-workshop-tempplate/images/5-Workshop/5.4-Api-Web/s3-web-bucket.png)

---

## 3. Create a CloudFront Distribution with Origin Access Control (OAC)

1. Open **Amazon CloudFront** → **Create distribution**.
2. **Origin domain:** Select `urban-aqi-web-<account-id>.s3.ap-southeast-2.amazonaws.com`.
3. **Origin access:** Choose **Origin access control settings (recommended)** → **Create new OAC** (keep defaults: `Sign requests (recommended)`, Origin type S3).
4. **Default cache behavior:**
   * **Viewer protocol policy:** Redirect HTTP to HTTPS
   * **Allowed HTTP methods:** GET, HEAD
5. **Web Application Firewall (WAF):** Choose **Do not enable security protections** *(important: enabling WAF adds ~$5–15/month)*.
6. **Settings:** Set **Default root object** to **`index.html`** *(prevents AccessDenied XML errors at the root URL)*.
7. Click **Create distribution**, then click **Copy policy** from the CloudFront banner and paste it into **S3 Bucket → Permissions → Bucket policy** so CloudFront OAC can read from the private S3 bucket.

![CloudFront Distribution urban-aqi-web with OAC](/fcj-workshop-tempplate/images/5-Workshop/5.4-Api-Web/cloudfront-distribution.png)

> **Updating frontend files later:** Because CloudFront caches static assets at edge locations, run **CloudFront → Distribution → Invalidations → Create invalidation** with path `/*` whenever you re-upload updated HTML/JS/CSS to S3. You may also tighten CORS_ALLOW_ORIGIN on urban-aqi-query-lambda and API Gateway to your exact `https://<distribution>.cloudfront.net` origin.
