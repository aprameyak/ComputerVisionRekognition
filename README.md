# ComputerVisionRekognition

A script that labels objects in an image stored in S3 using AWS Rekognition.

## Overview

ComputerVisionRekognition runs locally and analyzes an image file in an AWS S3 bucket with AWS Rekognition, printing the objects it finds with a confidence score for each.

## Features

- Detects objects in images stored in S3
- Labels each object with a confidence score
- Uses AWS credentials from the local AWS CLI configuration
- Runs locally as a single script

## Tech Stack

- **Language:** Python
- **Tools:** AWS Rekognition, AWS S3, AWS IAM

## Architecture

A single script, `rekog.py`, that uses the `boto3` Rekognition client to call `detect_labels` on an S3 object and prints the labels.

## Getting Started

### Prerequisites

- Python 3
- AWS CLI configured with `aws configure`
- An S3 bucket with an image and IAM permissions for S3 and Rekognition

### Installation

```sh
git clone https://github.com/aprameyak/ComputerVisionRekognition.git
cd ComputerVisionRekognition
pip install boto3
```

### Usage

Set `bucket_name` and `image_file` at the top of `rekog.py`, then run:

```sh
python rekog.py
```

The script requests up to 10 labels with a minimum confidence of 80.

## License

MIT. See [LICENSE](LICENSE).
