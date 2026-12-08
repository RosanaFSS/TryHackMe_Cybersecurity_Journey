<h1 align="left">The Forgotten Access Key</h1>

<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=AWS%20IAM&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Medium-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Dec 08%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 

<p>I found a forgotten access key, remediated it, and learned how to approach and implement credentials management securely. </p>
<br>
 
<p align="left"><strong>Scenario</strong><br>

An engineer creates an AWS access key to run a deployment script. The script works, the project is deployed, and the key is forgotten, still active, never rotated, saved in a config file somewhere.<br>

If the key is leaked, an attacker would have persistent, long-lived access to the environment.<br>

This is one of the most common credential hygiene misconfigurations in AWS.<br><br>

The breach happened through a chain of credential failures:<br>

- <strong>Credential stuffing into GitHub</strong> - The attackers tested stolen email/password combinations against GitHub accounts. They found a valid login and gained access to Uber's private GitHub repositories. There was no MFA enforcement.<br>
- <strong>Access key leak</strong> - Inside one of the private repositories, the attackers found AWS access keys hardcoded in the source code.<br>
- <strong>S3 data exfiltration</strong> - Using the keys, the attackers authenticated to the AWS account and proceeded to access and download 16 unencrypted database backup files from S3.<br>
- <strong>Ransom and cover-up</strong> - The attackers demanded payment, and Uber's Chief Security Officer paid the ransom and covered the incident as a vulnerability disclosure.<br><br>

Core Failured<br>

- <strong>Long-lived access keys with no rotation</strong> - They provide persistent access with no expiration.<br>
- <strong>Source code hardcoded keys</strong> - Access keys were stored in the application code instead of a secrets management system or replaced with temporary role-based credentials.<br>
- <strong>No MFA</strong> - Access to GitHub or AWS did not require MFA for power users.<br>
- <strong>Over-privileged access</strong> - The keys provided broad access to S3 data stores.<br>
- <strong>No monitoring or alerting</strong> - There was no detection for unusual API activity patterns, such as S3 bulk downloads.</p>

<br>

<p><strong>Learning Objectives</strong><br>
  
- Learn how to use the IAM credentials report to audit access keys<br>
- Identify stale or unused access keys<br>
- Rotate access keys, deactivate, and delete obsolete keys<br>
- Enable and enforce MFA on IAM users<br>
- Understand why and how to use temporary credentials</p>

<p><strong>Prerequisites</srong><br>

- Being able to set up your environment ([First Steps Into AWS room](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md))<br>
- Basic Linux commands (Linux Fundamentals room)<br>
- Have a basic understanding of the IAM service ([Introduction to IAM room](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md))</p>

<br>

> What AWS service would you use to remediate the hardcoded keys misconfiguration??<br>
> <code>Secrets Manager</code>

<br>


> What AWS service can you use to monitor key usage?<br>
> <code>CloudTrail</code>

<br>

> What other S3 actions are allowed in the group policy (listed alphabetically)?<br>
> <code>GetBucketLocation,ListAllMyBuckets</code>

<br>

> What should you always do before deleting access keys?<br>
> <code>wait</code>

<br>

> What is the flag retrieved at the end?<br>
> <code>THM{-------_----_--_-----}</code>

<br>

> What is the default lifetime (in hours) for a set of temporary credentials?<br>
> <code>1</code>

<br>

> What guardrail should you implement if planning to use long-lived access keys?<br>
> <code>Key rotation schedule</code>

<br>

> What is the flag found in the reports?<br>
> <code>THM{-----_----_---}</code>

<br>

> What is the flag retrieved after executing the helper function?<br>
> <code>THM{--_----_------}</code>



<br>
<br>

<img width="1906" height="233" alt="image" src="https://github.com/user-attachments/assets/6ab09f30-ae7a-430f-8dc5-eff350bac7a3" />

<br>
<br>

