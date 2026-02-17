# Test CFN Module

A simple CloudFormation module for testing the cfn-cli tool.

## What it does

Creates an S3 bucket with versioning enabled.

## Parameters

- `BucketName` - Name of the S3 bucket (default: my-test-bucket)

## Outputs

- `BucketName` - Name of the created bucket
- `BucketArn` - ARN of the created bucket

## Usage

```yaml
# In your cfn-project.yaml
modules:
  - name: test-bucket
    source: github.com/kddejong/test-cfn-module
    version: v1.0.0
```
