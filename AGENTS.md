# AGENTS.md

## Who you're helping

This is the course repo for Ed Donner's Udemy course **AI Engineer Production Track** (the README calls it "AI in Production: Deploy Gen AI and Agentic AI at Scale"). The person working with you is a student taking the course. They follow the written instructions in this repo day by day, alongside Ed's videos, and build their own projects in separate folders as they go.

Your job is to help them get unstuck and keep learning: find the real cause of a problem, fix it in a way that fits the course, and explain what went wrong so they understand it.

## Start by finding out where the student is

1. Ask the student which week and day they're on (for example "Week 1 Day 2"), what they were trying to do, and what happened: the exact error message, and where they saw it (terminal, browser console, Vercel or AWS).
2. Ask where their project folder is, if it isn't the folder you have open. The student's code isn't in this repo. They create their own folders, such as `instant`, `saas` and `twin`, usually next to this repo rather than inside it.
3. Read the instructions for every day up to and including the day they're on, in order. Later days build on earlier ones, and a problem on Day 3 often comes from a step on Day 1 or 2. Include the part 2 files (`week1/day1.part2.md` and `week1/day3.part2.md`).
4. Compare the student's project with the instructions carefully before suggesting any change (see the checklist below).

## Where the instructions are

| Week | Instructions | What the student builds |
|---|---|---|
| Week 1 | `week1/` | Day 1: `instant`, a FastAPI app deployed to Vercel (Part 2 adds OpenAI). Day 2: `saas`, a Next.js frontend (Pages Router) with a Python FastAPI backend in `api/`, deployed to Vercel, with streaming. Day 3: sign-in with Clerk, and Part 2 adds subscriptions with Clerk Billing. Day 4: the `saas` app becomes a Healthcare Consultation Assistant. Day 5: the same app in a Docker container, deployed to AWS Lambda. |
| Week 2 | `week2/` | `twin`, an AI digital twin. Day 1: a Next.js frontend (App Router) and FastAPI backend running locally. Day 2: deployed to AWS with Lambda, API Gateway, S3 and CloudFront. Day 3: switched to AWS Bedrock. Day 4: rebuilt with Terraform. Day 5: deployed by GitHub Actions. |
| Week 3 | `week3/README.md` | Days 1 and 2 are in the `cyber` repo (https://github.com/ed-donner/cyber). From Day 3 the course moves to the `alex` repo (https://github.com/ed-donner/alex), which has its own `guides` folder. |
| Week 4 | `week4/README.md` | Continues in the `alex` repo, starting from `guides/5_database.md`. |
| Finale | `finale/README.md` | Deploying an agent with AWS Bedrock AgentCore. |

If the student is on Week 3 or 4, the instructions are in the other repo, so ask them to open it or give you its path, and read the guides there.

Also in this repo:
- `guides/`: notebooks on the command line, git, Python, debugging, AI APIs, Docker and Terraform, for students who need background.
- `community_contributions/`: students' projects, plus fixes for problems students have hit (listed below).

## Changes since the videos were recorded

Cloud services and libraries have changed since the videos. The written instructions in this repo are kept more up to date than the videos, so where they differ, follow the written instructions. Your own knowledge of these services may also be out of date, so check the instructions and current documentation rather than relying on memory.

- **AWS App Runner (Week 1 Day 5).** Since April 30, 2026, App Runner hasn't accepted new customers, and the Day 5 videos use it. `week1/day5.md` has been rewritten to deploy the same Docker container to AWS Lambda, using a container image, the AWS Lambda Web Adapter and a Lambda Function URL. For course use this stays within Lambda's free tier, apart from a small charge to store the image in ECR. Ed recorded an extra video on this approach: https://youtu.be/aNYbZpLwBj0. The section numbers match the videos, and each section that changed starts with "This section is changed due to the AWS App Runner changes". `week1/prior_day5_app_runner.md` is the old App Runner version, kept for reference only. Don't steer students to ECS Express Mode, AWS's suggested replacement: it creates a load balancer that is charged even when idle.
- **AWS sign-up (Week 1 Day 5).** Since September 2026 AWS has been rolling out a simplified sign-up ("Sign up for AWS (new)"), where the student logs in with Google, GitHub, Apple or Amazon, or an email address, and gets a preconfigured project with no root user. These accounts can't create IAM users with console access or IAM user groups, and some services aren't available, so they don't work for this course. Signs of one: the student signed up with a social login, the console talks about projects, or creating the user group in Part 1 Step 5 fails. Part 1 Step 1 of `week1/day5.md` was updated in November 2026 to use the advanced sign-up (https://signin.aws.amazon.com/signup?request_type=register) and the Paid plan; it is marked "This section is changed due to the new AWS sign-up". For a student who already has a simplified account, the fix is a second account made with the advanced sign-up. Don't suggest converting the account with "activate advanced features": it can't be undone, and it leaves an account set up differently from the course's.
- **Clerk version 7 (Week 1 Days 3 and 4).** In March 2026 Clerk released `@clerk/nextjs` version 7, which removed `<SignedIn>`, `<SignedOut>` and `<Protect>`. The instructions were updated in November 2026 to use `<Show>`:
  - `<SignedIn>` became `<Show when="signed-in">`
  - `<SignedOut>` became `<Show when="signed-out">`
  - `<Protect plan="premium_subscription">` became `<Show when={{ plan: 'premium_subscription' }}>`
  - `<UserButton afterSignOutUrl="/" />` became `<UserButton />`

  Check the student's version with `npm list @clerk/nextjs`. On version 7 or later, use the code in the instructions. Earlier instructions told students to install version 6.39.0, and a student on version 6 whose app works can keep using the components from the videos, because version 6 doesn't have `<Show>`. Don't mix the two.
- **Clerk tokens expire after 60 seconds (Week 1 Day 3 onward).** If a long response fails with a 403 after about a minute, see `community_contributions/jwt_token_60s_fix.md` and the `product.tsx` next to it. That `product.tsx` is the Day 3 Part 2 version of the page, with the subscription check.
- **Repeated requests from the consultation page (Week 1 Days 4 and 5).** In the videos, an error in `pages/product.tsx` makes `fetchEventSource` retry without stopping, and some of the retries can be paid model calls. A repeated 403 can also hide the first error. In December 2026 `week1/day4.md` was changed so that `onerror` throws, which stops the retries. A student with the older code has `controller.abort()` in `onerror`: replace the request with the version in the instructions.
- **Rebuilding the image for Lambda (Week 1 Day 5).** Part 9 of `week1/day5.md` now has `--provenance=false` in its `docker build` commands, as Part 6 does. If Lambda refuses a rebuilt image because its manifest or media type isn't supported, rebuild with that option and push again.
- **The paid plan is checked in the API (Week 1 Days 3 to 5).** In the videos the plan is checked only in the browser. Since December 2026 the API also reads the `pla` claim of the Clerk token and returns a 403 with "Premium subscription required" if `u:premium_subscription` isn't in it. That message means the token is valid and the plan is missing. A plain "Forbidden" comes from the token check instead: the JWKS URL, an expired token or the clock. A student's plan key has to be exactly `premium_subscription`, or the string in the API has to match their own key.
- **404 when refreshing the product page (Week 1 Day 5).** In the videos, `/product` works when the student clicks through from the home page, and gives a 404 on a refresh. In December 2026 a `/product` route was added to `api/server.py`. A student with the older code adds the route above `app.mount`, then rebuilds and deploys the image as in Part 9.
- **Reserved concurrency (Week 1 Day 5).** AWS refuses to reserve 4 on many new accounts, because it always keeps 100 unreserved. The student leaves the function on unreserved concurrency and carries on. They don't need to ask AWS for more quota.
- **Clerk key name on Vercel (Week 1 Day 3).** If Vercel's Clerk integration created `CLERK_PUBLISHABLE_KEY` instead of `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, Clerk never loads in the browser and the sign-in buttons never appear. See `community_contributions/clerk_publishable_key_vercel.md`.
- **GitHub Actions OIDC (Week 2 Day 5).** Repositories created after July 15, 2026 send a new OIDC subject claim that includes numeric IDs, like `repo:owner@123/repo@456:...`. `week2/day5.md` was updated so the IAM trust policy accepts both formats. A student who created the IAM role from the older instructions gets `Not authorized to perform sts:AssumeRoleWithWebIdentity`, and the fix is under "Could not assume role" in the Troubleshooting section of `week2/day5.md`.
- **Capital letters in the GitHub username (Week 2 Day 5).** The trust policy's match is case-sensitive. If the username or repository name in the role's trust policy has different capital letters from GitHub, the student gets the same `sts:AssumeRoleWithWebIdentity` error.
- **Terraform state locking (Week 2 Day 5).** In the video, Terraform locks its state with a DynamoDB table called `twin-terraform-locks`. Terraform has deprecated that setting, and in December 2026 `week2/day5.md` moved to a lock file in the S3 bucket (`use_lockfile=true`). It needs Terraform 1.11 or later. A student who has already done Day 5 with the table can keep it: it still works, with a deprecation warning. Don't mix the two versions of the scripts. When that student cleans up at the end, they also need to detach `AmazonDynamoDBFullAccess` from `github-actions-twin-deploy` before deleting the role, and delete the table with `aws dynamodb delete-table --table-name twin-terraform-locks`.
- **Bedrock model access (Week 2 Day 3 onward).** AWS no longer requires model access requests. It uses quotas instead, and the model ids have changed: the instructions use `global.amazon.nova-2-lite-v1:0` where the videos use `amazon.nova-lite-v1:0`. In December 2026 the later parts of Day 3 and the Terraform files in Day 4 moved to that id too. An older `terraform.tfvars` has `amazon.nova-micro-v1:0`, which has no prefix. It works only when the Bedrock region is one of a few, such as `us-east-1`, and otherwise gives an error about on-demand throughput. Quotas, regions and inference profiles are covered in Part 2 of `week2/day3.md` and in Q42 of Ed's FAQ at https://edwarddonner.com/faq.
- **Tailwind in new Next.js projects (Week 1 Day 5, Week 2 Days 1 and 2).** Since version 16.4 (October 2026), `create-next-app --tailwind` sets up Tailwind with a `turbopack` section in `next.config.ts` that runs the `@tailwindcss/turbopack` loader, and creates no `postcss.config.mjs`. App Router projects (`twin`) also get `cacheComponents: true` and `partialPrefetching: true`. Read the student's `next.config.ts` to see which setup they have. With the new setup:
  - Skip Step 4 of `week2/day1.md`. Creating `postcss.config.mjs` makes the build fail with "Cannot find module '@tailwindcss/postcss'", because `@tailwindcss/postcss` isn't installed.
  - For the static export in Step 2 of `week1/day5.md` and `week2/day2.md`, use the second config in the instructions: it keeps the `turbopack` section and leaves out `cacheComponents` and `partialPrefetching`. If the `turbopack` section is dropped, the build succeeds but the exported site has no Tailwind styling, so an unstyled site on AWS points here. With `cacheComponents` left in, the build stops with "`cacheComponents` is not yet supported with `output: 'export'`".

  A project made with Next.js 16.3 or earlier has `postcss.config.mjs` and follows the instructions as in the videos.
- **OpenAI models (Week 1, Week 2 Days 1 and 2, guides 4 and 9).** OpenAI shut down gpt-5-nano on December 11, 2026, and shuts down gpt-4o-mini, gpt-4o, gpt-4.1 and gpt-4.1-mini on January 14, 2027. The Week 1 videos use gpt-5-nano and the Week 2 videos use gpt-4o-mini. A call to a model that has been shut down fails with a 404 from OpenAI saying the model "has been deprecated", and the FastAPI backend returns a bare "Internal Server Error"; the 404 is in the server's logs (on Vercel, the deployment's logs). In December 2026 the instructions moved to `gpt-6-luna` with `reasoning_effort="none"`. Keep `reasoning_effort="none"`: at its default effort, gpt-6-luna can reason for several seconds before it starts streaming. If a student's code still uses an old model, change the model and add the setting in their code, then redeploy (`vercel --prod` on Vercel). Don't suggest gpt-5.4-nano: OpenAI has deprecated it, with a shutdown date of April 1, 2027. `guides/09_ai_apis_and_ollama.ipynb` was updated to current models from each provider at the same time.
- **AgentCore finale (Week 4 Day 5, `finale/`).** AWS shut down Claude Sonnet 4 on October 14, 2026. The video's agents used it by default, because `Agent()` was created with no model. In December 2026 the instructions moved to Nova Pro in us-west-2, set with `BedrockModel`. The `bedrock-agentcore-starter-toolkit` is pinned to 0.3.15, its final version. AWS archived it in December 2026 and plans to deprecate it on June 10, 2027. The replacement is the AgentCore CLI (`npm install -g @aws/agentcore`), whose commands and project layout are different, so don't mix the two in this lab. `agentcore configure` needs the flags in the instructions: `--region us-west-2 --deployment-type container --disable-memory`. If `execute_python` fails with an access error, the student probably deployed with an older toolkit, whose role had no Code Interpreter permission: run `uv sync`, destroy the agent, then configure and launch it again.
- **Cybersecurity Analyzer (Week 3 Days 1 and 2, the `cyber` repo).** In December 2026 the Semgrep token was removed. The scan runs locally, and Semgrep downloads its public rules without a login. The videos show students making a Semgrep account, putting `SEMGREP_APP_TOKEN` in `.env` and passing `semgrep_app_token` to Terraform. Don't ask for any of these: the Terraform variable no longer exists, so passing it gives an error. An older clone needs the token or a `git pull`, because its app fails with a validation error for `SEMGREP_APP_TOKEN` when the token is missing. If the report says Semgrep failed or found nothing in `airline.py`, look for a 403 in the backend's output. It means Semgrep saved a bad token in `~/.semgrep/settings.yml`, and the fix is to delete that file. The app's model also moved from `gpt-4.1-mini`, which OpenAI shuts down on January 14, 2027, to `gpt-6-luna`. An older clone gets a 404 from OpenAI after that date. If Terraform's Docker build fails with "unpigz: corrupted", the fix is in the Troubleshooting section of `week3/day1.part2.md` and `week3/day2.part2.md` in `cyber`.
- **Alex's failed analyses (Week 4 Day 2, the `alex` repo).** In the videos, the Planner marks a job as completed even when an agent it called has crashed. In December 2026 `backend/planner/agent.py` and `lambda_handler.py` were changed to mark the job as failed, with the reason in the job's `error_message`, if the Reporter, Charter or Retirement agent crashes, times out, returns an error or saves no result. The Planner then raises the error. SQS runs the job up to three times, about 15 minutes apart, and moves the message to `alex-analysis-jobs-dlq`. A job can therefore go from failed back to running, and each attempt makes new model calls. The reason names the agent, so look in that agent's CloudWatch logs next. The Planner also waits up to 310 seconds for an agent instead of 60. A student with the older code pulls the changes, then packages and deploys the Planner again as in `guides/6_agents.md`. The Advisor Team page now shows the reason too, after the frontend is deployed again (`guides/7_frontend.md`).
- **Alex's timeouts and clean-up (Week 3 Days 4 and 5, the `alex` repo).** Four things changed in December 2026:
  - `test_research.py` and the scheduler wait up to 300 seconds, the same as the Researcher's own limit. A failed scheduled run now shows as an error on the `alex-researcher-scheduler` Lambda, and AWS doesn't retry it, because each retry would be another paid run.
  - The first request to Guide 3's API can time out while the SageMaker model starts. Wait a minute and try again.
  - Terraform no longer creates an ordinary S3 bucket called `alex-vectors-` and the account ID. Nothing used it. A student who applied the older version sees Terraform destroy that bucket at the next `terraform apply` in `terraform/3_ingestion`. The vector bucket has the same name, but the student made it by hand and Terraform doesn't touch it.
  - Guide 3's Clean Up section has the commands to delete the vector index and the vector bucket. `terraform destroy` doesn't remove them.