<img width="1864" height="102" alt="image" src="https://github.com/user-attachments/assets/db608b2a-4e4e-437f-aaa2-93c42545b149" />


<br>
<br>

```bash
$ ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
$ echo "Account ID: ${ACCOUNT_ID}"
```

```bash
$ BUCKET_NAME="thm-app-data-${ACCOUNT_ID}"
```

```bash
$ echo "Bucket:${BUCKET_NAME}"
```

```bash
$ aws iam get-credential-report \
    --query 'Content' \
    --output text | base64 --decode > credential-report.csv
```

```bash
$ cat credential-report.csv
```

```bash
$ python3 -c "
import csv
cols = ['user','mfa_active','access_key_1_active','access_key_1_last_used_date',
        'access_key_2_active','access_key_2_last_used_date']
for row in csv.DictReader(open('credential-report.csv')):
    print('---')
    for c in cols: print(f'  {c}: {row.get(c, \"N/A\")}')
"
```

<img width="1901" height="562" alt="image" src="https://github.com/user-attachments/assets/1f75a67e-ef7c-4895-952e-0f95530bd695" />

<br>
<br>

```bash
$ aws iam list-access-keys \
    --user-name dev-keyleaks
```

```bash
$ KEY1_ID=$(aws iam list-access-keys \
       --user-name dev-keyleaks \
       --query "AccessKeyMetadata[0].AccessKeyId" \
       --output text)
```


```bash
$ KEY2_ID=$(aws iam list-access-keys \
       --user-name dev-keyleaks \
       --query "AccessKeyMetadata[1].AccessKeyId" \
       --output text)
```

```bash
$ aws iam get-access-key-last-used \
    --access-key-id $KEY1_ID
```


```bash
$ aws iam get-access-key-last-used \
    --access-key-id $KEY2_ID
```

```bash
$ aws iam list-mfa-devices \
    --user-name dev-keyleaks
```

<img width="1901" height="902" alt="image" src="https://github.com/user-attachments/assets/cb92e275-d103-46f8-8353-3cbb2726d524" />

<br>
<br>

```bash
$ aws iam list-attached-user-policies \
    --user-name dev-keyleaks
```

```bash
$ aws iam list-groups-for-user \
    --user-name dev-keyleaks
```


```bash
$ aws iam list-attached-group-policies \
    --group-name AppDataReaders
```

```bash
$ POLICY_VERSION=$(aws iam get-policy \
    --policy-arn "arn:aws:iam::${ACCOUNT_ID}:policy/AppDataReadersPolicy" \
    --query 'Policy.DefaultVersionId' --output text)
```

<br>
<br>

```bash
$ aws iam update-access-key \
    --user-name dev-keyleaks \
    --access-key-id $KEY2_ID \
    --status Inactive
```


```bash
$ aws iam delete-access-key \
    --user-name dev-keyleaks \
    --access-key-id $KEY2_ID
```

<p><em>Rotate the access key.</em></p>

```bash
$ aws iam create-access-key \
    --user-name dev-keyleaks
```

```bash
$ aws configure set aws_access_key_id [REPLACE_WITH_NEW_KEY_ID] --profile dev-keyleaks
```

```bash
$ aws configure set aws_secret_access_key [REPLACE_WITH_NEW_KEY_SECRET] --profile dev-keyleaks
```


```bash
$ aws configure set region us-east-1 --profile dev-keyleaks
```

```bash
$ aws sts get-caller-identity --profile dev-keyleaks
```

```bash
$ aws s3 ls s3://${BUCKET_NAME}/ --profile dev-keyleaks
```

```bash
$ aws iam update-access-key \
    --user-name dev-keyleaks \
    --access-key-id $KEY1_ID \
    --status Inactive
```


```bash
$ aws iam delete-access-key \
    --user-name dev-keyleaks \
    --access-key-id $KEY1_ID
```

<p><em>Enable MFA for the user.</em></p>

