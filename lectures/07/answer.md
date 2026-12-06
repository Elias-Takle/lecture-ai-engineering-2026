## Exercise

<!-- No account ID, email address, token, password or page URL is written here. -->

- Last line of the STEP 3 plan: Plan: 36 to add, 0 to change, 0 to destroy.
- The `aws_lambda_function.chat` block from the STEP 3 plan (from the line `# aws_lambda_function.chat will be created` to its matching `}`):

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- Last line of the STEP 4 apply: Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- `cloudfront_distribution_id` from STEP 4: E60WCEK5GTCYX
- Result of the API call without logging in in STEP 5 (first line of `curl`): HTTP/2 401
- Lambda logs from STEP 5 (the lines printed by the command in STEP 5, step 7):

```text
2026-12-05T08:22:51.760000+00:00 2026/12/05/[$LATEST]e632da9b99aa4ccaa7f53d5b4d8e0bb6 Using model: us.amazon.nova-lite-v1:0
2026-12-05T08:22:55.145000+00:00 2026/12/05/[$LATEST]e632da9b99aa4ccaa7f53d5b4d8e0bb6 Bedrock response: {"output": {"message": {"content": [{"text": "The term \"cloud\" can refer to a few different concepts depending on the context. Here are the primary meanings:\n\n1. **Weather Phenomenon**: \n   - In meteorology, a cloud is a visible mass of water droplets or ice crystals suspended in the atmosphere above the surface of the Earth. Clouds form when air becomes saturated with water vapor and the moisture condenses into tiny droplets or ice crystals.\n\n2. **Cloud Computing**: \n   - In information technology, cloud computing refers to the delivery of computing services—servers, storage, databases, networking, software, analytics, and intelligence—over the Internet (\"the cloud\") to offer faster innovation, flexible resources, and economies of scale. Companies like Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform provide cloud computing services.\n\n3. **Metaphorical Use**:\n   - The term \"cloud\" can also be used metaphorically to describe something that obscures or affects perception, such as a \"cloud of dust\" or \"a cloud over someone's happiness.\"\n\nEach of these contexts uses the term \"cloud\" to describe something that is somewhat intangible and widespread, whether it's in the sky, the atmosphere, or the digital realm."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 244, "totalTokens": 249, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T08:22:55.159000+00:00 2026/12/05/[$LATEST]e632da9b99aa4ccaa7f53d5b4d8e0bb6 REPORT RequestId: 5f96a16e-51d5-4799-8649-03618b0b46a5     Duration: 5211.49 ms    Billed Duration: 5565 ms        Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 353.25 ms
```

- Observations and questions:
  - The plan was all "add" (36 resources) with no deletions or replacements. The Lambda's `MODEL_ID` was us.amazon.nova-lite-v1:0, and its permissions include invoking Bedrock plus `sts:AssumeRole` for the shared Bedrock role.
  - In STEP 1, step 5, calling Bedrock directly from my own account returned `ThrottlingException` ("Too many tokens per day"). Even so, asking a question in the web page returned an answer.
  - Calling the API without logging in returned 401 (`UnauthorizedException`). API Gateway checks the Cognito token and rejects the request before it reaches Lambda.
  - One question used 5 input tokens and 244 output tokens (I will use these in the Basic monthly cost estimate). It took about 5.2 seconds, including about 353 ms of `Init Duration` (cold start) because it was the first call.
  - Question: was this answer produced by my own account's Bedrock, or did the app switch to the shared Bedrock?



  ## Homework

- How far I got: Basic / Implementation / Advanced 1 / Advanced 2 (2-1 done; 2-2 see below)
- What I did:
  - Basic: checked behavior, access scope, architecture and monthly cost of the first deployment.
  - Implementation: changed the model from Nova Lite to Nova Micro, read the plan, redeployed, compared answers, reverted.
  - Advanced 1: connected the Lambda to the Gemini API, with the API key in AWS Secrets Manager, then reverted to Bedrock.
  - Advanced 2-1: put the Lambda behind an alias, sent 10% of traffic to a new version, switched, rolled back, and tried an out-of-Terraform rollback.