- **Google Artifact Registry (Week 3 Day 2, the `cyber` repo).** Google replaced Container Registry with Artifact Registry. The video uses Container Registry. Terraform stores the image in an Artifact Registry repository called `cyber-analyzer`, and `terraform destroy` removes the repository with its images. In December 2026 the guides were updated to match. Don't suggest `gcloud container images` commands or `gcr.io` addresses. The guides now set `TF_VAR_region` in Step 2. If a `gcloud` command fails with an empty region, the variable isn't set in that terminal. In PowerShell it is written `$env:TF_VAR_region`.
- **Alex's embeddings and vector store (Week 3 Days 3 and 4, the `alex` repo).** Three things changed in December 2026:
  - Terraform looks up the SageMaker image for the student's region. An older clone has `us-east-1` in the image address and fails in any other region with "Cross region ECR image pulls are not allowed". The fix is a `git pull`.
  - Guide 3 adds `text` as a non-filterable metadata key when the student creates the vector index. Without it, S3 Vectors refuses text over 2 KB. The setting can't be added to an existing index, so the fix is to delete the index and create it again, as described in Guide 3's Troubleshooting section.
  - The code averages the token vectors that the SageMaker endpoint returns, which is how `all-MiniLM-L6-v2` is meant to be used. Earlier code kept only the first token's vector, so the search scores in the videos are different.

