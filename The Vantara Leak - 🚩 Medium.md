<h1 align="left">The Vantara Leak</h1>

<p align="left">
  <img src="https://img.shields.io/static/v1?label=Category&message=DFIR&color=24292e&style=flat-square&v=1" /> &nbsp;
  <img src="https://img.shields.io/badge/Platform-TryHackMe-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Level-Medium-24292e?style=flat-square" /> &nbsp;
  <img src="https://img.shields.io/badge/Completed-2026, Nov 28%20-darkgreen?style=flat-square" /> &nbsp;
  <a href="https://www.linkedin.com/in/rosanafssantos/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"  alt="LinkedIn"/></a> &nbsp;
  <a href="https://github.com/RosanaFSS"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" height="30" alt="GitHub"/></a> &nbsp;
</p> 

<h3>Scenario</h3>
<p>On 5th June, Vantara Financial Group's internal SOC escalated a series of alerts to TSS under their incident-response retainer. Monitoring flagged anomalous authentication activity against a finance-department file server, followed by large outbound transfers to an unfamiliar external host.<br>

Vantara has isolated the affected file server but cannot yet account for how the account was compromised, how long the attacker had access, or which other systems were touched. TSS has been engaged to scope the breach, determine impact, and drive the adversary out.
<p><em>Answer the questions below</em></p>

<p>Which executable was launched interactively from the Downloads folder on the incident date?<br>
<code>VPNSETUP_V2.1.EXE</code></p>

```bash
 PS C:\Users\DFIRUser\DFIR Tools\EZ Tools> .\PECmd.exe -d C:\Users\DFIRUser\Vantara-Artefacts\TSS-CASE-001\C\Windows\prefetch\ --csv C:\Users\DFIRUser\Desktop\Output\ --csvf prefetch.csv
```


 <img width="685" height="134" alt="image" src="https://github.com/user-attachments/assets/ed0f76ef-dcb7-469a-ac7a-bcf4e245065f" />

 <br>
 <br>

 <img width="1326" height="202" alt="image" src="https://github.com/user-attachments/assets/9b1df962-28e9-48e8-a8de-3955b14c7092" />

 <br>
 <br>

 <img width="1301" height="486" alt="image" src="https://github.com/user-attachments/assets/b9cd0088-1666-48dd-886c-2545fc0e763f" />

<br>
<br>

 <img width="1329" height="472" alt="image" src="https://github.com/user-attachments/assets/7ae68860-fbbf-46a6-98f5-d9b75ddee463" />

```bash
 \VOLUME{01d71662a431c260-a8a4c362}\USERS, \VOLUME{01d71662a431c260-a8a4c362}\USERS\DANIEL.AVERY, \VOLUME{01d71662a431c260-a8a4c362}\USERS\DANIEL.AVERY\DOWNLOADS,
```

 <img width="1281" height="232" alt="image" src="https://github.com/user-attachments/assets/7e821d99-dbd6-4b7b-bee2-7854ccf81529" />


<br>
<br>
<p>What is the SHA1 hash of this executable?<br>
<code>d3c83599d21508c14ffe67d87abf5a83ddc4d157</code></p>



<img width="673" height="34" alt="image" src="https://github.com/user-attachments/assets/fb5a6dac-8627-4318-99ad-891210043979" />

<br>
<br>

<img width="1141" height="411" alt="image" src="https://github.com/user-attachments/assets/2e39b495-c6f8-4717-8fa0-e87f521ebc56" />

<br>
<br>
<p>The executable from Q1 dropped a next stage payload. Which native Windows binary was used to deliver it?<br>
<code>certutil.exe</code></p>


<img width="1157" height="419" alt="image" src="https://github.com/user-attachments/assets/4db4622d-28e0-452c-bd34-24f35880c2ce" />


<br>
<br>
<p>What legitimate Windows process was the dropped payload impersonating?<br>
<code>svchost.exe</code></p>

<img width="1167" height="427" alt="image" src="https://github.com/user-attachments/assets/47f03ac4-fe13-484c-a37b-f1378efc6ee5" />

<br>
<br>

<p>What is the name of the scheduled task created for persistence?<br>
<code>MicrosoftEdgeUpdateCore</code></p>

<img width="646" height="160" alt="image" src="https://github.com/user-attachments/assets/b48a4093-801d-445c-a1a5-39529fe7d251" />

<br>
<br>

