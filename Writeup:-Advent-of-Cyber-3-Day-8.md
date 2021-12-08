# Advent of Cyber - Day 8

Link: [Advent Of Cyber 3 on TryHackMe](https://tryhackme.com/room/adventofcyber3)

### Question 1

If you want to RDP into the machine, start the AttackBox and enter the following into a terminal: xfreerdp /u:Administrator /p:grinch123! /v:$ip - The credentials for the machine are Administrator as the username, and grinch123! as the password.

Answer: `No answer needed`

### Question 2

Each transcription log is a simple plain text file that you can open in any editor of your choice. While the filenames are random, you can get an idea as to which log "comes first" by looking at the Date Modified or Date Created attributes, or the timestamps just before the file extension!

Open the first transcription log. You can see the commands and output for everything that ran within PowerShell, like whoami and systeminfo!

What operating system is Santa's laptop running ("OS Name")?

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/aoc3/day8/2.png?raw=true)

Answer: `Microsoft Windows 11 Pro`

### Question 3

Review each transcription log to get an idea for what activity was performed on the laptop just after it went missing. In the "second" transcription log, it seems as if the perpetrator created a backdoor user account!

What was the password set for the new "backdoor" account?

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/aoc3/day8/3.png?raw=true)

Answer: `grinchstolechristmas`

### Question 4

In one of the transcription logs,  the bad actor interacts with the target under the new backdoor user account, and copies a unique file to the Desktop. Before it is copied to the Desktop, what is the full path of the original file? 

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/aoc3/day8/4.png?raw=true)

Answer: `C:\Users\santa\AppData\Local\Microsoft\Windows\UsrClass.dat`

### Question 5

The actor uses a Living Off The Land binary (LOLbin) to encode this file, and then verifies it succeeded by viewing the output file. What is the name of this LOLbin?

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/aoc3/day8/4.png?raw=true)

Answer: `C:\Users\santa\AppData\Local\Microsoft\Windows\`

### Question 6
### Question 7
### Question 8
### Question 9
### Question 10
### Question 11
### Question 12
### Question 13
### Question 14