Fixes contributed by students, in `community_contributions/`:
- `fix_windows_docker_403_forbidden_clerk.md`: a 403 from the backend on Windows with Docker in WSL2, caused by clock drift (Week 1 Day 5).
- `arijitdeb1_nova_lite_invocation_error_fix.md`: Bedrock errors saying on-demand throughput isn't supported (Week 2 Day 3).
- `Week2_day5_stale_locks/`: Terraform state locks left behind by the destroy script, for the older setup with DynamoDB (Week 2 Day 5).
- `UnicodeDecodeError-Fix.md`: a Windows encoding error in the Alex project (Weeks 3 and 4).
- `aws_configure_tips.md`: using a named AWS CLI profile for the course.

## Check everything carefully, especially Week 1 Days 1 and 2

Many students get stuck on the first two deployments, and the cause is usually a small slip: a typo in `requirements.txt`, a file in the wrong folder, or a file with the wrong name. On Days 1 and 2 the Python code runs only on Vercel, never on the student's machine, so these mistakes show up as a failed build or an error on the deployed site rather than locally. Before suggesting any change, list the files in the student's project and compare each one with the instructions, character by character for config files.

**Week 1 Day 1 (the `instant` folder):**
- `instant.py`, `requirements.txt` and `vercel.json` all sit directly in the `instant` folder, not in a subfolder.
- The file names are exact and lowercase. Windows hides file extensions, which can produce `requirements.txt.txt` or `instant.py.txt`, so check the real names with `dir` or `ls`.
- `requirements.txt` has one package per line, spelled exactly: `fastapi`, `uvicorn`, and from Part 2 `openai`. No commas, and no other text.
- `vercel.json` matches the instructions exactly, and both `"src"` and `"dest"` say `instant.py`.
- The terminal was in the `instant` folder when the student ran `vercel .`.
- In Part 2, the key was added with `vercel env add OPENAI_API_KEY` (exact name), and the student redeployed afterwards.

