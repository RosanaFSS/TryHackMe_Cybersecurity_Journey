<h1 align="left">Introduction to IAM</h1>

<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=AWS&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Easy-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Dec 02%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 


<h3>IAM Identities</h3>
<p>AWS identities are entities within the AWS IAM service that are authenticated to access resources based on their assigned permissions. You will encounter the following types:<br>

- <strong>Root User</strong> - this is the identity created with an AWS account and has full access to all resources.<br>
- <strong>IAM User</strong> - people/applications with permanent credentials (password, access keys).<br>
- <strong>IAM Group</strong> - a collection of users with the main purpose of easily managing permissions for multiple users.<br>
- <strong>IAM Role</strong> - identities with no permanent credentials, which provide a more flexible way to assign temporary access.</p>


<p>Users</p>

```bash
$ aws iam list-users
```

<p>Groups</p>

```bash
$ aws iam list-groups
```

<p>Groups of a specific user</p>

```bash
$ aws iam list-groups-for-user --user-name ------------
```


<p>In plain terms, a policy is a set of rules that define who is allowed to perform certain actions on specified resources.<br>
AWS policies have a JSON structure that lets you define permissions, specify allow/deny actions, and set conditions for IAM users, groups, or roles.</p>

<h3>Policy Types</h3>
<p>AWS policies can be divided into five categories (listed in no particular order):<br>

- <strong>Identity-based policy</strong> - the most common type; it applies to users, groups, or roles.<br>
- <strong>Resource-based policy</strong> - attached to resources (e.g., S3 bucket policy).<br>
- <strong>Permissions-boundaries policy</strong> - an advanced IAM feature that defines the maximum extent of permissions a policy can grant.<br>
- <strong>Service control policy</strong> - a feature of the AWS Organizations service, its main purpose being to provide uniform security guardrails across an organization (accounts, OUs, whole organization).<br>
- <strong>Session policy</strong> - similar to Permissions-boundaries but limited to a specific session during programmatic role assumption.</p>

<h3>Permission Evaluation</h3>
<p>AWS compiles a request context before evaluating an access request: <strong>PARC</strong>.<br>

- <strong>Principal</strong> - Entity making the request.<br>
- <strong>Action</strong> - Operation to perform.<br>
- <strong>Resource</strong> - AWS resources.<br>
- <strong>Condition</strong> - Constraints that must be met.</p>

<p>An access request goes through a policy evaluation logic that results in an allow or deny decision. The core logic in the evaluation goes as follows:<br>

- <strong>Explicit Deny</strong> - if any policy explicitly denies a request, the evaluation is stopped, and the resulting decision is deny. Deny always overrides an allow.<br>
- <strong>Permission Boundary Evaluation</strong> - Permission boundaries act as constraints, and AWS checks if a user or role has a permission boundary policy attached.<br>
- <strong>IAM Policies</strong> - evaluation of all relevant policies attached to a user or role.<br>
- <strong>Allow</strong> - if the action is explicitly allowed in at least one policy and not restricted by any of the above, then the resulting decision is allow.<br>
- <strong>Default Deny</strong> - if none of the policies or permission boundaries explicitly allow an action, the default decision is deny.</p>

<p>Regarding policy types, they are evaluated in a specific order.<br>

</p>

- <strong>Organization Service Conrol Policies</strong><br>
- <strong>Resource-based policies</strong><br>
- <strong>Identity-based policies</strong><br>
- <strong>Permissions-boundaries policies</strong>
- <strong>Session policies</strong></p>

<h3>Policy Structure</h3>

<p>

- <strong>Version</strong> - specifies the language syntax rules for processing a policy. The latest version is 2012-10-17, but you should always check if a newer version is available.<br>
- <strong>Statement</strong> - the main and mandatory part of a policy, where you define one or more elements that will be processed during the policy evaluation. The usual components of an element are:<br><strong>Sid</strong> - optional field, usually used as a short description of the element.<br><strong>Effect</strong> - required field which specifies the result of the element. Value is case-sensitive and can either be Allow or Deny.<br><strong>Principal</strong> - required in some circumstances, specifies the account, user, or role to which the statement applies.<br><strong>Action</strong> - each AWS service includes a set of actions you can perform, and here you specify which actions the statement applies to.<br><strong>Resource</strong> - define the object or objects the statement applies to.</p>


<h3>Credential Types</h3>
<p>

- <strong>Console Passwords</strong> - this is a user-defined password for the root user or IAM user to access the AWS Management Console.<br>
- <strong>Access Keys</strong> - long-term programmatic access credentials.<br>
- <strong>Temporary Credentials</strong> - AWS Security Token Service is a managed service that enables you to request short-lived, limited-privilege credentials.<br>
- <strong>Role Credentials</strong> - especially used for AWS compute, it provides permissions for compute instances without storing the credentials on disk.</p>

<p><em></em>Answer the questions below</em></p>
<p>Which policy type is the most common?<br><code>Identity-based</code></p>
<p>What contextual information does AWS gather before evaluating a request (mnemonic reference order)?<br><code>Principal, Action, Resource, Condition</code></p>
<p>For a regular user, name one security best practice you should apply?<br><code>MFA</code></p>
<p>Action that allow a user to retrieve objects from a bucket: <br><code>s3:GetObject</code></p>

<br>
<br>

<img width="1906" height="544" alt="image" src="https://github.com/user-attachments/assets/f53131e5-4375-4d94-8179-2f9535290303" />

<br>
<br>

<img width="1888" height="202" alt="image" src="https://github.com/user-attachments/assets/f1ccb067-7a35-41f5-900f-6b827802c968" />

<br>
<br>
<br>
<h2 align="left">Completed</h2>
<p align="left"><img width="900px" src="https://github.com/user-attachments/assets/39ec0446-bb56-4f74-a2b6-2e320afbbcde"></p>

<h2 align="left">My Journey · 2026, Dec</h2>
<div align="left"><h6>

|Day<br><br><br> |Cap.<br>Score<br><br>|Room Name<br><br><br>|Rooms<br><br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>AT<br><br>|Global<br>M<br><br>|Brazil<br>AT<br><br>|Brazil<br>M<br><br>|Followers<br><br><br>|
|---------------:|--------------------:|:-------------------|--------------------:|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|
|2<br><br>       |107<br><br>          |🔗 Introduction to IAM<br><br>  | 1,367<br><br>| 210,822<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 200ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Shared Responsibility Model<br><br>  | 1,366<br><br>| 210,690<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 213ʳᵈ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 First Steps Into AWS<br><br>  | 1,365<br><br>| 210,640<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 211ˢᵗ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 The Uninvited Guest<br><br>  | 1,364<br><br>| 210,566<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 271ˢᵗ<br><br>|2,027<br><br>|
|2<br><br>       |107<br><br>          |🔗 Keys to the Workshop<br><br> |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|
|2<br><br>       |107<br><br>          |🔗 Setting the Scene<br><br> |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|



<p align="left">Stats                                                <br><img width="300px"  src="https://github.com/user-attachments/assets/9f62c02f-dc3f-43cd-bb5e-8c6a1706800c"><br>
                  Global All Time &nbsp;&nbsp;  13ʳᵈ                 <br><img width="1000px" src="https://github.com/user-attachments/assets/83ed8843-f6d6-452e-a6cc-6d86104bda8f"><br>
                  Brazil All Time &nbsp;&nbsp;  1ˢᵗ                  <br><img width="1000px" src="https://github.com/user-attachments/assets/18f4be43-3e69-433c-b6ca-89a9459ba1c1"></p>