<img width="1880" height="590" alt="image" src="https://github.com/user-attachments/assets/4d9ddaf9-a73b-420a-a236-261d97c2900d" />

<br>
<br>

<img width="1901" height="630" alt="image" src="https://github.com/user-attachments/assets/a93bd0c6-a1ab-44c4-b0db-5bd3828ee4b7" />




<br>
<br>

```bash
$ aws iam list-access-keys \
    --user-name dev-keyleaks
```

```bash
$ aws iam list-mfa-devices \
    --user-name dev-keyleaks
```

```bash
$ aws lambda invoke \
    --function-name AWS202-VerifyRemediation \
    --payload '{}' \
    /tmp/verify-task4.json && python3 -m json.tool /tmp/verify-task4.json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
{
    "active_key_count": 1,
    "key_check": "PASS",
    "mfa_device_count": 1,
    "mfa_check": "PASS",
    "status": "PASS",
    "flag": "THM{-------_----_--_-----}"
}
```


<p><em>Temporary Credentials</em><br>

- Create an IAM role with the required permissions.<br>
- Allow the user (or service) to assume the role.<br>
- The role issues temporary credentials that expire automatically.</p>


```bash
$ cat > /tmp/trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::${ACCOUNT_ID}:user/dev-keyleaks"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
EOF
```


```bash
$ aws iam create-role \
    --role-name DevS3ReadRole \
    --assume-role-policy-document file:///tmp/trust-policy.json \
    --permissions-boundary "arn:aws:iam::${ACCOUNT_ID}:policy/Room22-DevS3ReadBoundary" \
    --description "Developer role for S3 read access - requires MFA"
```


```bash
$ aws iam put-role-policy \
  --role-name DevS3ReadRole \
  --policy-name S3ReadAccess \
  --policy-document "{
    \"Version\": \"2012-10-17\",
    \"Statement\": [{
      \"Sid\": \"S3ReadSpecificBucket\",
      \"Effect\": \"Allow\",
      \"Action\": [\"s3:GetObject\", \"s3:ListBucket\"],
      \"Resource\": [
        \"arn:aws:s3:::${BUCKET_NAME}\",
        \"arn:aws:s3:::${BUCKET_NAME}/*\"
      ]
    }]
  }"
```


```bash
$ CREDS=$(aws sts assume-role \
    --profile dev-keyleaks \
    --role-arn "arn:aws:iam::${ACCOUNT_ID}:role/DevS3ReadRole" \
    --role-session-name dev-session \
    --serial-number "arn:aws:iam::${ACCOUNT_ID}:mfa/dev-keyleaks-mfa" \
    --token-code ****** \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' \
    --output text)
```

```bash
$ export AWS_ACCESS_KEY_ID=$(echo $CREDS | awk '{print $1}')
```

```bash
$ export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | awk '{print $2}')
```

```bash
$ export AWS_SESSION_TOKEN=$(echo $CREDS | awk '{print $3}')
```

```bash
$ aws sts get-caller-identity
```


```bash
$ aws s3 ls s3://${BUCKET_NAME}/
```


```bash
$ aws s3 cp s3://${BUCKET_NAME}/reports/quarterly-review.txt -
```


<img width="1917" height="267" alt="image" src="https://github.com/user-attachments/assets/0e8d5e9a-47ba-45fd-9ebf-484797ffbd75" />

<br>
<br>


```bash
$ unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```


```bash
$ aws lambda invoke \
    --function-name AWS202-VerifySecureBuild \
    --payload '{}' \
    /tmp/verify-task5.json && python3 -m json.tool /tmp/verify-task5.json
```

<img width="1910" height="352" alt="image" src="https://github.com/user-attachments/assets/4694ebe2-5483-4c7f-a861-9fe3acf26ed8" />



<br>
<br>
<br>
<p>✅ &nbsp;&nbsp; Lab <em>The Forgotten Access Key</em></p>

|<img width="900px" src="https://github.com/user-attachments/assets/d78dfa48-5b58-4429-99c7-68d236f7518c">|
|:----|

