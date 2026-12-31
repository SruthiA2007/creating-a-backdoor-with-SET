# creating-a-backdoor-with-SET
creating a backdoor with SET - Ethical Hacking Techniques course

# AIM:
To Create a backdoor with Social Engineering Toolkit (SET)

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode


### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:
Social Engineering attacks are the various cons used by the hackers to trick people into providing sensitive data to the attackers. 
The command sudo setoolkit in the prompt gives menu with set prompt:
## OUTPUT
<img width="1332" height="623" alt="image" src="https://github.com/user-attachments/assets/601a49cf-0f4f-4ca9-a64d-07c059e6d081" />



The command sudo setoolkit in the prompt gives menu with set prompt. Select menu1 for Social Engineering Attacks:
## OUTPUT
<img width="1545" height="743" alt="image" src="https://github.com/user-attachments/assets/88c33ba8-7370-45a3-b60e-2da017a07666" />




It displays the following menu and select 2 for Website Attack Vectors:
## OUTPUT
<img width="1323" height="617" alt="image" src="https://github.com/user-attachments/assets/2ec77acd-1d36-4315-ba62-91bf2b5dcac3" />



The Credential Harvester Attack Method displays the following menu. In this menu1 for Web Templates is selected:
## OUTPUT
<img width="1327" height="510" alt="image" src="https://github.com/user-attachments/assets/b987a139-d871-49ec-8c2e-ccb9bfb9f7e6" />



It shows the following screen in which the ip address of the attacker need to be given which is the default value:
## OUTPUT
<img width="1326" height="787" alt="image" src="https://github.com/user-attachments/assets/62db4908-2ade-4262-b046-6af124f21d1e" />





It shows the following screen in which the option Google can be selected:
## OUTPUT
<img width="1325" height="632" alt="image" src="https://github.com/user-attachments/assets/11df4a28-1146-408e-ad85-9f6e6a5eff7c" />





SET starts my Kali Linux Webserver on port 80, with the fake Google account login page. The setup is done:
## OUTPUT
<img width="1326" height="621" alt="image" src="https://github.com/user-attachments/assets/468547ef-f16c-4a8a-9de0-8632a091bac8" />




In windows IE, on giving the url http://192.168.1.2 (use appropriate IP address), the fake Google page is displayed. The victim can enter the username and password
## OUTPUT
<img width="1277" height="1231" alt="Google Sign-In Screen with Sruthi Account" src="https://github.com/user-attachments/assets/f4885144-7701-4eb3-b459-fa722c6bb988" />



SET logs the information regarding the Google credentials:
## OUTPUT
<img width="1327" height="420" alt="image" src="https://github.com/user-attachments/assets/b6dd065d-84d4-44c9-91a6-03caba4aa8b1" />



SET logs the information in the xml file under /root/.set directory:
## OUTPUT
<img width="1840" height="854" alt="Parrot Terminal XML Report Display" src="https://github.com/user-attachments/assets/589c239e-6215-4d21-959c-9e2ba416f59f" />













## RESULT:
The Social Engineering Toolkit (SET) is used to create backdoor is  examined successfully
