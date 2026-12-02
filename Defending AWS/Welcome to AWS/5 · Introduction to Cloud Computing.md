<h1 align="left">Introduction to Cloud Computing</h1>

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
$ INSTANCE_ID=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=room15-web" "Name=instance-state-name,Values=running" --query "Reservations[0].Instances[0].InstanceId" --output text)
```

```bash
$ echo $INSTANCE_ID
```

```bash
$ aws ec2 describe-instances --instance-ids $INSTANCE_ID --query "Reservations[0].Instances[0].{AMI:ImageId,Type:InstanceType,KeyName:KeyName,LaunchTime:LaunchTime}" --output table
```


<p>Connect via SSH</p>

```bash
$ ssh -i my-private-key.pem ec2-user@<ec2_public_ip>
```

<p>Connect via Session Manager</p>

```
$ aws ssm start-session --target <instance-id>
```

<p>Practice: <strong>Connect</strong> > <strong>Connect with SSM Session Manager</strong></p>

```bash
$ sh-5.2$ whoami
```

```bash
$ sh-5.2$ TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
```

```bash
t2.nanosh-5.2$ curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-type
```

<h2 align="left">Completed</h2>
<p align="left"><img width="900px" src="https://github.com/user-attachments/assets/183d0178-d43e-40b2-97d2-2f73936330a2"></p>

<h3>Module: Welcome to AWS</h3>
<p align="left">
1 · First Steps Into AWS<br>             <img width="600px" src="https://github.com/user-attachments/assets/00c44dba-4319-4938-a7b4-e95da459553e"><br>
2 · Shared Responsibility Model<br>      <img width="600px" src="https://github.com/user-attachments/assets/d0ea29fa-e144-420b-8901-775d2cbe9018"><br>
3 · Introduction to IAM<br>              <img width="600px" src="https://github.com/user-attachments/assets/0cb8c7c8-f924-4eb0-ad4b-b898b4ea23eb"><br>
4 · Introduction to Cloud Networking<br> <img width="600px" src="https://github.com/user-attachments/assets/bd505cf7-6b33-4122-842e-7779e9c7924f"><br>
5 · Introduction to Cloud Computing<br>  <img width="600px" src="https://github.com/user-attachments/assets/005f8c25-50cb-4bc8-8c1a-575c5f09d4aa"><br></p>


<h2 align="left">My Journey · 2026, Dec</h2>
<div align="left"><h6>

|Day<br><br><br> |Cap.<br>Score<br><br>|Room Name<br><br><br>|Rooms<br><br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>AT<br><br>|Global<br>M<br><br>|Brazil<br>AT<br><br>|Brazil<br>M<br><br>|Followers<br><br><br>|
|---------------:|--------------------:|:-------------------|--------------------:|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|
|2<br><br>       |107<br><br>          |🔗 Introduction to Cloud Computing<br>   | 1,371<br><br>| 211,210<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>| 1ˢᵗ<br><br>| 36ᵗʰ<br><br>|2,034<br><br>|
|2<br><br>       |107<br><br>          |🔗 Introduction to Cloud Networking<br>  | 1,370<br><br>| 211,146<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>| 1ˢᵗ<br><br>| 32ⁿᵈ<br><br>|2,034<br><br>|
|2<br><br>       |107<br><br>          |🚩 CryptoCabana<br><br>                  | 1,369<br><br>| 211,082<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>| 1ˢᵗ<br><br>| 27ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Key Under the Mat<br><br>             | 1,368<br><br>| 210,899<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 142ⁿᵈ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Introduction to IAM<br><br>           | 1,367<br><br>| 210,822<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 200ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Shared Responsibility Model<br><br>   | 1,366<br><br>| 210,690<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 213ʳᵈ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 First Steps Into AWS<br><br>          | 1,365<br><br>| 210,640<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 211ˢᵗ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 The Uninvited Guest<br><br>           | 1,364<br><br>| 210,566<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 271ˢᵗ<br><br>|2,027<br><br>|
|2<br><br>       |107<br><br>          |🔗 Keys to the Workshop<br><br>          |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|
|2<br><br>       |107<br><br>          |🔗 Setting the Scene<br><br>             |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|

<p align="left">Stats                                                <br><img width="300px"  src="https://github.com/user-attachments/assets/2cb68d0a-be83-4556-8940-e66b837932e4"><br>
                  Global All Time &nbsp;&nbsp;  13ʳᵈ                 <br><img width="1000px" src="https://github.com/user-attachments/assets/a1efcf6a-43e2-4510-b1a9-1cb771381289"><br>
                  Brazil All Time &nbsp;&nbsp;  1ˢᵗ                  <br><img width="1000px" src="https://github.com/user-attachments/assets/cdcfd4c2-e436-4cfa-a355-caf082a5cfcd"></p>
