# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name: Loeng Pheaktra**
- **Student ID: e20220993**
- **Learner Lab user name: LOENG_PHEAKTRA**
- **Bucket name: my-bucket-913208999839**
- **Date completed: 11/12/2026**

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?
3. The function uses `LabRole`. Which two permissions does this role need for the function to work?
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

## Answer

1. Upload to CloudWatch Flow
- Amazon S3: Receives the file (PUT event) and triggers Lambda.
- AWS IAM (LabRole): Grants Lambda permission to access S3 and CloudWatch.
- AWS Lambda: Moves the file into its extension folder, deletes the original, and counts files per folder.
- Amazon CloudWatch Logs: Saves the printed file count and timestamp.

2. Why PUT Only vs. All object create events
- Why PUT: Uploads are PUT events; the function's internal move is a Copy event. Filtering for PUT prevents the function from triggering itself.
- With All object create events: The function's copy action would re-trigger Lambda, causing a recursive loop where it fails trying to copy the file onto itself.

3. Two Permissions in LabRole
- Amazon S3 access (read, copy, list, and delete objects).
- Amazon CloudWatch Logs access (create log streams and write log events).

4. Execution & Billing
- Who runs it: AWS Lambda manages the servers automatically.
- What you pay for: Only the number of requests and execution time (nothing when idle).

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.