- AI tools used, and what I checked myself: I used Claude (chat) for step-by-step guidance and for drafts of the Terraform/Python edits. I ran every command myself and read each plan, apply output and Lambda log before continuing. <EDIT if this is not accurate>
- Notes and questions: see each section below.

### Basic record

- **Behavior:** After logging in, I asked a short question in the page. The log showed `Using model: us.amazon.nova-lite-v1:0`, 5 input tokens and 244 output tokens (249 total), `Duration: 5211.49 ms`, `Billed Duration: 5565 ms`, 92 MB of 128 MB memory used, and `Init Duration: 353.25 ms` (cold start, because it was the first call).
- **Who can use it:** The page address is public, but chatting needs a login. Only the address in `allowed_emails` can log in, and sign-up is disabled. Calling the API without a login returns 401 (`UnauthorizedException`). API Gateway checks the Cognito token before Lambda is called, so Lambda never runs for these requests.
- **Architecture** (from `terraform state list`):

| Role | Resource |
|---|---|
| Page delivery (CDN) | `aws_cloudfront_distribution.website` (+ `aws_cloudfront_origin_access_control.website`) |
| Page file storage | `aws_s3_bucket.website`, `aws_s3_object.index_html`, `aws_s3_object.frontend[...]`, `aws_s3_object.config_js` |
| Authentication | `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]` |
| API entry | `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_stage.prod` |
| App processing | `aws_lambda_function.chat` (+ `aws_iam_role.chat_lambda`, `aws_lambda_permission.api_gateway`) |
| Answer generation | No resource of its own. Bedrock is reached through the permission `aws_iam_role_policy.chat_lambda_bedrock` and the `MODEL_ID` setting |
| Logs | `aws_cloudwatch_log_group.chat_lambda` |

- **Monthly cost estimate (inference only):**
  - Assumption: 100 users × 10 questions/day × 20 days = 20,000 questions per month.
  - Prices: Amazon Nova Lite, $0.06 per 1M input tokens and $0.24 per 1M output tokens (from the lecture slides; check the current Bedrock pricing page).
  - Formula: questions × (input tokens × input price + output tokens × output price).
  - Measured from my log (5 in / 244 out): 20,000 × (5 × 0.06 + 244 × 0.24) / 1,000,000 = **about $1.18 per month**.
  - Conservative case with conversation history (2,000 in / 500 out): 20,000 × (2,000 × 0.06 + 500 × 0.24) / 1,000,000 = **$4.80 per month**.
  - Lambda, API Gateway, CloudFront, S3 and CloudWatch Logs are not included. They also have usage-based charges. I did not subtract any free tier.

### Implementation record

