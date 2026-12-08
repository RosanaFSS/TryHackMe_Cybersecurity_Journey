<h1 align="left">The Overpowered Role</h1>

<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=AWS%20IAM&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Medium-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Dec 08%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 

<p align="left"><strong>Scenario</strong><br>

An application runs on an EC2 instance. It has the basic requirements to read from a specific S3 bucket, but "someone" created an IAM role with S3 full access and wildcards in the policy. The application works, so nobody complained or revisited the permissions.<br>

I will take on the role of a security analyst to investigate this misconfiguration, understand why it is bad, and learn to build it securely from day one.<br>

The security incident attack chain was:<br>

- <strong>Initial Access</strong> - The attacker sent a crafted HTTP request to the WAF, exploiting an SSRF vulnerability to make arbitrary HTTP requests on internal addresses on behalf of the attacker.<br>
- <strong>Credential Theft</strong> - The attacker targeted the IMDS endpoint, and since the instance was running IMDSv1, there was no authentication required, and the response returned the role name. A second request using the identified role provided role credentials.<br>
- <strong>Privilege Inventory</strong> - With the temporary credentials, the attacker listed all buckets and identified the ones storing sensitive information.<br>
- <strong>Exfiltration</strong> - The attacker then used the S3 sync command to download sensitive information from the buckets, including names, dates of birth, Social Security numbers, credit scores, and bank accounts for over 100 million individuals.<br>
- <strong>Discovery</strong> - The breach was not detected by Capital One's own monitoring. It was discovered by an external security researcher who identified publicly posted data. The FBI was notified, and the attacker was identified through metadata in the exfiltrated files.<br>

Core Failures<br>

- <strong>Over-privileged instance role</strong> - The WAF role had broad S3 permissions.<br>
- <strong>IMDSv1 enabled</strong> - This is an insecure configuration because it returns role credentials in response to simple HTTP GET requests. Any well-crafted SSRF would be able to retrieve credentials unauthenticated.<br>
- <strong>No access control</strong> - Per-bucket access control to limit requests to come from within the VPC, through VPC endpoints, would have prevented the stolen credentials from being used externally.<br>

<strong>Learning Objectives</strong><br>
  
- Understand how EC2 instance profiles and IAM roles work together<br>
- Understand how IMDS can expose role credentials<br>
- Identify over-privileged roles<br>
- Remediate and enforce IAM security best practices<br>
- Build a secure service role from day one<br>

<p><strong>Prerequisites</srong><br>

- Being able to set up your environment ([First Steps Into AWS room](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md))<br>
- Basic Linux commands (Linux Fundamentals room)<br>
- Have a basic understanding of the IAM service ([Introduction to IAM room](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md))</p>

<br>

> What is one of the misconfigurations that led to the data breach and is the main theme of this room?<br>
> <code>over-privileged instance role</code>

<br>

> What is the name of the other policy attached to the instance role?<br>
> <code>AmazonSSMManagedInstanceCore</code>

<br>

> Which flag was retrieved from the financial bucket?<br>
> <code>THM{-----_--_---}</code>

<br>

> What is the flag for this task?<br>
> <code>THM{--_----_----}</code>

<br>

> What is the flag for this task?<br>
> <code>THM{-------_---_-------}</code>

<br>
<br>

```bash
$ ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

<p><emMList all instances.</em></p>


```bash
$ aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query "Reservations[*].Instances[*].{ID:InstanceId,Name:Tags[?Key=='Name'],State:State.Name}" \
    --output table
```

<h3>Check Instance Role</h3>
<p><em>Check IAM instance profile details.</em></p>

```bash
$ INSTANCE_ID=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=webapp-server" "Name=instance-state-name,Values=running" \
    --query "Reservations[0].Instances[0].InstanceId" \
    --output text)
```

```bash
$ PROFILE_ARN=$(aws ec2 describe-instances \
    --instance-ids $INSTANCE_ID \
    --query "Reservations[0].Instances[0].IamInstanceProfile.Arn" \
    --output text)
```

```bash
$ PROFILE_NAME=$(echo $PROFILE_ARN | awk -F'/' '{print $NF}')
```

```bash
$ ROLE_NAME=$(aws iam get-instance-profile \
    --instance-profile-name $PROFILE_NAME \
    --query "InstanceProfile.Roles[0].RoleName" \
    --output text)
