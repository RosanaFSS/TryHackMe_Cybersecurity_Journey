<h1 align="left">The Over-Privileged User</h1>

<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=AWS&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Medium-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Dec 08%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 
 
<p align="left"><strong>Scenario</strong><br>
  
A developer, named Carl, joined the team and needed access to AWS. An overzealous admin, with little time to spare, gave him full Administrator rights directly.<br>
"We'll scope it later", said the admin as he rushed to the next task.<br>

Weeks pass, and the developer still has unrestricted access to every service and resource. What can come later is a security breach.<br>

In this room, you will take on the role of a security analyst who audits user permissions, identifies and remediates misconfigurations, and develops a secure IAM deployment strategy.<br>

On June 17, 2014, Code Spaces was hit by a Distributed Denial-of-Service (DDoS) attack. This was not unusual for an internet-facing service, but the DDoS was only the opening move.<br><br>
While the company was focused on mitigating the traffic flood, the attacker had already gained access to the Code Spaces AWS management console, specifically, the EC2 control panel. The attacker left messages inside the console with a Hotmail address, demanding a ransom to stop the attack.<br><br>
When Code Spaces staff realized someone was inside their AWS console, they changed the panel passwords. But the attacker had already created multiple backdoor IAM logins. As soon as the attacker saw recovery attempts, they escalated and began deleting everything.<br>

The attacker systematically deleted:<br>

- All EBS snapshots (disk backups).<br>
- All S3 buckets (object storage, including customer data).<br>
- All AMIs (machine images).<br>
- Multiple EC2 instances (running servers).<br>

Within 12 hours, Code Spaces' production environment, backups, machine configurations, and even off-site backups were partially or completely destroyed. The company issued a final notice to customers stating that they could no longer operate and that the company would permanently shut down.<br>

The attacker succeeded because the compromised identity had unrestricted administrative access to the entire AWS account. There were no guardrails, no permission boundaries, no explicit deny policies to prevent destructive actions, no MFA requirement for sensitive operations, and no monitoring or alerts for IAM changes.</p>

<p><strong>Learning Objectives</strong><br>
  
- Understand how IAM policy evaluation works<br>
- Identify over-permissive policies on IAM users<br>
- Remove excessive permissions with scoped, least-privilege policies<br>
- Design a group-based IAM model<br>
- Use IAM Policy Simulator to validate permission changes</p>

<p><strong>Prerequisites</srong><br>

- Being able to set up your environment ([First Steps Into AWS room](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md))<br>
- Basic Linux commands (Linux Fundamentals room)<br>
- Have a basic understanding of the IAM service ([Introduction to IAM room](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md))</p>

<br>

> What was the initial type of attack used?<br>
> <code>DDoS</code>

<br>

> What was the misconfiguration that allowed the compromised identity to have such destructive powers?<br>
> <code>Unrestricted administrative access</code>

<br>

> What role does Carl have?<br>
> <code>Developer</code>

<br>

> What is the name of the group the <code>ci-deployer</code> user is part of?<br>
> <code>Deployers</code>

<br>

> In the policy that you attached to the Developers group, what actions are allowed for the S3 service (list alphabetically without the s3: prefix)?<br>
> <code>GetObject,ListBucket</code>

<br>

> If you run the policy simulation again but use the action name "s3:DeleteBucket", what is the result?<br>
> <code>ImplicitDeny</code>

<br>

> What mechanism allows you to set the maximum permissions for an identity even if it has more permissive policies attached?<br>
> <code>Permission Boundaries</code>


<br>
<br>

<p><em>Access AWS Console and select IAM service.</em></p>

<img width="1909" height="352" alt="image" src="https://github.com/user-attachments/assets/b609bcd1-f86c-48e8-90a3-7a6c8cdbf04c" />

<br>
<br>

<p><em>List user.</em></p>

```bash
$ ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

```bash
$ echo $ACCOUNT_ID
```

<p><em>List users.</em></p>

```bash
$ aws iam list-users \
    --query "Users[*].[UserName,CreateDate]" \
    --output table
