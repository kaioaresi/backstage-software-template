# AWS S3 Bucket Template

This is a Backstage template for creating a new AWS S3 Bucket.

## Overview

This template provides a standardized way to provision a new S3 bucket. It sets up a new GitLab repository with the basic infrastructure configuration.

## Parameters

The template requires the following parameters:

| Name          | Title         | Description                                               | Type   |
|---------------|---------------|-----------------------------------------------------------|--------|
| `name`        | Bucket Name   | Unique name for the S3 bucket (will be prefixed/suffixed). | string |
| `environment` | Environment   | The environment for the bucket (dev, qa, staging, prod).  | string |
| `owner`       | Owner Group   | The owner of the bucket.                                  | string |

## Template Steps

When you use this template, it performs the following steps:

1.  **Fetch Base:** Fetches the base skeleton for the S3 bucket configuration.
2.  **Publish:** Creates a new private repository on GitLab and pushes the generated code.
3.  **Register:** Registers the new resource in the Backstage catalog.

## Output

After the template is executed, you will get the following links:

*   **Repository:** A link to the newly created GitLab repository.
*   **Open in catalog:** A link to the resource's page in the Backstage catalog.