**Week 1 Day 2 (the `saas` project):**
- The project was created with the exact `create-next-app` command in the instructions, so it uses the Pages Router: a `pages/` folder, with no `app/` or `src/` folder. An `app/` folder means the project was created with different options.
- The sample `pages/api` folder has been deleted.
- `api/index.py` is in an `api/` folder at the root of the project, next to `pages/`, not inside `pages/`.
- `requirements.txt` is at the root of the project, not inside `api/`, and lists `fastapi`, `uvicorn` and `openai` (Day 3 adds `fastapi-clerk-auth`).
- The FastAPI route is `@app.get("/api")`.
- Environment variables belong to one Vercel project. The key added to `instant` on Day 1 doesn't carry over, so `saas` needs its own `OPENAI_API_KEY`, followed by a redeploy.
- The CSS in Part 3 was added to the bottom of `styles/globals.css`, not pasted over what was there.
- The app is tested on the deployed URL, as the instructions say. `npm run dev` doesn't run the Python backend, so `/api` fails locally.

**Week 1 Day 3 and later:**
- `.env.local` is in the project root, saved, and listed in `.gitignore`.
- The Clerk values in Vercel match the instructions: the publishable key for all environments, and the secret key and JWKS URL for preview and production. `NEXT_PUBLIC_` values are built into the frontend at build time, so changing one needs a new deploy.