<p>What is the full executable path configured in that task?<br>
<code>C:\Users\daniel.avery\AppData\Local\Temp\svchosts.exe</code></p>

<img width="1193" height="495" alt="image" src="https://github.com/user-attachments/assets/fd48accc-2c4a-4d98-99a1-70f1447e400f" />

<br>
<br>
<p>Which tool was used to enumerate domain trust relationships during the reconnaissance phase?<br>
<code>nltest</code></p>

<p>Which domain account did the attacker use in the lateral movement attempt?<br>
<code>VFG\svc.backup</code></p>

<img width="655" height="155" alt="image" src="https://github.com/user-attachments/assets/64dec864-f1f1-4e67-b98e-9c49d4466579" />

<br>

<img width="647" height="158" alt="image" src="https://github.com/user-attachments/assets/0df01639-fd4b-4b81-86b7-ee45173336fc" />

```bash
net use Z: \\VFG-FS01\Finance  /user: VFG\svc.backup -------------
```

 <p>A local account was found on this machine that was not provisioned by IT. It was probably created during the attack time. What is its name?<br>
 <code>helpdesk$</code></p>

 <img width="689" height="207" alt="image" src="https://github.com/user-attachments/assets/d5f6b6af-8884-42f7-bf25-3fe33faaa380" />

 <br>
 <br>

 <img width="1321" height="547" alt="image" src="https://github.com/user-attachments/assets/fd375919-75e9-4a16-90df-14c32064c9ba" />



<p>A financial document was opened on this machine during the attack. What is its filename?<br>
<code>Q1_2026_Revenue_Summary.txt</code></p>

<img width="681" height="295" alt="image" src="https://github.com/user-attachments/assets/b4222ad6-dff0-4c12-b758-e65a86d226f6" />

<br>
<br>
 
C: \ U s e r s \ d a n i e l . a v e r y \ D o c u m e n t s \ V F G - P r o j e c t s \ F i n a n c e R e p o r t s \ Q 1 _ 2 0 2 6 _ R e v e n u e _ S u m m a r y . t x t     

```bash
F i n a n c e R e p o r t s        Q 1 _ 2 0 2 6 _ R e v e n u e _ S u m m a r y . t x t         C:\Users\daniel.avery\Documents\VFG-Projects\FinanceReports\Q1_2026_Revenue_Summary.txt        vfg-ctr-w019 
```

```bash
 k n o w n f o l d e r : { - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - }
 /C:\                   P 1         Users < 	                     U s e r s   f 1        daniel.avery  J 	     d a n i e l . a v e r y    \ 1          Documents D 	       D o c u m e n t s    f 1         VFG-Projects  J
 V F G - P r o j e c t s f 1    FINANC~1  N 	F i n a n c e R e p o r t s     j     -       i     b    C:\Users\daniel.avery\Documents\VFG-Projects\FinanceReports  `  X       vfg-ctr-w019    
```

<br>
<br>
<p>A compressed archive was found in a system directory during the investigation. What is its file size in bytes?<br>
<code>472</code></p>

```bash
PS C:\Users\DFIRUser\DFIR Tools\EZ Tools> .\MFTECmd.exe -f 'C:\Users\DFIRUser\Vantara-Artefacts\TSS-CASE-001\C\$MFT' --csv C:\Investigation --csvf mft.csv
```

<img width="1260" height="261" alt="image" src="https://github.com/user-attachments/assets/3f66b481-4ee5-4736-8626-bb4c191cf7f5" />

<br>
<br>
<p>A common user discovery command was executed 10 times by the contractor and once by the attacker via PowerShell. What is the command and its total execution count on this machine? (Format: Command, count)<br>
<code>------,--</code></p>

<img width="1268" height="318" alt="image" src="https://github.com/user-attachments/assets/d41fec72-e393-4a62-9be4-7cabb1a7a35c" />

<img width="935" height="516" alt="image" src="https://github.com/user-attachments/assets/805f7590-0b68-4607-b884-0e0360fde18e" />

<img width="1262" height="523" alt="image" src="https://github.com/user-attachments/assets/c5b69b91-8a3b-47b6-9d9a-72c45942da78" />

<br>
<br>


<br>
<br>
<br>


<p align="center"><img width="900px" src="https://github.com/user-attachments/assets/8cc5344a-d01b-4b02-8df7-65da026512bd"><br>
                  <img width="300px" src="https://github.com/user-attachments/assets/3b3d3c8b-d6b9-432a-9e42-c6d22d8bb186"></p>