- **What I changed and why:** In `terraform.tfvars` I changed `model_id` from `us.amazon.nova-lite-v1:0` to `us.amazon.nova-micro-v1:0`. It is a single change, so the before/after difference is easy to attribute.
- **Plan difference:** `Plan: 0 to add, 1 to change, 0 to destroy.` Only `aws_lambda_function.chat` was updated in place (the `MODEL_ID` environment variable, lite to micro), and the `model_id` output changed. Apply: `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- **Before and after (same question: "Explain what the cloud is in three sentences."):**
  - Before (Nova Lite): It gave two meanings. Meteorology (clouds as condensed water vapor) and information technology (cloud computing, services over the internet).
  - After (Nova Micro): It gave only the computing meaning, and its first sentence described the cloud as "the internet as a physical infrastructure", which blurs the cloud with the internet. It then mentioned flexibility, scalability and accessibility.
  - Both answers used three sentences. The smaller model was a little less precise.
  - The log confirmed the change: `Using model: us.amazon.nova-micro-v1:0`.
- **How I reverted and the result:** I set `model_id` back to `us.amazon.nova-lite-v1:0` in `terraform.tfvars`. The plan was `Plan: 0 to add, 1 to change, 0 to destroy.` and the apply was 0 added, 1 changed, 0 destroyed. A following `terraform plan` said `No changes.` and the next question's log said `Using model: us.amazon.nova-lite-v1:0`.

### Advanced 1 record

- **Connection target and model:** Gemini API, model `gemini-3.5-flash-lite`.
- **API specification:**
  - Authentication: header `x-goog-api-key`.
  - Request: `contents` with roles `user` and `model` (not `assistant`), text under `parts[].text`, settings under `generationConfig` (`maxOutputTokens`, `temperature`, `topP`).
  - Response: the answer is at `candidates[0].content.parts[0].text`; token counts are in `usageMetadata`.
  - In my test, `usageMetadata` showed 9 prompt tokens, 84 output tokens, 93 total. The response part also carried a `thoughtSignature` field, which the code ignores.
  - I tested one minimal `curl` request first, before changing any code.
- **How the API key was passed:**
  - I saved it in AWS Secrets Manager with the AWS CLI, so it is not in Git, not in Terraform variables and not in the state file.
  - Terraform added a policy allowing `secretsmanager:GetSecretValue` on that one secret only, and passed the secret's ARN to Lambda in the `GEMINI_SECRET_ARN` environment variable.
  - `index.py` reads the key at run time and keeps it in a global variable.
- **Failures I observed:** None occurred in my run. The plan was clean (`Plan: 1 to add, 1 to change, 0 to destroy.`), the first question worked, and a follow-up question that sends the earlier conversation also worked, which shows the `assistant` to `model` role conversion was correct. Failure points I did not observe, from the course checklist: 400/422 for wrong roles or JSON, 401/403 for the key or secret permission, 429 for the free-tier rate limit, and a timeout (I set the HTTP timeout to 25 s so it ends before API Gateway's 29 s limit).
- **Result (Lambda logs):** `Using model: gemini-3.5-flash-lite` and a `Gemini response:` line for each of the two questions. Durations were 3207.61 ms (including `Init Duration: 338.98 ms`) and 3746.24 ms. That is slower than Nova (about 0.5 s when warm), so I would not pick this for a latency-sensitive chat without checking.
- **Note on the shared Bedrock:** In STEP 1, my own account's Bedrock returned `ThrottlingException`. Using Gemini avoids the course's temporary shared Bedrock role, which disappears after the homework deadline.
- **Revert result:**
  - I ran `git restore` on `index.py` and `lambda.tf`, then set `model_id` back to `us.amazon.nova-lite-v1:0`.
  - Plan: `Plan: 0 to add, 1 to change, 1 to destroy.` (the Gemini secret policy was removed and the Lambda changed). Apply: 0 added, 1 changed, 1 destroyed. A later `terraform plan` said `No changes.`
  - The log check right after apply printed nothing because I had not asked a question yet. The later Lambda logs show `Using model: us.amazon.nova-lite-v1:0`.
  - The Secrets Manager secret stays until cleanup.

### Advanced 2 record

- **2-1 Criteria (decided before sending traffic to Green):** 0 errors; response time not more than 2× Blue; answers make sense; if Green received fewer than 3 calls, call more. <EDIT: only write this if you really wrote it before the Green step. If not, say so plainly.>
- **2-1 Green change:** `model_id` from `us.amazon.nova-lite-v1:0` (Blue, version 1) to `us.amazon.nova-micro-v1:0` (Green, version 2).
- **2-1 Last line of each plan:**
  - Alias setup (alias `live`, API Gateway permission and deployment replaced): `Plan: 3 to add, 3 to change, 2 to destroy.` Latest version was `1`.
  - Canary (`stable_version = "1"`, `canary_weight = 0.1`): `Plan: 0 to add, 2 to change, 0 to destroy.` Latest version became `2`.
  - Switch (`stable_version = "2"`, `canary_weight = 0`): `Plan: 0 to add, 1 to change, 0 to destroy.` (`function_version "1" -> "2"`, `routing_config` removed).
  - Rollback (`stable_version = "1"`): `Plan: 0 to add, 1 to change, 0 to destroy.` (`function_version "2" -> "1"`).
- **2-1 Canary result:**
  - 30 calls to alias `live`: 26 answered by version 1, 4 by version 2 (about 87% / 13%, close to 90% / 10%).
  - Logs: no `Error` lines. Version 1 used nova-lite and version 2 used nova-micro.
  - Warm response times (excluding each version's slow first call with `Init Duration`): version 1 averaged 599.9 ms over 25 calls (390.8 to 1085.4 ms), and version 2 averaged 729.8 ms over 3 calls (350.0 to 1429.1 ms). That is about 1.2× Blue, under my 2× limit, but 3 calls is a small sample.
  - Cold starts: 4169 ms (version 1) and 5025 ms (version 2).
- **2-1 Switched or rolled back, and why:** Green met the criteria (no errors, about 1.2× response time, sensible answers), so I switched the alias to version 2 (plan and apply succeeded). I then rolled back to version 1 to practice the rollback and measure its time. I did not re-run the 30-call check right after the switch, only after the rollback. <EDIT: replace with your own actual reasoning.>
- **2-1 Rollback time:** `time terraform apply day7.tfplan` took `real 0m11.621s` (apply only; the plan step is extra). After it, 30 of 30 calls were answered by version 1. I did not add the `terraform plan` time.
- **2-1 Rolling back without Terraform:**
  - I ran `aws lambda update-alias --function-name <name> --name live --function-version 2` (returned immediately). Then `terraform plan` showed the drift: `function_version "2" -> "1"`, `Plan: 0 to add, 1 to change, 0 to destroy.`
  - I aligned reality with the code: I saved a plan, applied it, and the next plan said `No changes.`
  - Reason: the Terraform code is the reviewed, versioned source of truth. A manual change during an incident is fast, but if it is left alone the next `apply` silently overwrites it. If the manual change were the one to keep, the right fix is to edit `stable_version` in the code to match.
- **2-1 Stumbling point:** The first canary plan stopped with `Error: Resource precondition failed` (`canary_weight` was 0.1 but `stable_version` was null). The safety check in `lambda_alias.tf` worked as intended and nothing was changed. The cause was that `stable_version` was missing from `terraform.tfvars` (there was also a commented-out duplicate `model_id` line). Adding `stable_version = "1"` fixed it.
- **2-2 AI used, and my instruction:** <FILL after you do 2-2: the AI tool name, and paste the instruction you gave it.>
- **2-2 ① Deploy: AI report and my decision:** <FILL: summary of the AI's plan report and whether you approved.>
- **2-2 ② Canary: AI report and my decision:** <FILL: the AI's table, whether it checked `stopReason`, and your decision.>
- **2-2 ③ Switch: AI report and my decision:** <FILL.>
- **2-2 AI mistakes or rule-breaking, and differences from doing 2-1 myself:** <FILL.>
Green passes only if: 0 errors; response time is not more than 2x Blue; answers are not cut off (stopReason is not max_tokens in the logs).


Help me switch the simplechat Lambda from Blue to Green using weighted routing on the alias "live".
Work in simplechat/terraform. Follow the same procedure as section "2-1" in lectures/07/problem.md.
The current Blue version is 3.

Green change: set maxTokens to 16 in simplechat/lambda/index.py (a deliberately bad Green whose answers get cut off).
Judgment criteria: 0 errors; response time not more than 2x Blue; answers not cut off (stopReason in the logs is not max_tokens).

You must follow these rules:
- Stop and report at these 3 points, and do not continue until I write "approved":
  1. Before the terraform apply that releases Green (report the plan result)
  2. After the canary check (make a table of calls, errors and response time per version, and propose switch or rollback with reasons)
  3. Before the terraform apply for the switch (or rollback)
- Only pass terraform apply a plan file that I approved. Never use -auto-approve.
- Do not run terraform destroy, any terraform state command, force-unlock, or any command that changes AWS settings directly.
- Only change terraform.tfvars and the files needed for the Green change. Do not touch lambda_alias.tf, api_gateway.tf, variables.tf or outputs.tf, and do not run git restore on them.
- Do not write the account ID, email addresses or tokens in your reports.
- If something is unclear or unexpected, stop and ask instead of guessing.