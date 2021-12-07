# Redline

For this box I used the browser based remote.

Link: [Redline on TryHackMe](https://tryhackme.com/room/btredlinejoxr3d)

## Task 1

### Question 1

Who created Redline?

Answer: `FireEye`

## Task 2

### Question 1

What data collection method takes the least amount of time?

Answer: `Standard Collector`

### Question 2

You are reading a research paper on a new strain of ransomware. You want to run the data collection on your computer based on the patterns provided, such as domains, hashes, IP addresses, filenames, etc. What method would you choose to run a granular data collection against the known indicators?

Answer: `IOC Search Collector`

### Question 3

What script would you run to initiate the data collection process? Please include the file extension.

Answer: `RunRedlineAudit.bat`

### Question 4

If you want to collect the data on Disks and Volumes, under which option can you find it? 

Answer: `Disk Enumeration`

### Question 5

What cache does Windows use to maintain a preference for recently executed code? 

From [the Redline User Guide](https://www.fireeye.com/content/dam/fireeye-www/services/freeware/ug-redline.pdf)

Answer: `Prefetch`

## Task 3

### Question 1

Where in the Redline UI can you view information about the Logged in User?

Answer: `System Information`

## Task 4

### Question 1

Provide the Operating System detected for the workstation.

### Question 2

Provide the BIOS Version for the workstation.

### Question 3

What is the suspicious scheduled task that got created on the victim's computer? 

### Question 4

Find the message that the intruder left for you in the task.

### Question 5

There is a new System Event ID created by an intruder with the source name "THM-Redline-User" and the Type "ERROR". Find the Event ID #.

### Question 6

Provide the message for the Event ID.

### Question 7

It looks like the intruder downloaded a file containing the flag for Question 8. Provide the full URL of the website.

### Question 8

Provide the full path to where the file was downloaded to including the filename.

### Question 9

Provide the message the intruder left for you in the file.

## Task 5

### Question 1

What is the actual filename of the Keylogger?

### Question 2

What filename is the file masquerading as? 

### Question 3

Who is the owner of the file? 

### Question 4

What is the file size in bytes? 

### Question 5

Provide the full path of where the .ioc file was placed after the Redline analysis, include the .ioc filename as well

## Task 6

### Question 1

Provide the path of the file that matched all the artifacts along with the filename.

### Question 2

Provide the path where the file is located without including the filename.

### Question 3

Who is the owner of the file?

### Question 4

Provide the subsystem for the file.

### Question 5

Provide the Device Path where the file is located.

### Question 6

Provide the hash (SHA-256) for the file.

### Question 7

The attacker managed to masquerade the real filename. Can you find it having the hash in your arsenal? 

## Task 7

### Question 1

Can you identify the product name of the machine?

Go to `System Information`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/redline/7.1.png?raw=true)

Answer: `Windows 7 Home Basic`

### Question 2

Can you find the name of the note left on the Desktop for the "Charles"?

### Question 3

Find the Windows Defender service; what is the name of its service DLL? 

### Question 4

The user manually downloaded a zip file from the web. Can you find the filename? 

### Question 5

Provide the filename of the malicious executable that got dropped on the user's Desktop.

### Question 6

Provide the MD5 hash for the dropped malicious executable.

### Question 7

What is the name of the ransomware?

## Task 8

### Question 1

Read the above.

Answer: `No answer needed`