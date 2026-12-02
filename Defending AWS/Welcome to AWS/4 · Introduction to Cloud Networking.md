<h1 align="left">Introduction to Cloud Networking</h1>

<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=AWS&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Easy-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Dec 02%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 

<br>

```bash
$ aws ec2 describe-vpcs
```

<p>VPC ID</p>

```bash
$ LAB_VPC=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=false" --query "Vpcs[0].VpcId" --output text)
```

<p>List subnets for the VPC.</p>

```bash
$ aws ec2 describe-subnets --filters "Name=vpc-id,Values=$LAB_VPC" --query "Subnets[*].{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,Name:Tags[?Key=='Name']|[0].Value}" --output table
```

<p>List the VPC Routes.</p>

```bash
$ aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$LAB_VPC" --query "RouteTables[*].{ID:RouteTableId,Name:Tags[?Key=='Name']|[0].Value,Routes:Routes[*].{Dest:DestinationCidrBlock,Target:GatewayId||NatGatewayId}}" --output json
```

<p>List the VPC's Security Groups.</p>

```bash
$ aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$LAB_VPC" --query "SecurityGroups[*].{ID:GroupId,Name:GroupName,Description:Description}" --output table
```

<p>List NACLS.</p>

```bash
$ aws ec2 describe-network-acls --filters "Name=vpc-id,Values=$LAB_VPC" --query "NetworkAcls[*].{ID:NetworkAclId,Default:IsDefault,Entries:Entries[*].{Rule:RuleNumber,Action:RuleAction,CIDR:CidrBlock,Protocol:Protocol}}" --output json
```

<p>List EC2 instance.</p>

```bash
$ aws ec2 describe-instances --filters "Name=vpc-id,Values=$LAB_VPC" "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].{ID:InstanceId,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress,Name:Tags[?Key=='Name']|[0].Value}" --output table
```

<br>
<br>

<img width="1291" height="484" alt="image" src="https://github.com/user-attachments/assets/60b0f19d-68d0-458e-96e4-5ced2b97c82f" />

<br>
<br>

<img width="1301" height="476" alt="image" src="https://github.com/user-attachments/assets/af6a3aa0-55d4-4f34-a9d6-54698b72cb6e" />

<br>
<br>


```bash
curl -s http://xx.xx.xxx.xx
<html>
<body>
<h1>Cloud Networking Lab</h1>
<p>Instance: </p>
<p>Availability Zone: </p>
<p>Flag: THM{-------_----}</p>
</body>
</html>
```

<h2 align="left">Completed</h2>
<p align="left"><img width="900px" src="https://github.com/user-attachments/assets/d32a6247-1591-4690-9d14-20bfd93476b0"></p>

<h3>Module: Welcome to AWS</h3>
<p align="left">
1 · First Steps Into AWS<br>             <img width="600px" src="https://github.com/user-attachments/assets/00c44dba-4319-4938-a7b4-e95da459553e"><br>
2 · Shared Responsibility Model<br>      <img width="600px" src="https://github.com/user-attachments/assets/d0ea29fa-e144-420b-8901-775d2cbe9018"><br>
3 · Introduction to IAM<br>              <img width="600px" src="https://github.com/user-attachments/assets/0cb8c7c8-f924-4eb0-ad4b-b898b4ea23eb"><br>
4 · Introduction to Cloud Networking<br> <img width="600px" src="https://github.com/user-attachments/assets/bd505cf7-6b33-4122-842e-7779e9c7924f"><br></p>




<h2 align="left">My Journey · 2026, Dec</h2>
<div align="left"><h6>

|Day<br><br><br> |Cap.<br>Score<br><br>|Room Name<br><br><br>|Rooms<br><br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>AT<br><br>|Global<br>M<br><br>|Brazil<br>AT<br><br>|Brazil<br>M<br><br>|Followers<br><br><br>|
|---------------:|--------------------:|:-------------------|--------------------:|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|
|2<br><br>       |107<br><br>          |🔗 Introduction to Cloud Networking<br><br> | 1,370<br><br>| 211,146<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>| 1ˢᵗ<br><br>| 32ⁿᵈ<br><br>|2,034<br><br>|
|2<br><br>       |107<br><br>          |🚩 CryptoCabana<br><br>                 | 1,369<br><br>| 211,082<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>| 1ˢᵗ<br><br>| 27ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Key Under the Mat<br><br>            | 1,368<br><br>| 210,899<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 142ⁿᵈ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Introduction to IAM<br><br>          | 1,367<br><br>| 210,822<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 200ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Shared Responsibility Model<br><br>  | 1,366<br><br>| 210,690<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 213ʳᵈ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 First Steps Into AWS<br><br>         | 1,365<br><br>| 210,640<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 211ˢᵗ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 The Uninvited Guest<br><br>          | 1,364<br><br>| 210,566<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 271ˢᵗ<br><br>|2,027<br><br>|
|2<br><br>       |107<br><br>          |🔗 Keys to the Workshop<br><br>         |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|
|2<br><br>       |107<br><br>          |🔗 Setting the Scene<br><br>            |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|

<p align="left">Stats                                                <br><img width="300px"  src="https://github.com/user-attachments/assets/4ea887a4-639d-41aa-8755-b6220361f4c3"><br>
                  Global All Time &nbsp;&nbsp;  13ʳᵈ                 <br><img width="1000px" src="https://github.com/user-attachments/assets/5b0cb9c0-8620-41af-85f6-10f0a61ddb85"><br>
                  Brazil All Time &nbsp;&nbsp;  1ˢᵗ                  <br><img width="1000px" src="https://github.com/user-attachments/assets/b31f0d4b-0ac2-4a1c-b545-d13956cd7442"></p>
