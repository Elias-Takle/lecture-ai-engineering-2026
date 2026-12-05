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