# IAM

## What is AWS IAM

![](https://www.notion.so/dongwoo/IAM-7142ae24d23f4cc9aba50329266bddbc#a1b714916bca4e08ba705bcf0895413f)

AWS 서비스에 IAM키를 등록해놓으면 해당 IAM 키를 가지고 있는 User만이 접근할 수 있다. (Permission지정)

## Describe a IAM Policies (JSON format)

![](https://www.notion.so/dongwoo/IAM-7142ae24d23f4cc9aba50329266bddbc#7013c8cc91054490841a572a8f5a734d)

AWS 내에서 permission을 설명하는데 사용되는 JSON형식 (IAM)

- Sid : 누구 /  무엇을 허용할것인지
- Action : 어떤 작업을 허용할 것인지
- Condition : 승인을 위해 충족되어야 하는 조건
- Resource : 권한이 부여된 작업이 수행하는 Resource (AWS 서비스)

## Step to assign the user /  group

![](https://www.notion.so/dongwoo/IAM-7142ae24d23f4cc9aba50329266bddbc#36e12195a389473592b44d841cccd1c9)

## Use case

![](https://www.notion.so/dongwoo/IAM-7142ae24d23f4cc9aba50329266bddbc#36e12195a389473592b44d841cccd1c9)

기존 EC2 → S3 bucket으로 접근을 하면 보안상 위험
중간에 IAM role을 지정해서 보안을 강화 (S3 접근 권한을 지정 가능)