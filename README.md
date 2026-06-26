# Automated Image Compression and Resizer

A serverless image compression system built using AWS Lambda, S3, SNS, and Python Pillow library. The system achieves up to 88% file size reduction automatically.

---

## Project Overview

This project automatically compresses and resizes images uploaded to an S3 bucket using AWS Lambda and Python Pillow library. The compressed files are stored in a separate S3 bucket and a real-time email notification is sent via SNS after successful compression.

---

## How It Works

```
User uploads image
       |
       v
S3 Upload Bucket (amzupload-c11-bucket)
       |
       v
S3 Trigger fires Lambda automatically (s3:ObjectCreated)
       |
       v
Lambda Function (photocompress) - Compress and Resize image using Pillow
       |
       v
S3 Compressed Bucket (amzcompress-c11-bucket)
       |
       v
SNS Email Notification (FileCompressedNotification) - Photo compressed 85.5% smaller
```

---

## Tech Stack

- AWS S3 - Storage (two buckets)
- AWS Lambda - Serverless compression function
- AWS SNS - Email notification service
- AWS IAM - Roles and permissions management
- Python 3 - Lambda function language
- Boto3 - AWS SDK for Python
- Pillow (PIL) - Image compression and resizing library

---

## AWS Services Used

| Service | Name | Purpose |
|---------|------|---------|
| S3 Bucket 1 | amzupload-c11-bucket | Store original uploaded images |
| S3 Bucket 2 | amzcompress-c11-bucket | Store compressed images |
| AWS Lambda | photocompress | Auto-compress and resize image on upload |
| AWS SNS | FileCompressedNotification | Send email notification after compression |
| AWS IAM | LambdaS3andSNS-FullAccess | Manage secure access between AWS services |

---

## Lambda Configuration

| Setting | Value |
|---------|-------|
| Function name | photocompress |
| Runtime | Python 3.x |
| Memory | 1024 MB |
| Ephemeral storage | 1024 MB |
| Timeout | 2 min 30 sec |
| Execution role | LambdaS3andSNS-FullAccess |

---

## Lambda Trigger

| Setting | Value |
|---------|-------|
| Trigger source | S3 |
| Bucket | amzupload-c11-bucket |
| Event type | s3:ObjectCreated (all) |

---

## Lambda Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| RAW_BUCKET | amzupload-c11-bucket | Source S3 bucket |
| COMPRESSED_BUCKET | amzcompress-c11-bucket | Destination S3 bucket |
| SNS_TOPIC_ARN | arn:aws:sns:ap-south-1:...:FileCompressedNotification | SNS topic ARN |
| JPEG_QUALITY | 60 | JPEG compression quality |
| MAX_WIDTH | 1920 | Maximum image width in pixels |
| MAX_HEIGHT | 1080 | Maximum image height in pixels |

---

## IAM Role and Permissions

Role Name: LambdaS3andSNS-FullAccess

| Policy Name | Type | Purpose |
|-------------|------|---------|
| AmazonS3FullAccess | AWS Managed | Read from upload bucket and write to compressed bucket |
| AmazonSNSFullAccess | AWS Managed | Publish email notifications |
| AWSLambdaBasicExecutionRole | AWS Managed | Allow Lambda function to run |

---

## SNS Notification

Topic Name: FileCompressedNotification

Email notification includes:
- Status: SUCCESS
- Original file name
- Compressed file name
- Original size in KB
- Compressed size in KB
- Savings percent
- Access URL of compressed file

---

## Test Event (Lambda)

```json
{
  "Records": [
    {
      "s3": {
        "bucket": {
          "name": "amzupload-c11-bucket"
        },
        "object": {
          "key": "test-photo.jpg",
          "size": 2097152
        }
      }
    }
  ]
}
```

---

## Project Structure

```
├── lambda_function.py    # Main Lambda function code
└── README.md             # Project documentation
```

---

## Lambda Function Code

