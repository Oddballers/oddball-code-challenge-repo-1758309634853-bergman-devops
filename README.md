# oddball-code-challenge-repo-1758309634853-bergman-devops

# Coding Challenge

## Problem Description
Josh, for the Devops position, you will be tasked with creating a simple Rust application that integrates with AWS services using Terraform. This challenge is designed to assess your skills at an intermediate level. You will need to read from a configuration file, set up an AWS S3 bucket, and deploy a basic application.

## Requirements
- Create a Rust application that reads configuration settings from a JSON file.
- Use Terraform to provision an AWS S3 bucket based on the configuration.
- Implement error handling in your Rust application.
- Ensure that the application can run in a local environment and deploy the resources defined in Terraform.

## Technical Specifications  
- Language: Rust
- Configuration file format: JSON
- Infrastructure as Code Tool: Terraform
- Use the AWS provider in Terraform
- Application must handle various error scenarios gracefully.

## Starter Files

### File 1: `main.rs`
```rust
use std::fs::File;
use std::io::{self, Read};
use serde::{Deserialize};
use serde_json::Result;

#[derive(Deserialize)]
struct Config {
    bucket_name: String,
}

fn read_config(file_path: &str) -> Result<Config> {
    let mut file = File::open(file_path).expect("Unable to open file");
    let mut data = String::new();
    file.read_to_string(&mut data).expect("Unable to read file");
    let config: Config = serde_json::from_str(&data)?;
    Ok(config)
}

fn main() {
    let config = read_config("config.json").unwrap();
    println!("Bucket name: {}", config.bucket_name);
    // Intentional bug: Unused variable
    let unused_var = 42; 
}
```

### File 2: `main.tf`  
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = var.bucket_name
  acl    = "private"
}

variable "bucket_name" {
  type = string
}
```

### File 3: `config.json`
```json
{
    "bucket_name": "my-unique-bucket-name"
    "region": "us-east-1"
}
```

## Sample Data 
The `config.json` file serves as the sample data, containing a bucket name and region as configuration settings.

## Evaluation Criteria
- Correctness of the Rust application and its ability to read the configuration file.
- Proper handling of errors in both Rust and Terraform configurations.
- The ability to provision the S3 bucket successfully using Terraform.
- Code quality and adherence to best practices in Rust.

## Submission Instructions
Please submit your solution as a zip file containing the following:
- `main.rs`
- `main.tf`
- `config.json`
- Include a README file explaining how to run your application and deploy the infrastructure.