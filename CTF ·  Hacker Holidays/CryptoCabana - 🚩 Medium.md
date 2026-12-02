<h1 align="left">CryptoCabana</h1>
<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=Hackers%20Holidays%20CTF&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Medium-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Dec 02%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 


```bash
$ az account show
```

```bash
hxxps[://]cryptocabanaf5scjagc[.]z13[.]web[.]core[.]windows[.]net/
```


<img width="1874" height="494" alt="image" src="https://github.com/user-attachments/assets/3cb615c4-aec9-4729-8c8b-5287623c9ab5" />

<br>
<br>

<img width="287" height="187" alt="image" src="https://github.com/user-attachments/assets/1a1d9939-bab2-4811-99c5-e598dbc0702c" />


<br>
<br>

<img width="891" height="412" alt="image" src="https://github.com/user-attachments/assets/1c42eb64-4876-4b74-a6eb-1f924d3e35e2" />

<br>
<br>

<img width="1276" height="558" alt="image" src="https://github.com/user-attachments/assets/0055bf9b-5e1b-4035-996d-3d0456ffcf0e" />


```bash
$ BACKUP_SAS="?sv=2022-..."
```

```bash
$ az storage blob list --account-name cryptocabanaf5scjagc --container-name vault --sas-token "$BACKUP_SAS" -o table
Name                         Blob Type    Blob Tier    Length    Content Type              Last Modified              Snapshot
---------------------------  -----------  -----------  --------  ------------------------  -------------------------  ----------
backup-service-account.json  BlockBlob    Hot          ---       application/json          ---------T--:--:--+00:00
seed_phrase.txt              BlockBlob    Hot          ---       application/octet-stream  ---------T--:--:--+00:00
```


```bash
]$ az storage blob download --account-name cryptocabanaf5scjagc --container-name vault --name backup-service-account.json --file backup-service-account.json --sas-token "$BACKUP_SAS"
Finished[#############################################################]  100.0000%
{
  "container": "vault",
...
  },
...
  "name": "backup-service-account.json",
...
```

```bash
$ ls
backup-service-account.json
```

```bash
$ cat backup-service-account.json
{"client_id":"------------------------------------","client_secret":"----------------------------------------","key_vault_name":"ccabana-kv-f5scjagc","key_vault_uri":"https://ccabana-kv-f5scjagc.vault.azure.net/","note":"CryptoCabana backup automation account. Rotate this if it ever leaves the vault. -- IT","tenant_id":"------------------------------------"}
```

```bash
usr-12028241 [ ~ ]$ az login --service-principal --username ------------------------------------ --password "----------------------------------------" --tenant ------------------------------------
Cloud Shell is automatically authenticated under the initial account signed-in with. Run 'az login' only if you need to use a different account
[
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "------------------------------------",
    ...
    "isDefault": true,
    "managedByTenants": [],
    "name": "Az-Subs-CTF",
    "state": "Enabled",
    "tenantId": "------------------------------------",
    "user": {
      "name": "------------------------------------",
      "type": "servicePrincipal"
    }
  }
```

```bash
 ]$ az keyvault secret list --vault-name ccabana-kv-f5scjagc -o table
Name         Id                                                               ContentType    Enabled    Expires
-----------  ---------------------------------------------------------------  -------------  ---------  -------------------------
key-shard-1  https://ccabana-kv-f5scjagc.vault.azure.net/secrets/key-shard-1                 True
key-shard-2  https://ccabana-kv-f5scjagc.vault.azure.net/secrets/key-shard-2                 True
key-shard-3  https://ccabana-kv-f5scjagc.vault.azure.net/secrets/key-shard-3                 True
master-key   https://ccabana-kv-f5scjagc.vault.azure.net/secrets/master-key                  True       ----------T00:00:00+00:00
```

```bash
$ az keyvault secret list-versions --vault-name ccabana-kv-f5scjagc --name "key-shard-2"
    ...
    "id": "https://ccabana-kv-f5scjagc.vault.azure.net/secrets/key-shard-2/--------------------------------",
    ...
    "id": "https://ccabana-kv-f5scjagc.vault.azure.net/secrets/key-shard-2/--------------------------------",
...
```

```bash
$ az keyvault secret show --vault-name ccabana-kv-f5scjagc --name "key-shard-2" --query value -o tsv
Rotated this after IT flagged it -- old value should still be recoverable if you know where to look.
```

```bash
$ az keyvault secret show --vault-name ccabana-kv-f5scjagc --name "key-shard-2" --version "--------------------------------" --query value -o tsv
_----_---_
```

```bash
]$ az keyvault secret show --vault-name ccabana-kv-f5scjagc --name "key-shard-1" --query value -o tsv
THM{------
```

```bash
$ az keyvault secret show --vault-name ccabana-kv-f5scjagc --name "key-shard-3" --query value -o tsv
--_------}
```


<h2 align="left">Completed</h2>
<p align="left"><img width="900px" src="https://github.com/user-attachments/assets/f25c65bd-1cea-4282-a979-37bad13699db"></p>

<h2 align="left">My Journey · 2026, Dec</h2>
<div align="left"><h6>

|Day<br><br><br> |Cap.<br>Score<br><br>|Room Name<br><br><br>|Rooms<br><br><br>|Points<br><br><br>|Badges<br><br><br>|Global<br>AT<br><br>|Global<br>M<br><br>|Brazil<br>AT<br><br>|Brazil<br>M<br><br>|Followers<br><br><br>|
|---------------:|--------------------:|:-------------------|--------------------:|-----------------:|-----------------:|-------------------:|------------------------:|-------------------:|------------------------:|-----------------------:|
|2<br><br>       |107<br><br>          |🚩 CryptoCabana<br><br>                 | 1,369<br><br>| 211,082<br><br>| 107<br><br>| 13ʳᵈ<br><br>|6%<br><br>| 1ˢᵗ<br><br>| 27ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Key Under the Mat<br><br>            | 1,368<br><br>| 210,899<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 142ⁿᵈ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Introduction to IAM<br><br>          | 1,367<br><br>| 210,822<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 200ᵗʰ<br><br>|2,031<br><br>|
|2<br><br>       |107<br><br>          |🔗 Shared Responsibility Model<br><br>  | 1,366<br><br>| 210,690<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 213ʳᵈ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 First Steps Into AWS<br><br>         | 1,365<br><br>| 210,640<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 211ˢᵗ<br><br>|2,029<br><br>|
|2<br><br>       |107<br><br>          |🔗 The Uninvited Guest<br><br>          | 1,364<br><br>| 210,566<br><br>| 107<br><br>| 13ʳᵈ<br><br>|100%<br><br>| 1ˢᵗ<br><br>| 271ˢᵗ<br><br>|2,027<br><br>|
|2<br><br>       |107<br><br>          |🔗 Keys to the Workshop<br><br>         |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|
|2<br><br>       |107<br><br>          |🔗 Setting the Scene<br><br>            |<br><br>| <br><br>| <br><br>| <br><br>|<br><br>| <br><br>| <br><br>|<br><br>|

<p align="left">Stats                                                <br><img width="300px"  src="https://github.com/user-attachments/assets/99cd1cbf-237f-48ff-be05-7ebff790455e"><br>
                  Global All Time &nbsp;&nbsp;  13ʳᵈ                 <br><img width="1000px" src="https://github.com/user-attachments/assets/27ad2cc2-88c0-41d3-b704-79518d3614ca"><br>
                  Brazil All Time &nbsp;&nbsp;  1ˢᵗ                  <br><img width="1000px" src="https://github.com/user-attachments/assets/ab69957a-232d-425b-9989-aadd69e6afcf"></p>
