# Dev Scoped IAM Policies

This folder holds **customer-managed, least-privilege** IAM policy documents for a development portfolio stack (S3, API Gateway, Lambda, DynamoDB).

None of these policies grant FullAccess. Each lists only the actions needed for a specific resource.

## Why least privilege matters

Least privilege means granting **only** the permissions required to do a job — no more.

| Without least privilege | With least privilege |
|-------------------------|----------------------|
| `AmazonS3FullAccess` on every role | Only `GetObject` / `PutObject` on one bucket |
| One leaked key can wipe an account | Blast radius is limited to one resource |
| Hard to audit “who can do what” | Policies map clearly to real tasks |
| Accidental deletes across all resources | Mistakes stay scoped to intended targets |

AWS evaluates policies with a **default deny**: if an action is not explicitly allowed, it is denied. An **explicit Deny** always wins over Allow. Least-privilege policies lean on that model by allowing a small, intentional set of actions.

These files are meant to be attached to an **IAM role** (preferred) or user/group — not used as standalone credentials.

---

## Policy inventory

| File | Service | Scope |
|------|---------|--------|
| `dev-s3-scoped.json` | Amazon S3 | One portfolio bucket |
| `dev-apigway-scoped.json` | API Gateway | One API (placeholders) |
| `dev-lambda-scoped.json` | Lambda + CloudWatch Logs | One function + its log group |
| `dev-dynamodb-scoped.json` | DynamoDB | One table |

Replace placeholders (`YOUR-ACCOUNT-ID`, `YOUR-API-ID`, `YOUR-FUNCTION-NAME`, `YOUR-TABLE-NAME`) with real values before attaching in AWS.

---

## `dev-s3-scoped.json`

**Purpose:** Let a workload read, write, delete, and list objects in the portfolio bucket only.

| Action | What it allows |
|--------|----------------|
| `s3:GetObject` | Download / read objects |
| `s3:PutObject` | Upload / overwrite objects |
| `s3:DeleteObject` | Delete objects |
| `s3:ListBucket` | List object keys in the bucket |

**Resources:**
- `arn:aws:s3:::YOUR-BUCKET-NAME` (bucket — needed for `ListBucket`)
- `arn:aws:s3:::YOUR-BUCKET-NAME/*` (objects — needed for Get/Put/Delete)

**Does not allow:** Creating/deleting other buckets, changing bucket policies, accessing any other S3 bucket, or `s3:*`.

---

## `dev-apigway-scoped.json`

**Purpose:** Allow invoking a specific API and reading API Gateway configuration (GET).

| Action | What it allows |
|--------|----------------|
| `execute-api:Invoke` | Call the API (runtime / data plane) |
| `apigateway:GET` | Read API Gateway resources (control plane) |

**Resource:**
- `arn:aws:execute-api:us-east-1:YOUR-ACCOUNT-ID:YOUR-API-ID/*`

**Does not allow:** Creating/updating/deleting APIs, deploying stages, managing authorizers, or account-wide API Gateway admin (`AmazonAPIGatewayAdministrator`).

**Note:** `execute-api:Invoke` matches the `execute-api` ARN. `apigateway:GET` is a control-plane action and often needs an `arn:aws:apigateway:...` resource. Keep this in mind when testing management-console or SDK “describe/list” calls.

---

## `dev-lambda-scoped.json`

**Purpose:** Operate one Lambda function and write/read its CloudWatch Logs.

### Statement 1 — Lambda

| Action | What it allows |
|--------|----------------|
| `lambda:InvokeFunction` | Run the function |
| `lambda:GetFunction` | Read function config and metadata |
| `lambda:UpdateFunctionCode` | Deploy new code |
| `lambda:UpdateFunctionConfiguration` | Change memory, timeout, env vars, etc. |

**Resource:** `arn:aws:lambda:us-east-1:YOUR-ACCOUNT-ID:function:YOUR-FUNCTION-NAME`

### Statement 2 — CloudWatch Logs

| Action | What it allows |
|--------|----------------|
| `logs:CreateLogGroup` | Create the function’s log group if missing |
| `logs:CreateLogStream` | Create a log stream |
| `logs:PutLogEvents` | Write log lines |
| `logs:GetLogEvents` | Read log events |

**Resource:** `arn:aws:logs:us-east-1:YOUR-ACCOUNT-ID:log-group:/aws/lambda/YOUR-FUNCTION-NAME:*`

**Does not allow:** Managing other functions, IAM role changes on Lambda, deleting functions, or `AWSLambda_FullAccess`.

---

## `dev-dynamodb-scoped.json`

**Purpose:** Perform item-level read/write operations on one table.

| Action | What it allows |
|--------|----------------|
| `dynamodb:GetItem` | Read one item by key |
| `dynamodb:PutItem` | Create / replace an item |
| `dynamodb:DeleteItem` | Delete an item |
| `dynamodb:UpdateItem` | Update attributes on an item |
| `dynamodb:Query` | Query by partition key (and sort key conditions) |
| `dynamodb:Scan` | Read items across the table (less efficient; still this table only) |

**Resource:** `arn:aws:dynamodb:us-east-1:YOUR-ACCOUNT-ID:table/YOUR-TABLE-NAME`

**Does not allow:** Creating/deleting tables, changing throughput or indexes, accessing other tables, or `AmazonDynamoDBFullAccess`.

If the table uses indexes, you may later need additional ARNs such as `.../table/YOUR-TABLE-NAME/index/*`.

---

## How these fit with users, roles, and instance profiles

- Attach these policies to an **IAM role** used by your app (Lambda execution role, EC2 instance profile role, etc.).
- Prefer roles + temporary credentials over long-lived IAM user access keys.
- See the repo root `README.md` for users vs roles vs instance profiles.

## Quick attach checklist

1. Replace all placeholders with real account IDs and resource names.
2. Create a customer-managed policy in IAM (or use these JSON docs).
3. Attach the policy to the role that needs that service.
4. Test with the minimum actions your app actually calls; remove unused actions (for example drop `Scan` if you only use `Query`).
5. Re-check periodically — permissions should shrink as the design stabilizes, not grow by default.