```

```bash
~ $ echo "Role Name: $ROLE_NAME"
Role Name: WebAppOverPrivRole-454953019456
~ $ echo "Profile ARN: $PROFILE_ARN"
Profile ARN: arn:aws:iam::454953019456:instance-profile/WebAppOverPrivProfile-454953019456
~ $ echo "Instance ID: $INSTANCE_ID"
Instance ID: i-065d9a303ba1e5871
~ $ echo "Profile Name: $PROFILE_NAME"
Profile Name: WebAppOverPrivProfile-454953019456
```

<h3>Review Permissions</h3>

<p><em>Check role policies.</em></p>

```bash
$ aws iam list-attached-role-policies \
    --role-name $ROLE_NAME \
    --output json
{
    "AttachedPolicies": [
        {
            "PolicyName": "WebAppOverPrivS3Policy-454953019456",
            "PolicyArn": "arn:aws:iam::454953019456:policy/WebAppOverPrivS3Policy-454953019456"
        },
        {
            "PolicyName": "AmazonSSMManagedInstanceCore",
            "PolicyArn": "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
        }
    ]
}
```

<p><em>Check inline policies.</em></p>

```bash
$ aws iam list-role-policies \
    --role-name $ROLE_NAME \
    --output table
------------------
|ListRolePolicies|
+----------------+
```

<p><em>Check managened policies.</em></p>

```bash
$ POLICY_ARN=$(aws iam list-attached-role-policies \
    --role-name $ROLE_NAME \
    --query "AttachedPolicies[?contains(PolicyName,'OverPriv')].PolicyArn" \
    --output text)
```

```bash
$ POLICY_VERSION=$(aws iam get-policy \
    --policy-arn $POLICY_ARN \
    --query "Policy.DefaultVersionId" \
    --output text)