<br>
<p>🌌 &nbsp;&nbsp; Learning Path &nbsp; <em>Defensing AWS</em></p>


|🌌 &nbsp;&nbsp; Module &nbsp; <em>Welcome to AWS</em> (88%)<br><br><br>1 &nbsp; · &nbsp; [First Steps Into AWS](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md)<br><img width="420px" src="https://github.com/user-attachments/assets/00c44dba-4319-4938-a7b4-e95da459553e"><br><br>2 &nbsp; · &nbsp; [Shared Responsibility Model](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/2%20%C2%B7%20Shared%20Responsibility%20Model.md)<br><img width="420px" src="https://github.com/user-attachments/assets/d0ea29fa-e144-420b-8901-775d2cbe9018"><br><br>3 &nbsp; · &nbsp; [Introduction to IAM](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md)<br><img width="420px" src="https://github.com/user-attachments/assets/0cb8c7c8-f924-4eb0-ad4b-b898b4ea23eb"><br><br>4 &nbsp; · &nbsp; [Introduction to Cloud Networking](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/4%20%C2%B7%20Introduction%20to%20Cloud%20Networking.md)<br> <img width="420px" src="https://github.com/user-attachments/assets/bd505cf7-6b33-4122-842e-7779e9c7924f"><br><br>5 &nbsp; · &nbsp; [Introduction to Cloud Computing](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/5%20%C2%B7%20Introduction%20to%20Cloud%20Computing.md)<br>  <img width="420px" src="https://github.com/user-attachments/assets/005f8c25-50cb-4bc8-8c1a-575c5f09d4aa"><br><br>6 &nbsp; · &nbsp; Introduction to Cloud Storage<br><img width="420px" src="https://github.com/user-attachments/assets/54f94834-2f7a-4d7b-a64f-cbd6bf760b12"><br><br>7 &nbsp; · &nbsp; Introduction to AWS Security Tools<br><img width="420px" src="https://github.com/user-attachments/assets/9142d54e-2ef2-4dd9-8624-74a0631d5bcf"><br><br>|🌌 &nbsp;&nbsp; Module <em>Identity and Access Management</em> (71%)<br><br><br>1 &nbsp; · &nbsp; [The Over-Privileged User](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Identity%20and%20Access%20Management/1%20%C2%B7%20The%20Over-Privileged%20User.md)<br><img width="420px" src="https://github.com/user-attachments/assets/df3c3fd7-5dae-47d6-8b4f-1e9264bf24b1"><br><br>2 &nbsp; · &nbsp; [The Forgotten Access Key]()<br><img width="420px" src="https://github.com/user-attachments/assets/22e34d22-7ed2-4706-8abc-628f40c36961"><br><br>3 &nbsp; · &nbsp; [The Overpowered Role]()<br><img width="420px" src="https://github.com/user-attachments/assets/ab3b5379-dab3-47d4-b6a3-6149aadf2c16"><br><br>4 &nbsp; · &nbsp; [The Silence of the IAMs]()<br> <img width="420px" src="https://github.com/user-attachments/assets/1e42ce9c-2be6-46ce-8c24-018499e8a475"><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>|
|:---|:---|


<br>
<p align="center"><strong>2026 Dec</strong> My TryHackMe Journey</p>
<div align="center"><h6>