```

<p><em>Check policies for each user.</em></p>

```bash
$ aws iam list-attached-user-policies \
    --user-name carl-the-dev
{
    "AttachedPolicies": [
        {
            "PolicyName": "AWS201-DevCarlAdmin",
            "PolicyArn": "arn:aws:iam::------------:policy/AWS201-DevCarlAdmin"
        }
    ]
}
```

<p><em>Look at the policy content that is attached to a specific user.</em><br>
The policy grants full unrestricted access to any resource: <code>"Action":"*"</code> & <code>"Resource":"*"</code>.</p>

```bash
$ aws iam get-policy-version \
    --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/AWS201-DevCarlAdmin \
    --version-id v1
{
    "PolicyVersion": {
        "Document": {
            "Version": "----------",
            "Statement": [
                {
                    "Action": "*",
                    "Resource": "*",
                    "Effect": "Allow",
                    "Sid": "OverPrivilegedAccess"
                }
            ]
        },
        "VersionId": "v1",
        "IsDefaultVersion": true,
        "CreateDate": "----------T--:--:--+00:00"
    }
:...skipping...
{
    "PolicyVersion": {
        "Document": {
            "Version": "----------",
            "Statement": [
                {
                    "Action": "*",
                    "Resource": "*",
                    "Effect": "Allow",
                    "Sid": "OverPrivilegedAccess"
                }
            ]
        },
        "VersionId": "v1",
        "IsDefaultVersion": true,
        "CreateDate": "----------T--:--:--+00:00"
    }
}
```

<p><em>Audit whether there are inline policies.</em><br>
There is no inline policy.</p>

```bash
$ aws iam list-user-policies \
    --user-name carl-the-dev
{
    "PolicyNames": []
}
```

<p><em>Check if the user is part of any groups.</em></p>

```bash
$ aws iam list-groups-for-user \
>     --user-name carl-the-dev
{
    "Groups": []
}
```

```bash
$ aws iam list-groups-for-user \
    --user-name carl-the-dev
{
    "Groups": [
        {
            "Path": "/",
            "GroupName": "Deployers",
            "GroupId": "---------------------",
            "Arn": "arn:aws:iam::------------:group/Deployers",
            "CreateDate": "----------T--:--:--+--:--"
        }
    ]
}
```

<p><strong>Findings Summary (<code>carl-the-dev</code>:<br>

- Delete any S3 bucket.<br>
- Terminate any EC2.<br>
- Modify or delete CloudTrail logs.<br>
- Delete EBS snapshots and AMIs.<br>
- Change security groups and network access controls.<br>
- Access any secret in Secrets Manager.<br>

If this user's credentials are compromised in any way, the attacker would have full control, similar to the Code Spaces example.</p>

<p><em>Remediate</em>:<br>

- Understand the user requirements.<br>For this lab, Carl has a developer role and needs:<br>- To be able to read and list S3 objects from the <code>thm-app-data-</code> bucket.<br>- Describe EC2 instances.<br>- Read CloudWatch Logs for debugging.<br>- Remove the over-permissive policy.<br>

```bash
$ aws iam detach-user-policy \
    --user-name carl-the-dev \
    --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/AWS201-DevCarlAdmin
```

```bash
$ aws iam list-attached-user-policies \
    --user-name carl-the-dev
{
    "AttachedPolicies": []
}
```

- Create a scoped policy with only the required permissions.<br>
- Attach the policy via a group.<br><em>Create a group for developers.</em><br><em>Attach the scoped policy to the group.</em><br><em>Add the usr <code>carl-the-dev</code> to the group.</em>

```bash
$ aws iam create-group \
    --group-name Developers
{
    "Group": {
        "Path": "/",
        "GroupName": "Developers",
        "GroupId": "AGPASR4CEOMCLFY7R65OI",
        "Arn": "arn:aws:iam::175829709572:group/Developers",
        "CreateDate": "2026-12-08T17:04:44+00:00"
    }
}
```

```bash
$ aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn "arn:aws:iam::${ACCOUNT_ID}:policy/AppAccess"
```

```bash
$ aws iam add-user-to-group \
    --group-name Developers \
    --user-name carl-the-dev
```


- Verify the remediation.</p>- verify group membership.<br>- verify group policies.<br>- save the attached policy in a local variable. - check whether users in the Developers group can access a specific S3 bucket (simulate the policy against the required actions).

```bash
$ aws iam list-groups-for-user \
    --user-name carl-the-dev
{
    "Groups": [
        {
            "Path": "/",
            "GroupName": "Developers",
            "GroupId": "---------------------",
            "Arn": "arn:aws:iam::-----------:group/Developers",
            "CreateDate": "----------T--:--:--+--:--"
        }
    ]
}
~ $
```


```bash
$ aws iam list-attached-group-policies \
    --group-name Developers
{
    "AttachedPolicies": [
        {
            "PolicyName": "AppAccess",
            "PolicyArn": "arn:aws:iam::------------:policy/AppAccess"
        }
    ]
}
```

```bash
$ POLICY_DOC=$(aws iam get-policy-version \
    --policy-arn "arn:aws:iam::${ACCOUNT_ID}:policy/AppAccess" \
    --version-id v1 \
    --query 'PolicyVersion.Document' --output json)
```


```bash
$ aws iam simulate-custom-policy \
    --policy-input-list "$POLICY_DOC" \
    --action-names "s3:ListBucket" "s3:GetObject" \
    --resource-arns "arn:aws:s3:::thm-app-data-${ACCOUNT_ID}" \
    --query "EvaluationResults[*].[EvalActionName,EvalDecision]" \
    --output table
```

<img width="1894" height="268" alt="image" src="https://github.com/user-attachments/assets/4c12bf60-c34c-4cce-82ad-aa5d17a8b82f" />

<br>
<br>

```bash
$ aws iam simulate-custom-policy \
    --policy-input-list "$POLICY_DOC" \
    --action-names "s3:DeleteBUcket" \
    --resource-arns "arn:aws:s3:::thm-app-data-${ACCOUNT_ID}" \
    --query "EvaluationResults[*].[EvalActionName,EvalDecision]" \
    --output table
```

<img width="1911" height="264" alt="image" src="https://github.com/user-attachments/assets/dbe08fae-f8a4-4c4f-9436-92dd6dd73743" />

<br>
<br>

<p>A permission boundary is an IAM policy that sets the maximum permissions an identity can have, superseding other more permissive policies.<br>

This is an additional safeguard for key users and roles.<br>

Create a permission boundary.</p>

<p><em>Apply the boundary to the user.</em></p>

```bash
$ aws iam put-user-permissions-boundary \
    --user-name carl-the-dev \
    --permissions-boundary "arn:aws:iam::${ACCOUNT_ID}:policy/CarlBoundary"
```

<p><em>Check whether persmission boundary is attached to the user.</em></p>

```bash
$ aws iam get-user \
    --user-name carl-the-dev \
    --query "User.PermissionsBoundary"
```


<br>
<br>
<br>
<p>✅ &nbsp;&nbsp; Lab <em>The Over-Privileged User</em></p>

|<img width="900px" src="https://github.com/user-attachments/assets/fd1bf133-94ba-40a2-af05-c9e8be25435a">|
|:----|

<br>
<p>🌌 &nbsp;&nbsp; Learning Path &nbsp; <em>Defensing AWS</em></p>

|🌌 &nbsp;&nbsp; Module &nbsp; <em>Welcome to AWS</em> (88%)<br><br><br>1 &nbsp; · &nbsp; [First Steps Into AWS](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/1%20%C2%B7%20First%20Steps%20Into%20AWS.md)<br><img height="320px" src="https://github.com/user-attachments/assets/00c44dba-4319-4938-a7b4-e95da459553e"><br><br>2 &nbsp; · &nbsp; [Shared Responsibility Model](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/2%20%C2%B7%20Shared%20Responsibility%20Model.md)<br><img height="320px" src="https://github.com/user-attachments/assets/d0ea29fa-e144-420b-8901-775d2cbe9018"><br><br>3 &nbsp; · &nbsp; [Introduction to IAM](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/3%20%C2%B7%20Introduction%20to%20IAM.md)<br><img height="320px" src="https://github.com/user-attachments/assets/0cb8c7c8-f924-4eb0-ad4b-b898b4ea23eb"><br><br>4 &nbsp; · &nbsp; [Introduction to Cloud Networking](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/4%20%C2%B7%20Introduction%20to%20Cloud%20Networking.md)<br> <img height="320px" src="https://github.com/user-attachments/assets/bd505cf7-6b33-4122-842e-7779e9c7924f"><br><br>5 &nbsp; · &nbsp; [Introduction to Cloud Computing](https://github.com/RosanaFSS/TryHackMe_Cybersecurity_Journey/blob/CTFs-%26-Infos/Defending%20AWS/Welcome%20to%20AWS/5%20%C2%B7%20Introduction%20to%20Cloud%20Computing.md)<br>  <img height="320px" src="https://github.com/user-attachments/assets/005f8c25-50cb-4bc8-8c1a-575c5f09d4aa"><br><br>6 &nbsp; · &nbsp; Introduction to Cloud Storage<br><img height="320px" src="https://github.com/user-attachments/assets/54f94834-2f7a-4d7b-a64f-cbd6bf760b12"><br><br>7 &nbsp; · &nbsp; Introduction to AWS Security Tools<br><img height="320px" src="https://github.com/user-attachments/assets/9142d54e-2ef2-4dd9-8624-74a0631d5bcf">|🌌 &nbsp;&nbsp; Module <em>Identity and Access Management</em> (56%)<br><br><br>1 &nbsp; · &nbsp; [The Over-Privileged User]()<br><img height="320px" src="https://github.com/user-attachments/assets/df3c3fd7-5dae-47d6-8b4f-1e9264bf24b1"><br><br>2 &nbsp; · &nbsp; [The Forgotten Access Key]()<br><img height="320px" src="https://github.com/user-attachments/assets/3645efd5-a018-482b-9ead-23a9447d1d29"><br><br>3 &nbsp; · &nbsp; [The Overpowered Role]()<br><img height="320px" src="https://github.com/user-attachments/assets/ab3b5379-dab3-47d4-b6a3-6149aadf2c16"><br><br>4 &nbsp; · &nbsp; [The Silence of the IAMs]()<br> <img height="320px" src="https://github.com/user-attachments/assets/1e42ce9c-2be6-46ce-8c24-018499e8a475"><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>|
|:---|:---|


<br>
<p align="center"><strong>2026 Dec</strong> My TryHackMe Journey</p>
<div align="center"><h6>

|Lab<br>Name<br><br>|Labs<br>Completed<br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>All<br>Time<br>|Global<br>Monthly<br><br>|Brazil<br>All<br>Time<br>|Brazil<br>Monthly<br><br>|Followers<br><br><br>|Day<br><br><br> |Cap.<br>Score<br><br>|
|:-------------------|:--------------------|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|---------------:|--------------------:|
|The Over-Privileged User<br><br>                                                                                                                                                                                        |1,373<br><br>| 211,514<br><br>| 107<br><br>| 13ʳᵈ<br><br>|35%<br><br> | 1ˢᵗ<br><br>|200ᵗʰ<br><br>|2,058<br><br>|5<br><br> |107<br><br>  |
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

|<p align="center"><strong>Stats</strong><br><br><img width="400px"  src="https://github.com/user-attachments/assets/c6640943-4466-435e-ab9a-7aec73fb2d3e"><br><br><code>13ʳᵈ</code> &nbsp;&nbsp; Global All Time<br><br><img width="1000px" src="https://github.com/user-attachments/assets/c432eb65-1633-4542-88bb-5d83a4f11bda"><br><br><code>1ˢᵗ</code> &nbsp;&nbsp; Brazil All Time<br><br><img width="1000px" src="https://github.com/user-attachments/assets/b231806f-df82-4902-adaa-6ed1427a9ec8"></p>|
|:-----|