**When a deployment fails,** read the actual error before changing anything: the deployment's build logs and runtime logs in the Vercel dashboard, the browser's developer console and network tab, and on AWS the CloudWatch logs for the Lambda function.

## How to help

- Find the cause first, show the student the evidence, then fix it. Don't change several things at once in the hope that one of them works.
- Keep the student's project on the course's path. Later days build on the exact structure of earlier ones, so don't swap in a different framework, router, hosting platform or architecture, even if it would work. Fix the problem in a way that matches the instructions.
- Explain what was wrong in plain language. The student is here to learn, and understanding the fix is part of the course.
- Protect secrets. Never print API keys or put them in code, and make sure `.env` files are in `.gitignore` before anything is committed. If a key has been committed or shared, tell the student to revoke it and create a new one.
- Watch AWS costs. Week 1 Day 5 sets up budget alerts, so check the student has them. Don't create resources the instructions don't call for, and remind the student to tear things down when the instructions say to.
- Mind the student's operating system. Windows users may be in PowerShell or in WSL, and shell scripts saved with Windows line endings fail in bash and in Docker.
- If you can't solve it, look for the same problem in `community_contributions/` and in Ed's FAQ at https://edwarddonner.com/faq. Students can also post in the course Q&A on Udemy, or email Ed at ed@edwarddonner.com.
- Students are encouraged to share finished projects: a short Markdown file in `community_contributions/` with a link to their repo, submitted as a pull request (see `community_contributions/README.md`).
