---
title: "Blog 3 - AWS IAM Role & STS AssumeRole"
date: 2026-12-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS IAM Role & STS AssumeRole: Granting Temporary Permissions Safely and Preventing the Confused Deputy Problem

* **Published Date:** December 4, 2026
* **Platform:** AWS Study Group VN (Facebook)
* **Post Link:** [View post on AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2355955108502781/)

When first getting started with AWS, many developers take the quickest shortcut: creating an IAM User, generating a static `AccessKeyId` and `SecretAccessKey` pair, and embedding them directly into application code, CI/CD pipelines, or sharing them with third-party services.

While this works immediately, it introduces a serious security risk. IAM User Access Keys remain valid indefinitely until manually revoked, meaning an accidental push to Git allows attackers to use them from anywhere. AWS's recommended best practice is to use **IAM Roles** combined with **AWS STS** to issue temporary security credentials.

However, switching to an IAM Role with an overly permissive **Trust Policy** still leaves security gaps—especially when delegating access to AWS services or third-party providers. This post summarizes key nuances from the AWS documentation along with an architecture flow diagram.

### 1. IAM Role and Temporary Credentials from AWS STS

Unlike an IAM User, an IAM Role does not have a password or long-term Access Key. To use a Role's permissions, a caller must invoke the `sts:AssumeRole` API (or let an AWS service call it on its behalf, such as EC2 via an instance profile or Lambda via an execution role).

When the request is authorized, AWS STS returns a set of **temporary security credentials** consisting of three parts:
* `AccessKeyId`
* `SecretAccessKey`
* `SessionToken`

