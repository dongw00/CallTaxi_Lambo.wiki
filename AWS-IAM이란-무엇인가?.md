# AWS IAM
![](https://www.brandeps.com/logo-download/A/AWS-Iam-01.png)
## What is AWS IAM

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F5dd55c4c-11f2-41ca-b468-70a1b1b6eae9%2FUntitled.png)

AWS 서비스에 IAM키를 등록해놓으면 해당 IAM 키를 가지고 있는 User만이 접근할 수 있다. (Permission지정)

## Describe a IAM Policies (JSON format)

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ffa3032b2-98f4-45d6-9a26-52995d6523a6%2FUntitled.png)

AWS 내에서 permission을 설명하는데 사용되는 JSON형식 (IAM)

- Sid : 누구 /  무엇을 허용할것인지
- Action : 어떤 작업을 허용할 것인지
- Condition : 승인을 위해 충족되어야 하는 조건
- Resource : 권한이 부여된 작업이 수행하는 Resource (AWS 서비스)

## Step to assign the user /  group
![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F269115cd-e87f-400f-9cf8-81128e527d48%2FUntitled.png?width=1150)

## Use case

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F54a03a6b-e390-49ff-bd62-a6eaee41e26d%2FUntitled.png)

기존 EC2 → S3 bucket으로 접근을 하면 보안상 위험
중간에 IAM role을 지정해서 보안을 강화 (S3 접근 권한을 지정 가능)