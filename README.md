# Complete AWS S3 Integration Documentation

This comprehensive guide covers both the AWS S3 bucket setup process and the Node.js implementation for file uploads, management, and access control.

---

## ![Image](https://raw.githubusercontent.com/prashant1879/complate-guide-about-aws-s3-with-nodejs/refs/heads/main/image.png)

## 📋 Table of Contents

1. [Overview](#overview)
2. [AWS S3 Bucket Setup](#aws-s3-bucket-setup)
3. [IAM Permissions Setup](#iam-permissions-setup)
4. [Node.js Implementation](#nodejs-implementation)
5. [Configuration Files](#configuration-files)
6. [Usage Examples](#usage-examples)
7. [File Structure](#file-structure)
8. [Security & Production Notes](#security--production-notes)

---

## 🎯 Overview

This production-ready AWS S3 integration in Node.js supports:

- **Dev / Prod buckets** (environment switching)
- **User types**: driver / customer, each with different document types (public/private)
- **Upload single or multiple files**
- **Public documents** are accessible via direct URLs
- **Private documents** are accessed via time-limited signed URLs
- **File management**: upload, get signed URLs, delete files
- **Clean folder structure** based on userId, userType, documentType
- **Automatic file naming** with timestamps and unique identifiers to prevent collisions

This implementation uses AWS SDK v3 for better modularity and includes proper error handling and validation.

---

## 🪣 AWS S3 Bucket Setup

### Goal

- **Two buckets**: e.g. `myapp-dev-bucket`, `myapp-prod-bucket`
- Inside each bucket:
  - Files organized as: `userType/userId/documentType/filename`
- **Profile pictures** = **publicly accessible**
- **Other documents** = **private**, accessed via signed URLs

### Step 1: Sign in to AWS Console

Go to: [https://s3.console.aws.amazon.com/s3](https://s3.console.aws.amazon.com/s3)

### Step 2: Create the "Dev" Bucket

1. Click **"Create bucket"**
2. **Bucket name**: `myapp-dev-bucket` (must be globally unique)
3. **Region**: Select the region you're using in `.env` (e.g. `us-east-1`)
4. Uncheck **"Block all public access"** — but **read carefully below**
   - **Important:** Only uncheck this _if you want to allow public files like profile pictures_ to be accessed.
5. Acknowledge warning if you disable block public access
6. Leave other settings as-is (you can enable versioning if you need it)
7. Click **Create bucket**

🔁 Repeat for **`myapp-prod-bucket`**

### Step 3: Set Up Bucket Policies (Optional, for public-read profile pictures)

Only needed if you want to **allow public-read objects** (like profile pictures) to be directly accessible via S3 URLs.

#### Go to Bucket > Permissions > Bucket policy

Paste this example policy (replace `your-bucket-name` with your actual dev/prod bucket):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicReadOnProfilePictures",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*",
      "Condition": {
        "StringLike": {
          "s3:ExistingObjectTag/documentType": "public"
        }
      }
    }
  ]
}
```

📝 This allows public access **only** to objects tagged with `documentType=public`.

To apply this:

- When uploading profile pictures in code, add a **tag** like:

```js
Tagging: "documentType=public";
```

> Alternatively, just set the object's ACL to `public-read` as shown in the code you have — then **no bucket policy is needed**. AWS generally recommends **avoiding public bucket access**, so the code's approach is better: keep bucket private, and only set `public-read` on specific objects.

---

## 👮 IAM Permissions Setup

Ensure your IAM user (or role) has these permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::myapp-dev-bucket",
        "arn:aws:s3:::myapp-prod-bucket"
      ]
    },
    {
      "Sid": "AllowObjectOperationsWithTagging",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:PutObjectTagging",
        "s3:GetObjectTagging",
        "s3:DeleteObjectTagging"
      ],
      "Resource": [
        "arn:aws:s3:::myapp-dev-bucket/*",
        "arn:aws:s3:::myapp-prod-bucket/*"
      ]
    }
  ]
}
```

Apply this policy to the IAM user or role you're using for the Node.js app (via `.env`).

---

## 💻 Node.js Implementation

### Prerequisites

1. AWS IAM user/role with permissions for S3: `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject` on the relevant buckets.
2. Two buckets (or prefixes) e.g. `myapp-dev-bucket` and `myapp-prod-bucket`.
3. Environment variables set safely (don't commit secrets).
4. Constants file with user types and document types defined.

### Setup

Install required packages:

```bash
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner dotenv lodash
```

### File: `s3Client.js`

```js
// s3Client.js

const {
  S3Client,
  PutObjectCommand,
  GetObjectCommand,
  DeleteObjectCommand,
} = require("@aws-sdk/client-s3");
const { getSignedUrl } = require("@aws-sdk/s3-request-presigner");
const path = require("path");
const crypto = require("crypto");
const {
  DRIVER,
  CUSTOMER,
  PRIVATE,
  PUBLIC,
  S3_PRIVATE_EXPIRY,
} = require("./../helper/constants");
const { get } = require("lodash");

// Load environment variables
require("dotenv").config();
const env = process.env.NODE_ENV;
const REGION = process.env.AWS_REGION; // e.g. 'eu-central-1'
const DEV_BUCKET = process.env.AWS_S3_BUCKET_DEV;
const PROD_BUCKET = process.env.AWS_S3_BUCKET_PROD;
const AWS_ACCESS_KEY_ID = process.env.AWS_ACCESS_KEY_ID;
const AWS_SECRET_ACCESS_KEY = process.env.AWS_SECRET_ACCESS_KEY;

if (!REGION || !DEV_BUCKET || !PROD_BUCKET) {
  throw new Error("Missing AWS region or bucket names in env");
}

const s3Client = new S3Client({
  region: REGION,
  credentials: {
    accessKeyId: AWS_ACCESS_KEY_ID,
    secretAccessKey: AWS_SECRET_ACCESS_KEY,
  },
  signatureVersion: "v4",
});

// Helper to choose bucket based on environment label
function getBucket() {
  return env === "prod" || env === "production" ? PROD_BUCKET : DEV_BUCKET;
}

// Build S3 key path: userType/userId/documentType/filename
function buildKey({ userType, userId, documentType, originalName }) {
  // Sanitize inputs as needed
  const name = path.basename(originalName).replace(/\s+/g, "_");
  const unique = crypto.randomBytes(2).toString("hex"); // to avoid collisions
  const filename = `${Date.now()}_${unique}_${name}`;

  return `${userType}/${userId}/${documentType}/${filename}`;
}

// Upload file(s) function
// files: array of { buffer, mimetype, originalname }
// options:
//   userType: 'driver' | 'customer'
//   userId: string
//   documentType: 'public' | 'private'

async function uploadFiles({ files, userType, userId, documentType }) {
  if (!files || !Array.isArray(files) || files.length === 0) {
    throw new Error("No files to upload");
  }
  if (!userType || !userId || !documentType) {
    if (![DRIVER, CUSTOMER].includes(userType)) {
      throw new Error("userType must be either 'driver' or 'customer'");
    }
    if (![PRIVATE, PUBLIC].includes(documentType)) {
      throw new Error("documentType must be either 'private' or 'public'");
    }
    throw new Error("userType, userId and documentType are required");
  }
  const isPublic = documentType === PUBLIC; // if public, make ACL public-read
  const bucket = getBucket();

  const uploaded = [];

  for (const file of files) {
    const requestKey = file.fieldname; // e.g. 'document', 'profilePicture' etc

    const key = buildKey({
      userType,
      userId,
      documentType,
      originalName: file.originalname,
    });
    const params = {
      Bucket: bucket,
      Key: key,
      Body: file.buffer,
      ContentType: file.mimetype,
      Tagging: isPublic ? "documentType=public" : undefined, // because of policy of bucket DO NOT CHANGE
    };
    const command = new PutObjectCommand(params);

    await s3Client.send(command);
    let private_link = null;
    if (!isPublic) {
      // get signed URL for private files
      private_link = await getLinks({
        items: [{ bucket, key }],
      });
      private_link = private_link.map((x) => x.s3url)[0];
    }
    const s3url = isPublic ? getPublicUrl(key) : private_link;

    uploaded.push({
      key: requestKey,
      s3key: key,
      s3url, // only for profile pictures
      documentType,
    });
  }

  return uploaded; // Array of objects with key, bucket, publicUrl/null
}

// get signed links for private files
// input: array of objects with bucket and key (from upload or from DB), plus expiry
async function getLinks({ items }) {
  if (!items || !Array.isArray(items) || items.length === 0) {
    throw new Error("No items for signed links");
  }
  const result = [];
  const bucket = getBucket();

  for (const item of items) {
    const { key } = item;
    if (!key) {
      throw new Error("Each item must have key");
    }
    const getObjectParams = {
      Bucket: bucket,
      Key: key,
    };
    const command = new GetObjectCommand(getObjectParams);
    const signedUrl = await getSignedUrl(s3Client, command, {
      expiresIn: S3_PRIVATE_EXPIRY,
    });
    result.push({
      s3key: key,
      s3url: signedUrl,
      expiresIn: S3_PRIVATE_EXPIRY,
    });
  }

  return result;
}

async function deleteFileFromS3({ key }) {
  if (!key) throw new Error("Missing required 'key' for S3 deletion");

  const params = {
    Bucket: getBucket(),
    Key: key,
  };

  const command = new DeleteObjectCommand(params);

  try {
    await s3Client.send(command);
    return true;
  } catch (err) {
    throw new Error("No key provided");
  }
}

function getPublicUrl(key) {
  if (!key) {
    throw new Error("No key provided");
  }
  return `https://${getBucket()}.s3.${REGION}.amazonaws.com/${key}`;
}

module.exports = {
  uploadFiles,
  getLinks,
  getPublicUrl,
  deleteFileFromS3,
};
```

---

## ⚙️ Configuration Files

### Constants File Reference

The implementation requires a constants file (`./../helper/constants`) with the following exports:

```js
// constants.js
module.exports = {
  DRIVER: "driver",
  CUSTOMER: "customer",
  PRIVATE: "private",
  PUBLIC: "public",
  S3_PRIVATE_EXPIRY: 3600, // 1 hour in seconds
};
```

### Environment Variables

Create a `.env` file with the following variables:

```ini
NODE_ENV=development
AWS_REGION=eu-central-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_access_key
AWS_S3_BUCKET_DEV=your-dev-bucket-name
AWS_S3_BUCKET_PROD=your-prod-bucket-name
```

---

## 📖 Usage Examples

### Upload Files

```js
const { uploadFiles } = require("./s3Client");

// Upload public files (accessible via direct URL)
const publicFiles = await uploadFiles({
  files: [fileObject], // Array of multer file objects
  userType: "driver",
  userId: "12345",
  documentType: "public",
});

// Upload private files (require signed URLs)
const privateFiles = await uploadFiles({
  files: [fileObject],
  userType: "customer",
  userId: "67890",
  documentType: "private",
});
```

### Get Signed URLs for Private Files

```js
const { getLinks } = require("./s3Client");

const signedUrls = await getLinks({
  items: [
    { key: "driver/12345/private/document.pdf" },
    { key: "customer/67890/private/license.jpg" },
  ],
});
```

### Delete Files

```js
const { deleteFileFromS3 } = require("./s3Client");

await deleteFileFromS3({
  key: "driver/12345/private/old-document.pdf",
});
```

### Get Public URL

```js
const { getPublicUrl } = require("./s3Client");

const publicUrl = getPublicUrl("driver/12345/public/profile.jpg");
// Returns: https://your-bucket.s3.eu-central-1.amazonaws.com/driver/12345/public/profile.jpg
```

---

## 📂 File Structure

### S3 Bucket Structure

You don't need to manually create folders — S3 is flat. The code automatically creates "folders" by using `/` in the `Key`, like:

```
bucket/
├── driver/
│   └── {userId}/
│       ├── public/
│       │   └── {timestamp}_{unique}_{filename}
│       └── private/
│           └── {timestamp}_{unique}_{filename}
└── customer/
    └── {userId}/
        ├── public/
        │   └── {timestamp}_{unique}_{filename}
        └── private/
            └── {timestamp}_{unique}_{filename}
```

### Example File Paths

```
driver/12345/public/1703123456_a1b2_profile.jpg
driver/12345/private/1703123457_c3d4_license.pdf
customer/67890/public/1703123458_e5f6_avatar.png
customer/67890/private/1703123459_g7h8_document.docx
```

---

## 🌐 Accessing Files

### Public Files (like profile pictures)

Public files can be accessed directly via:

```
https://myapp-dev-bucket.s3.amazonaws.com/driver/12345/public/image1.jpg
```

### Private Files

Private files (license, documents, etc.) require a **signed URL**, which the backend provides with `getLinks()`.

---

## 🔒 Security & Production Notes

- **Validate user's identity and permissions** before allowing uploads or link generations
- **Set appropriate file size limits** and allowed MIME types
- **For public files**, ensure that exposing "public-read" is acceptable for your use case
- **Use proper error handling** and logging
- **Configure bucket policies** so that private objects are not publicly listable
- **Consider using S3 encryption (SSE)** for sensitive data
- **The implementation uses 2-byte random hex strings** for collision avoidance - adjust as needed
- **Private file URLs expire** based on `S3_PRIVATE_EXPIRY` constant (default 1 hour)

---

## ✅ Summary

| Item             | Dev Bucket                                         | Prod Bucket         |
| ---------------- | -------------------------------------------------- | ------------------- |
| Bucket name      | `myapp-dev-bucket`                                 | `myapp-prod-bucket` |
| Public access    | Optional per-object via `public-read` ACL          |                     |
| Folder structure | `userType/userId/documentType/filename`            |                     |
| Permissions      | IAM policy with Get/Put/List/Delete                |                     |
| Security         | Profile pictures only public, rest via signed URLs |                     |

---

## 🚀 Next Steps

1. **Set up your AWS S3 buckets** following the bucket setup guide
2. **Configure IAM permissions** for your application
3. **Install required packages** and set up environment variables
4. **Create the constants file** with your application-specific values
5. **Implement the s3Client.js** in your project
6. **Test the integration** with sample files
7. **Deploy to production** with proper security measures

---

Want to Learn More? 🤓
If you're interested in diving deeper into Node.js, DevOps, and other tech topics, follow me on Medium for more insightful articles and guides! ✨

👉 Follow me on [Medium] [https://prashant1879.medium.com/](https://prashant1879.medium.com/)! 📚

Stay tuned and keep coding! 👨‍💻👩‍💻
