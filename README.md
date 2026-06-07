# ⚡Lab 6 -- LIAN_YU: PENETRATION TESTING REPORT ⚡

> *Machine IP:* 10.48.166.118 </br>
> *User:* slade </br>
> *Status:* Rooted / Compromised </br></br>
<img width="845" height="223" alt="image" src="https://github.com/user-attachments/assets/903c2369-3c52-4cac-a7b6-4b3e1c42c377" /></br>
<img width="845" height="443" alt="image" src="https://github.com/user-attachments/assets/660728f6-4476-4dda-8931-0e003087635d" /></br></br>

---

## 🛡️ 1. RECONNAISSANCE & ENUMERATION

The initial phase focused on identifying open ports and discovering hidden directories on the web server.

### 1.1 Network Scanning (Nmap)
An aggressive service scan was performed to map the attack surface.
* *Port 21:* FTP (vsftpd 3.0.2)
* *Port 22:* SSH (OpenSSH 6.7p1) 
* *Port 80:* HTTP (Apache) 
* *Port 111:* RPCBind 

1. > Nmap Scan Results </br></br>
   > <img width="845" height="373" alt="image" src="https://github.com/user-attachments/assets/4ee71b82-a4a1-4b56-a566-6b7af13d4cd8" />

### 1.2 Web Directory Discovery (Gobuster)
Brute-forcing directories revealed a hidden path on the web server.
* Found /island directory.
* Found sub-directory /2100.
* Discovered a sensitive file: green_arrow.ticket.

2. > Image 2: Gobuster Directory Enumeration </br></br>
<img width="845" height="223" alt="image" src="https://github.com/user-attachments/assets/c4ebeb51-b9cb-457e-801c-e18087d73009" /></br>
<img width="845" height="223" alt="image" src="https://github.com/user-attachments/assets/49019f93-2aa5-4e20-a635-3b1ccc409cb9" /></br>
<img width="845" height="353" alt="image" src="https://github.com/user-attachments/assets/44922fdb-3557-4ac5-876b-20e58c461af8" /></br>
<img width="845" height="223" alt="image" src="https://github.com/user-attachments/assets/f7c294c2-4e4c-4d2c-bef8-6ee7e4dd90d3" /></br>
<img width="845" height="493" alt="image" src="https://github.com/user-attachments/assets/5517c458-3a37-400f-8bfa-6d9e70ceaa79" /></br>
<img width="845" height="393" alt="image" src="https://github.com/user-attachments/assets/260aa5ee-c4bd-454e-a35d-78ba62e17318" /></br>

---

## 🛠️ 2. EXPLOITATION & DATA RECOVERY

### 2.1 Ticket Analysis
The .ticket file contained a base64-encoded string: RTy8yhB0dscX. After decoding, it provided the codeword for the FTP service.

3. > Image 3: Ticket Content</br></br>
<img width="845" height="223" alt="image" src="https://github.com/user-attachments/assets/0634b779-83cd-4afe-b077-8d4c8172c56d" /></br>
<img width="845" height="373" alt="image" src="https://github.com/user-attachments/assets/426e5f42-d899-47a8-9ec9-373c08080835" /></br>
<img width="845" height="373" alt="image" src="https://github.com/user-attachments/assets/5865b3dc-6abd-4d2c-8dc9-6e083f592fd7" /></br>


### 2.2 FTP Data Exfiltration
Accessing the FTP server as user vigilante allowed for the recovery of hidden image files[cite: 184, 186].
*Files retrieved:* Leave_me_alone.png, Queen's_Gambit.png, and aa.jpg.

4. > Image 4: FTP Session and File Listing</br>
   > <img width="645" height="473" alt="image" src="https://github.com/user-attachments/assets/8418dba3-6cf8-4f5f-ad4a-1376797d4481" /></br>
   > <img width="645" height="473" alt="image" src="https://github.com/user-attachments/assets/68d283e2-a473-4479-9090-98c44b2c190a" />