|Lab<br>Name<br><br>|Labs<br>Completed<br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>All<br>Time<br>|Global<br>Monthly<br><br>|Brazil<br>All<br>Time<br>|Brazil<br>Monthly<br><br>|Followers<br><br><br>|Day<br><br><br> |Cap.<br>Score<br><br>|
|:-------------------|:--------------------|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|---------------:|--------------------:|
|The Forgotten Access<br><br>                                                                                                                                                                                            |1,374<br><br>| 211,546<br><br>| 107<br><br>| 13ʳᵈ<br><br>|35%<br><br> | 1ˢᵗ<br><br>|208ᵗʰ<br><br>|2,058<br><br>|8<br><br> |107<br><br>  |
|[The Over-Privileged User](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Identity%20and%20Access%20Management/1%20%C2%B7%20The%20Over-Privileged%20User.md)<br><br>  |1,373<br><br>| 211,514<br><br>| 107<br><br>| 13ʳᵈ<br><br>|35%<br><br> | 1ˢᵗ<br><br>|200ᵗʰ<br><br>|2,058<br><br>|8<br><br> |107<br><br>  |
|Gone Phishing<br><br>                                                                                                                                                                                                   |1,372<br><br>| 211,498<br><br>| 107<br><br>| 13ʳᵈ<br><br>|35%<br><br> | 1ˢᵗ<br><br>|193ʳᵈ<br><br>|2,058<br><br>|5<br><br> |107<br><br>  |
|[Introduction to Cloud Computing](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/5%20%C2%B7%20Introduction%20to%20Cloud%20Computing.md) 🔗<br>    |1,371<br><br>| 211,210<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>  | 1ˢᵗ<br><br>| 36ᵗʰ<br><br> |2,034<br><br>|2<br><br> |107<br><br>  |
|[Introduction to Cloud Networking](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/4%20%C2%B7%20Introduction%20to%20Cloud%20Networking.md) 🔗<br>  |1,370<br><br>| 211,146<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>  | 1ˢᵗ<br><br>| 32ⁿᵈ<br><br> |2,034<br><br>|2<br><br> |107<br><br>  |   
|[CryptoCabana](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/CTF%20%C2%B7%20%20Hacker%20Holidays/CryptoCabana%20-%20%F0%9F%9A%A9%20Medium.md) 🚩<br><br>                            |1,369<br><br>| 211,082<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>  | 1ˢᵗ<br><br>| 27ᵗʰ<br><br> |2,031<br><br>|2<br><br> |107<br><br>  |    
|[Key Under the Mat](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Advent%20of%20Cyber%202026/02%20-%20Key%20Under%20the%20Mat.md) 🔗<br><br>                                        |1,368<br><br>| 210,899<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 142ⁿᵈ<br><br>|2,031<br><br>|2<br><br> |107<br><br>  |     
|[Introduction to IAM](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md) 🔗<br><br>                          |1,367<br><br>| 210,822<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 200ᵗʰ<br><br>|2,031<br><br>|2<br><br> |107<br><br>  |      
|[Shared Responsibility Model](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/2%20%C2%B7%20Shared%20Responsibility%20Model.md) 🔗<br><br>          |1,366<br><br>| 210,690<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 213ʳᵈ<br><br>|2,029<br><br>|2<br><br> |107<br><br>  |       
|[First Steps Into AWS](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md) 🔗<br><br>                      |1,365<br><br>| 210,640<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 211ˢᵗ<br><br>|2,029<br><br>|2<br><br> |107<br><br>  |      
|[The Uninvited Guest](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Advent%20of%20Cyber%202026/01%20-%20The%20Uninvited%20Guest.md) 🔗<br><br>                                      |1,364<br><br>| 210,566<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 271ˢᵗ<br><br>|2,027<br><br>|2<br><br> |107<br><br>  |

<div></h6>

  
<br>


|<p align="center"><strong>Stats</strong><br><br><img width="400px"  src="https://github.com/user-attachments/assets/bcf9a7f5-f072-4eef-83d1-4f8d99837180"><br><br><code>13ʳᵈ</code> &nbsp;&nbsp; Global All Time<br><br><img width="1000px" src="https://github.com/user-attachments/assets/986075ec-1e88-4aee-a606-7fc3321e568c"><br><br><code>1ˢᵗ</code> &nbsp;&nbsp; Brazil All Time<br><br><img width="1000px" src="https://github.com/user-attachments/assets/17bad921-1157-4826-9a99-37c4df94e34c"></p>|
|:-----|