```python
import boto3
import io
import os
import json
import logging

from PIL import Image

logger = logging.getLogger()
logger.setLevel(logging.INFO)

RAW_BUCKET        = os.environ.get("RAW_BUCKET",        "amzupload-c11-bucket")
COMPRESSED_BUCKET = os.environ.get("COMPRESSED_BUCKET", "amzcompress-c11-bucket")
SNS_TOPIC_ARN     = os.environ.get("SNS_TOPIC_ARN",     "arn:aws:sns:ap-south-1:241531302342:FileCompressedNotification")

JPEG_QUALITY = int(os.environ.get("JPEG_QUALITY", "60"))
MAX_WIDTH    = int(os.environ.get("MAX_WIDTH",    "1920"))
MAX_HEIGHT   = int(os.environ.get("MAX_HEIGHT",   "1080"))

s3  = boto3.client("s3")
sns = boto3.client("sns")


def lambda_handler(event, context):
    results = []
    for record in event["Records"]:
        result = process_record(record)
        results.append(result)
    return {
        "statusCode": 200,
        "body": json.dumps(results)
    }


def process_record(record):
    bucket          = record["s3"]["bucket"]["name"]
    key             = record["s3"]["object"]["key"]
    orig_size_bytes = record["s3"]["object"].get("size", 0)

    response    = s3.get_object(Bucket=bucket, Key=key)
    image_bytes = response["Body"].read()

    compressed_bytes, out_format = compress_image(image_bytes, key)
    compressed_size = len(compressed_bytes)

    savings_pct = round((1 - compressed_size / orig_size_bytes) * 100, 1) if orig_size_bytes else 0

    output_key = build_output_key(key, out_format)
    s3.put_object(
        Bucket=COMPRESSED_BUCKET,
        Key=output_key,
        Body=compressed_bytes,
        ContentType=f"image/{out_format.lower()}",
        CacheControl="max-age=86400",
    )

    notify_sns(
        original_key=key,
        output_key=output_key,
        original_size=orig_size_bytes,
        compressed_size=compressed_size,
        savings_pct=savings_pct,
        compressed_bucket=COMPRESSED_BUCKET
    )

    return {
        "original":              f"s3://{bucket}/{key}",
        "compressed":            f"s3://{COMPRESSED_BUCKET}/{output_key}",
        "original_size_bytes":   orig_size_bytes,
        "compressed_size_bytes": compressed_size,
        "savings_percent":       savings_pct
    }


def compress_image(image_bytes: bytes, original_key: str):
    img = Image.open(io.BytesIO(image_bytes))

    if img.mode in ("P", "CMYK"):
        img = img.convert("RGBA" if "transparency" in img.info else "RGB")

    has_alpha = img.mode in ("RGBA", "LA") or (img.mode == "P" and "transparency" in img.info)

    ext = original_key.rsplit(".", 1)[-1].lower()
    if ext in ("jpg", "jpeg"):
        out_format = "JPEG"
    elif ext == "png":
        out_format = "PNG" if has_alpha else "JPEG"
    else:
        out_format = "PNG" if has_alpha else "JPEG"

    img.thumbnail((MAX_WIDTH, MAX_HEIGHT), Image.LANCZOS)

    buffer = io.BytesIO()
    if out_format == "JPEG":
        if img.mode != "RGB":
            img = img.convert("RGB")
        img.save(buffer, format="JPEG", quality=JPEG_QUALITY, optimize=True, progressive=True)
    else:
        img.save(buffer, format="PNG", optimize=True, compress_level=7)

    buffer.seek(0)
    return buffer.read(), out_format


def build_output_key(original_key: str, out_format: str) -> str:
    name, _ = original_key.rsplit(".", 1) if "." in original_key else (original_key, "")
    extension = "jpg" if out_format == "JPEG" else "png"
    return f"{name}_compressed.{extension}"


def notify_sns(original_key, output_key, original_size, compressed_size, savings_pct, compressed_bucket):
    message_body = {
        "status":             "SUCCESS",
        "original_file":      original_key,
        "compressed_file":    output_key,
        "compressed_bucket":  compressed_bucket,
        "original_size_kb":   round(original_size   / 1024, 2),
        "compressed_size_kb": round(compressed_size / 1024, 2),
        "savings_percent":    savings_pct,
        "access_url":         f"https://{compressed_bucket}.s3.amazonaws.com/{output_key}"
    }

    sns.publish(
        TopicArn=SNS_TOPIC_ARN,
        Subject=f"Photo compressed - {savings_pct}% smaller",
        Message=json.dumps(message_body, indent=2)
    )
```

---

## Results

| File | Original Size | Compressed Size | Savings |
|------|--------------|----------------|---------|
| test-photo.jpg | 2.0 MB | 230.5 KB | 88% |
| photo1.jpg | 2.3 MB | 346.6 KB | 85.5% |

---

## AWS Setup Steps

### Step 1 - Create S3 Buckets
1. Go to AWS S3 Console
2. Create first bucket - amzupload-c11-bucket
3. Create second bucket - amzcompress-c11-bucket

### Step 2 - Create IAM Role
1. Go to AWS IAM Console
2. Create a new Role for Lambda
3. Attach the following policies:
   - AmazonS3FullAccess
   - AmazonSNSFullAccess
   - AWSLambdaBasicExecutionRole

### Step 3 - Create Lambda Function
1. Go to AWS Lambda Console
2. Click Create Function
3. Select Python 3.x runtime
4. Attach the IAM Role - LambdaS3andSNS-FullAccess
5. Paste the lambda_function.py code
6. Add Pillow as a Lambda Layer
7. Set Memory to 1024 MB and Timeout to 2 min 30 sec
8. Add S3 trigger from amzupload-c11-bucket

### Step 4 - Setup SNS Notification
1. Go to AWS SNS Console
2. Create a new Topic - FileCompressedNotification
3. Create Subscription with your email
4. Confirm the email subscription

### Step 5 - Test the Project
1. Upload any image to amzupload-c11-bucket
2. Lambda will trigger automatically
3. Check amzcompress-c11-bucket for the compressed image
4. Check your email for the notification

---

## Key Achievements

- Achieved up to 88% file size reduction automatically
- Supports JPEG and PNG image formats
- Automatic image resizing to maximum 1920x1080 dimensions
- Real-time email notifications with full compression details
- Secure access management using IAM roles
- Fully serverless architecture with no server management required
- S3 event trigger for fully automatic workflow

---

## Author

- Name: Sakshi Adinath Thorat
- LinkedIn: https://linkedin.com/in/sakshi-thorat-7a3989379
- GitHub: https://github.com/iamsakshithorat

---
<img width="1918" height="801" alt="Image" src="https://github.com/user-attachments/assets/9aef0c84-91ba-4a53-aeee-686c7c6ee672" />
<img width="1913" height="858" alt="Image" src="https://github.com/user-attachments/assets/bb106a83-4dce-405d-ad97-7eb382160457" />
<img width="868" height="1600" alt="Image" src="https://github.com/user-attachments/assets/38829faf-769d-466d-ae01-83d1ef20eb95" />