### 2.3 Hex Header Repair
The file Leave_me_alone.png was corrupted.By analyzing the hex data, it was discovered that the file headers were incorrect.
* *Repair Method:* Used a Python script to write the correct PNG magic bytes (89 50 4E 47).
* *Result:* The image was restored, providing a password for steganographic extraction.

5. > Image 5: Hex Editing and Image Recovery</br>
<img width="845" height="327" alt="image" src="https://github.com/user-attachments/assets/83150275-d186-487e-91e0-ee04f8bf819a" /></br>
<img width="845" height="300" alt="image" src="https://github.com/user-attachments/assets/eab861b7-97c4-4835-aea9-7e2c3adceaf4" /></br>
<img width="845" height="278" alt="image" src="https://github.com/user-attachments/assets/3f7353db-7b5a-4bfc-a4e6-545063bb133b" /></br>
<img width="845" height="67" alt="image" src="https://github.com/user-attachments/assets/03341dad-c31b-4a3b-b59e-ccc1ff0e2d40" /></br>
   ><img width="845" height="617" alt="image" src="https://github.com/user-attachments/assets/d1aedd92-de0b-4b9d-93ab-d8dc083a5c9a" />

---

## 🕵️ 3. STEGANOGRAPHY & INITIAL ACCESS

### 3.1 Steghide Extraction
Using the password found from the repaired image, I extracted hidden data from aa.jpg.
* *Extracted File:* ss.zip.
* *Contents:* passwd.txt and shado (shadow file).
* *Credential Found:* User slade password is M3tahuman.

6. > Image 6: Steghide Extraction and Zip Content</br>
<img width="845" height="477" alt="image" src="https://github.com/user-attachments/assets/84a2116e-cb70-4527-abdb-c38c6575c171" /></br>
   > <img width="845" height="351" alt="image" src="https://github.com/user-attachments/assets/1ab5df4a-288b-410f-8992-2b8e2737eef0" />


### 3.2 SSH Initial Access
With the decrypted credentials, I successfully logged into the system via SSH.

* *User Flag:* THM{P30P7E_K33P_53CRET5_COMPUT3R5_DON'T} 

7. > (Image 7: SSH Login and User Flag)</br>
     <img width="845" height="592" alt="image" src="https://github.com/user-attachments/assets/36b72e5c-e668-43f8-aa24-f689e1348cd9" /></br>
        <img width="845" height="237" alt="image" src="https://github.com/user-attachments/assets/cfc6612a-ce7f-41f0-b4eb-d4fee130a4dd" />

---

## 🚀 4. PRIVILEGE ESCALATION

### 4.1 Exploiting Sudo Permissions
Checking the user's privileges revealed that slade could run pkexec with root authority.

* *Exploit Command:* sudo pkexec /bin/sh
* *Privilege Level:* Root 

8. > Image 8: Sudo Permissions and Privilege Escalation</br>
    ><img width="845" height="195" alt="image" src="https://github.com/user-attachments/assets/ec6aca22-bbbf-450b-bc57-6e3a1507ba69" />


The final system flag was captured from the root directory.

* *Root Flag:* THM{MY_WORD_15_MY_BOND_IF_I_ACC3PT_YOUR_CONTRACT_THEN_IT_WILL_BE_COMPL3TED_OR_I'LL_BE_D34D} 

9. > Image 9: Final Root Flag</br>
    ><img width="845" height="431" alt="image" src="https://github.com/user-attachments/assets/1a75f2bd-07fb-4984-a712-c57d4db86286" />



---

## 🏁 5. MISSION SUMMARY
* *Room:* Lian_Yu 
* *Points Earned:* 180
* *Tasks Completed:* 1 
* *Hacker Level:* Skyrocketing 

10. > Image 10: TryHackMe Completion Badge
<img width="845" height="399" alt="image" src="https://github.com/user-attachments/assets/1092402e-6943-43d9-97f1-b59c0dd524d0" />
<img width="845" height="482" alt="image" src="https://github.com/user-attachments/assets/8a1fb2ac-95d0-48ef-abb8-0c7ab603a6b4" />
