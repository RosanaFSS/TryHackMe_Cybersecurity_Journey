<h1 align="left">The Silverline Disclosure</h1>
<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=DFIR&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Medium-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Nov 28%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 

<br>

<img width="983" height="165" alt="image" src="https://github.com/user-attachments/assets/f6885400-bb09-4fe7-9c1d-d922e509d962" />

<br>
<br>

<img width="1073" height="465" alt="Screenshot 2026-11-27 214225" src="https://github.com/user-attachments/assets/5c7ae400-1cf0-411b-8d63-d06948cb1819" />



<br>
<br>

```bash
PS C:\Users\DFIRUser\DFIR Tools\EZ Tools> Get-ChildItem C:\Investigation -Recurse -Force -Include '$MFT', '$J', 'NTUSER.DAT' | Select FullName

FullName
--------
C:\Investigation\FIN-WKS-014\C\$Extend\$J
C:\Investigation\FIN-WKS-014\C\Users\Administrator\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\Users\Default\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\Users\j.mercer\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\Users\r.kwan\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\Users\t.abara\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\Windows\ServiceProfiles\LocalService\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\Windows\ServiceProfiles\NetworkService\NTUSER.DAT
C:\Investigation\FIN-WKS-014\C\$MFT


PS C:\Users\DFIRUser\DFIR Tools\EZ Tools>
```

<br>
<h3>RBCmd</h3>


```bash
PS C:\Users\DFIRUser\DFIR Tools\EZ Tools> .\RBCmd.exe -f 'C:\Investigation\FIN-WKS-014\C\$Recycle.Bin\...\$ISCNEDU.7z' --csv C:\Investigation\ --csvf rr.csv
RBCmd version 1.6.1.0

Author: Eric Zimmerman (saericzimmerman@gmail.com)
https://github.com/EricZimmerman/RBCmd

Command line: -f C:\Investigation\FIN-WKS-014\C\$Recycle.Bin\...\$ISCNEDU.7z --csv C:\Investigation\ --csvf rr.csv
Warning: Administrator privileges not found!

Found 1 files. Processing...

Source file: C:\Investigation\FIN-WKS-014\C\$Recycle.Bin\...\$ISCNEDU.7z

Version: 2 (Windows 10/11)
File size: 27,923 (27.3KB)
File name: C:\Users\j.mercer\Desktop\Q3_Docs.7z
Deleted on: 2026-08-21 14:24:43


Processed 1 out of 1 files in 0.0690 seconds

CSV output will be saved to C:\Investigation\rr.csv
```


<br>
<h3>MFTECmd</h3>

```bash
PS C:\Users\DFIRUser\DFIR Tools\EZ Tools> .\MFTECmd.exe -f 'C:\Investigation\FIN-WKS-014\C\$MFT' --csv C:\Investigation\ --csvf mft.csv
```

```bash
PS C:\Users\DFIRUser\DFIR Tools\EZ Tools> .\MFTECmd.exe -f 'C:\Investigation\FIN-WKS-014\C\$Extend\$J' --csv C:\Investigation\ --csvf j.csv
```

<br>
<h3>Timeline Explorer</h3>

<img width="1316" height="180" alt="image" src="https://github.com/user-attachments/assets/beb3e626-b001-4caf-afd5-dfaeaed52d59" />

<br>
<br>

<p>At what time did <code>j.mercer</code> clear his Recent Items list, in UTC? (Answer format: <code>YYYY-MM-DD HH:MM:SS</code>)<br>
<code>2026-08-21 14:23:23</code></p>


```bash
> cd 'C:\Users\DFIRUser\DFIR Tools\EZ Tools'
```

```bash
> Get-ChildItem 'C:\Investigation\FIN-WKS-014\C\$Extend' -Force
```

<img width="1143" height="220" alt="image" src="https://github.com/user-attachments/assets/92eed30d-e486-4ec0-93e3-0a3c60eccee7" />

<br>
<br>

```bash
> .\MFTECmd.exe -f 'C:\Investigation\FIN-WKS-014\C\$Extend\$J' --csv C:\Investigation --csvf j.csv
```

<img width="1222" height="849" alt="image" src="https://github.com/user-attachments/assets/b9073b5b-5f82-4740-b901-d0a3033ae92f" />

<br>
<br>
<h3>Registry Explorer</h3>

<p>What was the last search term that j.mercer queried in File Explorer?<br>
<code>signed</code></p>

<p>

- Open Registry Explorer from DFIR Tools\EZ Tools and use File > Load hive.<br>
- Open <code>C:\Investigation\FIN-WKS-014\C\Users\j.mercer\NTUSER.DAT</code>.
- In the left pane, go to <code>Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery</code>.</p>

<img width="1233" height="557" alt="image" src="https://github.com/user-attachments/assets/a0390254-59f7-49ac-b5c7-2dfe69003a27" />

<br>
<br>
<br>

<p align="center"><img width="900px" src="https://github.com/user-attachments/assets/55c0c233-377f-4026-ac38-8aa18de9941c"><br>
                  <img width="300px" src="https://github.com/user-attachments/assets/d47a4cbc-9d98-4006-b5d1-a9eeb4b296ee"></p>