By default, these credentials are valid for **1 hour** (configurable from **15 minutes** up to **12 hours** depending on the Role's maximum session duration). If credentials are accidentally exposed, the blast radius is limited to that short lifetime.

### 2. Trust Policy vs. Permissions Policy: Same-Account vs. Cross-Account

Every IAM Role has two distinct policy types attached to it:
* **Trust Policy:** Defines **WHO** is allowed to assume the Role (specified in the `Principal` element).
* **Permissions Policy:** Defines **WHAT** actions the caller can perform on which resources after assuming the Role.

A common point of confusion is how `sts:AssumeRole` permissions are evaluated:
* **Same-account:** If the Role's Trust Policy explicitly specifies the ARN of a specific IAM User or Role as the `Principal`, that caller can assume the Role without needing an explicit `sts:AssumeRole` permission in its own identity-based policy (unless an explicit deny applies).
  * *Note:* If the Trust Policy specifies the account root (`arn:aws:iam::<account-id>:root`) and filters using `aws:PrincipalArn`, the caller's identity-based policy must still explicitly grant `sts:AssumeRole`.
* **Cross-account:** Permission must be granted on **both** sides. Account A (the caller) must have `sts:AssumeRole` permission targeting the Role ARN in Account B, and Account B's Role Trust Policy must trust Account A. If either side is missing, the request is denied.

### 3. The Confused Deputy Problem and Prevention with Condition Keys

Simply put, the **Confused Deputy** problem occurs when an intermediary with legitimate permissions (such as a third-party SaaS platform or an AWS service) is tricked by another party into performing unauthorized actions on your resources. AWS highlights two common scenarios:

#### Case 1: Granting Access to a Third-Party SaaS
* **The Risk:** You create an IAM Role allowing a SaaS monitoring platform to access your AWS account. An attacker registers their own account on the same SaaS platform and somehow enters your Role ARN into their configuration. Because the SaaS provider is trusted in your Role's `Principal`, the SaaS platform can be tricked into assuming your Role on the attacker's behalf.
* **The Fix:** Add the `sts:ExternalId` condition key to the Trust Policy. This value is assigned uniquely to each customer by the SaaS provider (you should not invent your own arbitrary string), and the SaaS provider must pass this exact `ExternalId` when calling `AssumeRole`. Note that `ExternalId` is not a secret (anyone who can view the Role configuration can see it); its protection comes from the SaaS platform strictly binding each `ExternalId` to its customer and preventing one user from spoofing another's ID.

Example `Condition` block in a Trust Policy:

```json
"Condition": {
  "StringEquals": {
    "sts:ExternalId": "saas-provided-unique-id-12345"
  }
}
```

#### Case 2: Granting Access to an AWS Service (Service Principal)
* **The Risk:** When creating a Role for an AWS service (such as `s3.amazonaws.com` or `events.amazonaws.com`) to act on your behalf, if the Trust Policy only specifies the service principal without restricting the source, a resource in another AWS account could trigger that service to assume your Role.
* **The Fix:** Add `aws:SourceArn` and/or `aws:SourceAccount` (or `aws:SourceOrgID` / `aws:SourceOrgPaths` when using AWS Organizations) to the Trust Policy to ensure the service can only assume the Role when requests originate from your specific resource or account. Always check the service's documentation to see which condition keys it supports.

### Architecture Flow

![AWS IAM & STS: Cross-Account AssumeRole Flow](/images/3-BlogsPosted/3.3-Blog3/blog3-iam-sts-assumerole-flow.png)

### Conclusion

Replacing static Access Keys with IAM Roles and AWS STS is a strong first step toward eliminating long-lived credential leaks. True security, however, requires writing a strict **Trust Policy** with appropriate condition keys (`sts:ExternalId`, `aws:SourceArn`, `aws:SourceAccount`) alongside **Least Privilege** on the Role's Permissions Policy.

### Facebook Post on AWS Study Group VN

![Blog 3 Post on AWS Study Group VN](/images/3-BlogsPosted/3.3-Blog3/blog3-fb-post.png)

### References (AWS Docs)

* [Using IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use.html)
* [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
* [Access to AWS accounts owned by third parties (`sts:ExternalId`)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html)
* [AssumeRole API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
---
title: "Blog 3 - AWS IAM Role & STS AssumeRole"
date: 2026-12-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS IAM Role & STS AssumeRole: Granting Temporary Permissions Safely and Preventing the Confused Deputy Problem

* **Published Date:** December 4, 2026
* **Platform:** AWS Study Group VN (Facebook)
* **Post Link:** [View post on AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2355955108502781/)

When first getting started with AWS, many developers take the quickest shortcut: creating an IAM User, generating a static `AccessKeyId` and `SecretAccessKey` pair, and embedding them directly into application code, CI/CD pipelines, or sharing them with third-party services.

While this works immediately, it introduces a serious security risk. IAM User Access Keys remain valid indefinitely until manually revoked, meaning an accidental push to Git allows attackers to use them from anywhere. AWS's recommended best practice is to use **IAM Roles** combined with **AWS STS** to issue temporary security credentials.

However, switching to an IAM Role with an overly permissive **Trust Policy** still leaves security gaps—especially when delegating access to AWS services or third-party providers. This post summarizes key nuances from the AWS documentation along with an architecture flow diagram.

### 1. IAM Role and Temporary Credentials from AWS STS

Unlike an IAM User, an IAM Role does not have a password or long-term Access Key. To use a Role's permissions, a caller must invoke the `sts:AssumeRole` API (or let an AWS service call it on its behalf, such as EC2 via an instance profile or Lambda via an execution role).

When the request is authorized, AWS STS returns a set of **temporary security credentials** consisting of three parts:
* `AccessKeyId`
* `SecretAccessKey`
* `SessionToken`

By default, these credentials are valid for **1 hour** (configurable from **15 minutes** up to **12 hours** depending on the Role's maximum session duration). If credentials are accidentally exposed, the blast radius is limited to that short lifetime.

### 2. Trust Policy vs. Permissions Policy: Same-Account vs. Cross-Account

Every IAM Role has two distinct policy types attached to it:
* **Trust Policy:** Defines **WHO** is allowed to assume the Role (specified in the `Principal` element).
* **Permissions Policy:** Defines **WHAT** actions the caller can perform on which resources after assuming the Role.

A common point of confusion is how `sts:AssumeRole` permissions are evaluated:
* **Same-account:** If the Role's Trust Policy explicitly specifies the ARN of a specific IAM User or Role as the `Principal`, that caller can assume the Role without needing an explicit `sts:AssumeRole` permission in its own identity-based policy (unless an explicit deny applies).
  * *Note:* If the Trust Policy specifies the account root (`arn:aws:iam::<account-id>:root`) and filters using `aws:PrincipalArn`, the caller's identity-based policy must still explicitly grant `sts:AssumeRole`.
* **Cross-account:** Permission must be granted on **both** sides. Account A (the caller) must have `sts:AssumeRole` permission targeting the Role ARN in Account B, and Account B's Role Trust Policy must trust Account A. If either side is missing, the request is denied.

### 3. The Confused Deputy Problem and Prevention with Condition Keys

Simply put, the **Confused Deputy** problem occurs when an intermediary with legitimate permissions (such as a third-party SaaS platform or an AWS service) is tricked by another party into performing unauthorized actions on your resources. AWS highlights two common scenarios:

#### Case 1: Granting Access to a Third-Party SaaS
* **The Risk:** You create an IAM Role allowing a SaaS monitoring platform to access your AWS account. An attacker registers their own account on the same SaaS platform and somehow enters your Role ARN into their configuration. Because the SaaS provider is trusted in your Role's `Principal`, the SaaS platform can be tricked into assuming your Role on the attacker's behalf.
* **The Fix:** Add the `sts:ExternalId` condition key to the Trust Policy. This value is assigned uniquely to each customer by the SaaS provider (you should not invent your own arbitrary string), and the SaaS provider must pass this exact `ExternalId` when calling `AssumeRole`. Note that `ExternalId` is not a secret (anyone who can view the Role configuration can see it); its protection comes from the SaaS platform strictly binding each `ExternalId` to its customer and preventing one user from spoofing another's ID.

Example `Condition` block in a Trust Policy:

```json
"Condition": {
  "StringEquals": {
    "sts:ExternalId": "saas-provided-unique-id-12345"
  }
}
```

#### Case 2: Granting Access to an AWS Service (Service Principal)
* **The Risk:** When creating a Role for an AWS service (such as `s3.amazonaws.com` or `events.amazonaws.com`) to act on your behalf, if the Trust Policy only specifies the service principal without restricting the source, a resource in another AWS account could trigger that service to assume your Role.
* **The Fix:** Add `aws:SourceArn` and/or `aws:SourceAccount` (or `aws:SourceOrgID` / `aws:SourceOrgPaths` when using AWS Organizations) to the Trust Policy to ensure the service can only assume the Role when requests originate from your specific resource or account. Always check the service's documentation to see which condition keys it supports.

### Architecture Flow

![AWS IAM & STS: Cross-Account AssumeRole Flow](/images/3-BlogsPosted/3.3-Blog3/blog3-iam-sts-assumerole-flow.png)

### Conclusion

Replacing static Access Keys with IAM Roles and AWS STS is a strong first step toward eliminating long-lived credential leaks. True security, however, requires writing a strict **Trust Policy** with appropriate condition keys (`sts:ExternalId`, `aws:SourceArn`, `aws:SourceAccount`) alongside **Least Privilege** on the Role's Permissions Policy.

### Facebook Post on AWS Study Group VN

![Blog 3 Post on AWS Study Group VN](/images/3-BlogsPosted/3.3-Blog3/blog3-fb-post.png)

### References (AWS Docs)

* [Using IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use.html)
* [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
* [Access to AWS accounts owned by third parties (`sts:ExternalId`)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html)
* [AssumeRole API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