```

<p>The attached policy has broad S3 permissions. This means the role can perform any S3 action on any bucket.</p>

```bash
$ aws iam get-policy-version \
    --policy-arn $POLICY_ARN \
    --version-id $POLICY_VERSION \
    --query "PolicyVersion.Document" \
    --output json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "s3:*"
            ],
            "Resource": "*",
            "Effect": "Allow",
            "Sid": "OverPrivilegedS3Access"
        }
    ]
}
```

<h3>Test Over-Privileged Access</h3>
<p><em>Connect to the instance with SSM.</em></p>

```bash
$ aws ssm start-session --target $INSTANCE_ID
```

<p><em>List buckets.</em></p>

```bash
sh-5.2$ aws s3 ls
2026-12-08 --:--:-- thm-finance-reports-------------
2026-12-08 --:--:-- thm-logs-archive--------------
2026-12-08 --:--:-- thm-webapp-data--------------
```

```bash
sh-5.2$ ACCOUNT_ID=$(curl -s http://169.254.169.254/latest/meta-data/identity-credentials/ec2/info | grep AccountId | cut -d'"' -f4)
```

```bash
sh-5.2$ aws s3 ls s3://thm-webapp-data-$ACCOUNT_ID/
                           PRE assets/
                           PRE config/
                           PRE logs/
```

```bash
sh-5.2$ aws s3 ls s3://thm-finance-reports-$ACCOUNT_ID/
                           PRE confidential/
                           PRE flag/
```


```bash
sh-5.2$ aws s3 cp s3://thm-finance-reports-$ACCOUNT_ID/flag/overpowered-role.txt -
THM{-----_--_---}
```

<h3>Remediation - Understand the Requirements</h3>

<p>If needed, start a new CloudShell session and reset the variables you will use in this task.</p>

```bash
$ ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
$ INSTANCE_ID=$(aws ec2 describe-instances \
      --filters "Name=tag:Name,Values=webapp-server" "Name=instance-state-name,Values=running" \
      --query "Reservations[0].Instances[0].InstanceId" --output text)
```

```bash
$ ROLE_NAME="WebAppOverPrivRole-$ACCOUNT_ID"
```

```bash
$ echo "ACCOUNT_ID=$ACCOUNT_ID  INSTANCE_ID=$INSTANCE_ID  ROLE_NAME=$ROLE_NAME"
```


<h3>Remediation - Create a Scoped Policy</h3>

```bash
$ aws iam create-policy \
    --policy-name WebAppScopedS3Policy \
    --policy-document file://webapp-scoped-policy.json
```

<h3>Remediation - Swap the Role Policy</h3>

<p><em>Detach the over-privileged policy.</em></p>

```bash
$ OLD_POLICY_ARN=$(aws iam list-attached-role-policies \
    --role-name $ROLE_NAME \
    --query "AttachedPolicies[?contains(PolicyName,'OverPriv')].PolicyArn" \
    --output text)
```

```bash
aws iam detach-role-policy \
    --role-name $ROLE_NAME \
    --policy-arn $OLD_POLICY_ARN
```


<p><em>Attach the new policy.</em></p>


```bash
$ NEW_POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/WebAppScopedS3Policy"
```

```bash
$ aws iam attach-role-policy \
    --role-name $ROLE_NAME \
    --policy-arn $NEW_POLICY_ARN
```


<h3>Remediation - Enforce IMDSv2</h3>

<p><em>Harden the metadata service.</em></p>


```bash
$ aws ec2 modify-instance-metadata-options \
    --instance-id $INSTANCE_ID \
    --http-tokens required \
    --http-endpoint enabled \
    --http-put-response-hop-limit 1
```

<h3>Remediation - Verify</h3>

```bash
$ 
```


```bash
sh-5.2$ ACCOUNT_ID=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
    -H "X-aws-ec2-metadata-token-ttl-seconds: 21600" | xargs -I{} \
    curl -s -H "X-aws-ec2-metadata-token: {}" \
    http://169.254.169.254/latest/dynamic/instance-identity/document | grep -o '"accountId" : "[^"]*"' | cut -d'"' -f4)
```

```bash
sh-5.2$ aws s3 ls s3://thm-finance-reports-$ACCOUNT_ID/

aws: [ERROR]: An error occurred (AccessDenied) when calling the ListObjectsV2 operation: User: arn:aws:sts::------------:assumed-role/WebAppOverPrivRole-------------/i------------------- is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::thm-finance-reports-------------" because no identity-based policy allows the s3:ListBucket action
```

```bash
$ aws lambda invoke \
    --function-name AWS203-VerifyRemediation \
    --payload '{}' \
    /tmp/verify-output.json && python3 -m json.tool /tmp/verify-output.json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
{
    "policy_check": "PASS ? over-privileged policy removed",
    "scoped_policy_check": "PASS ? WebAppScopedS3Policy attached",
    "imds_check": "PASS ? IMDSv2 enforced (HttpTokens=required)",
    "status": "PASS",
    "flag": "THM{--_----_----}"
}
```

<p>So how would you build this securely from the start? Here is how you can do it.<br>

The first step should always be to understand the requirements. Before creating any IAM resource, answer these questions:<br>

- What AWS service will assume this role? Common examples are: EC2, Lambda, or ECS.<br>
- What API actions does the end service need? The end service can be anything from a web application to automation or IaC.<br>
- What specific resources does it access? Common examples are: bucket names, table names, or ARNs.<br>
- Are there conditions that should limit access further? These can include: VPC, source IP, tags, or timeframe.</p>


```bash
$ ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
$ BOUNDARY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/Room23-DevRoleBoundary"
```

```bash
$ echo "ACCOUNT_ID=$ACCOUNT_ID"
```

```bash
$ echo "BOUNDARY_ARN=$BOUNDARY_ARN"
```

<h3>Create the Role</h3>

```bash
$ aws iam create-role \
    --role-name SecureWebAppRole \
    --assume-role-policy-document file://trust-policy.json \
    --permissions-boundary $BOUNDARY_ARN \
    --description "Least-privilege role for the web application"
```


```bash
$ aws iam create-policy \
    --policy-name SecureWebAppS3Policy \
    --policy-document file://secure-webapp-policy.json \
    --description "Scoped S3 access for the web application"
```


```bash
$ SECURE_POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/SecureWebAppS3Policy"
```

```bash
$ aws iam attach-role-policy \
    --role-name SecureWebAppRole \
    --policy-arn $SECURE_POLICY_ARN
```

<h3>Create the Instance Profile</h3>

```bash
$ aws iam create-instance-profile \
    --instance-profile-name SecureWebAppProfile
```

```bash
$ aws iam add-role-to-instance-profile \
    --instance-profile-name SecureWebAppProfile \
    --role-name SecureWebAppRole
```

<h3>Verify</h3>

```bash
$ aws lambda invoke \
  --function-name AWS203-VerifySecureBuild \
  --payload '{}' \
  /tmp/verify-secure.json && python3 -m json.tool /tmp/verify-secure.json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
{
    "role_found": "SecureWebAppRole",
    "boundary_check": "PASS ? Room23-DevRoleBoundary applied",
    "trust_check": "PASS ? only ec2.amazonaws.com in trust policy",
    "policy_check": "PASS ? no overly-broad policies attached",
    "status": "PASS",
    "flag": "THM{-------_---_-------}"
}
```


<br>
<br>
<br>
<p>✅ &nbsp;&nbsp; Lab <em>The Overpowered Role</em></p>

|<img width="900px" src="https://github.com/user-attachments/assets/7bdddf9f-415f-4bec-8db2-3d7983b5bd41">|
|:----|

<br>
<p>🌌 &nbsp;&nbsp; Learning Path &nbsp; <em>Defending AWS</em></p>



|🌌 &nbsp;&nbsp; Module &nbsp; <em>Welcome to AWS</em> (88%)<br><br><br>1 &nbsp; · &nbsp; [First Steps Into AWS](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md)<br><img width="420px" src="https://github.com/user-attachments/assets/00c44dba-4319-4938-a7b4-e95da459553e"><br><br>2 &nbsp; · &nbsp; [Shared Responsibility Model](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/2%20%C2%B7%20Shared%20Responsibility%20Model.md)<br><img width="420px" src="https://github.com/user-attachments/assets/d0ea29fa-e144-420b-8901-775d2cbe9018"><br><br>3 &nbsp; · &nbsp; [Introduction to IAM](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md)<br><img width="420px" src="https://github.com/user-attachments/assets/0cb8c7c8-f924-4eb0-ad4b-b898b4ea23eb"><br><br>4 &nbsp; · &nbsp; [Introduction to Cloud Networking](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/4%20%C2%B7%20Introduction%20to%20Cloud%20Networking.md)<br> <img width="420px" src="https://github.com/user-attachments/assets/bd505cf7-6b33-4122-842e-7779e9c7924f"><br><br>5 &nbsp; · &nbsp; [Introduction to Cloud Computing](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/5%20%C2%B7%20Introduction%20to%20Cloud%20Computing.md)<br>  <img width="420px" src="https://github.com/user-attachments/assets/005f8c25-50cb-4bc8-8c1a-575c5f09d4aa"><br><br>6 &nbsp; · &nbsp; Introduction to Cloud Storage<br><img width="420px" src="https://github.com/user-attachments/assets/54f94834-2f7a-4d7b-a64f-cbd6bf760b12"><br><br>7 &nbsp; · &nbsp; Introduction to AWS Security Tools<br><img width="420px" src="https://github.com/user-attachments/assets/9142d54e-2ef2-4dd9-8624-74a0631d5bcf"><br><br>|🌌 &nbsp;&nbsp; Module <em>Identity and Access Management</em> (85%)<br><br><br>1 &nbsp; · &nbsp; [The Over-Privileged User](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Identity%20and%20Access%20Management/1%20%C2%B7%20The%20Over-Privileged%20User.md)<br><img width="420px" src="https://github.com/user-attachments/assets/df3c3fd7-5dae-47d6-8b4f-1e9264bf24b1"><br><br>2 &nbsp; · &nbsp; [The Forgotten Access Key]()<br><img width="420px" src="https://github.com/user-attachments/assets/22e34d22-7ed2-4706-8abc-628f40c36961"><br><br>3 &nbsp; · &nbsp; [The Overpowered Role]()<br><img width="420px" src="https://github.com/user-attachments/assets/1c77b54c-3537-4314-ab2d-d3a753be247b"><br><br>4 &nbsp; · &nbsp; [The Silence of the IAMs]()<br> <img width="420px" src="https://github.com/user-attachments/assets/1e42ce9c-2be6-46ce-8c24-018499e8a475"><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>|
|:---|:---|


<br>
<p align="center"><strong>2026 Dec</strong> My TryHackMe Journey</p>
<div align="center"><h6>

|Lab<br>Name<br><br>|Labs<br>Completed<br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>All<br>Time<br>|Global<br>Monthly<br><br>|Brazil<br>All<br>Time<br>|Brazil<br>Monthly<br><br>|Followers<br><br><br>|Day<br><br><br> |Cap.<br>Score<br><br>|
|:-------------------|:--------------------|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|---------------:|--------------------:|
|The Overpowered Role<br><br>                                                                                                                                                                                            |1,375<br><br>| 211,578<br><br>| 107<br><br>| 13ʳᵈ<br><br>|35%<br><br> | 1ˢᵗ<br><br>|213ʳᵈ<br><br>|2,060<br><br>|8<br><br> |107<br><br>  |
|[The Forgotten Access](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Identity%20and%20Access%20Management/2%20%C2%B7%20The%20Forgottten%20Access%20Key.md)<br><br>   |1,374<br><br>| 211,546<br><br>| 107<br><br>| 13ʳᵈ<br><br>|35%<br><br> | 1ˢᵗ<br><br>|208ᵗʰ<br><br>|2,058<br><br>|8<br><br> |107<br><br>  |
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

|<p align="center"><strong>Stats</strong><br><br><img width="400px"  src="https://github.com/user-attachments/assets/dc4ed354-308c-4ed8-80bc-42da554fc4fa"><br><br><code>13ʳᵈ</code> &nbsp;&nbsp; Global All Time<br><br><img width="1000px" src="https://github.com/user-attachments/assets/3d9079a1-f36f-4c48-80d3-2cb531f86bcf"><br><br><code>1ˢᵗ</code> &nbsp;&nbsp; Brazil All Time<br><br><img width="1000px" src="https://github.com/user-attachments/assets/5c04e6e4-8d98-4aed-a186-946f69d8eca4"></p>|
|:-----|





