# Advent of Cyber 4 - Day 9

Link: [Advent Of Cyber 4 on TryHackMe](https://tryhackme.com/room/adventofcyber4)

### Question 1

> Deploy the attached VM, and wait a few minutes. What ports are open?

Run `nmap -sV -sS $IP`

![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true)

Answer: `80`

### Question 2

> What framework is the web application developed with?

Browse to the page.

![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/2.png?raw=true)

Answer: `CVE-2021-3129`

### Question 3

> What CVE is the application vulnerable to?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) --> 

Answer: `CVE-2021-3129`

### Question 4

> What command can be used to upgrade the last opened session to a Meterpreter session?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `sessions -u -1`

### Question 5

> What file indicates a session has been opened within a Docker container?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `/.dockerenv`

### Question 6

> What file often contains useful credentials for web applications?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `.env`

### Question 7

> What database table contains useful credentials?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `users`

### Question 8

> What database table contains useful credentials?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `p4$$w0rd`

### Question 9

> What ports are open on the host machine?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `22,80`

### Question 10

> What is the root flag?



<!--- ![](https://github.com/AtomicMaya/knowledge-base/blob/main/writeup_resources/aoc4/day9/1.png?raw=true) -->

Answer: `THM{47C61A0FA8738BA77308A8A600F88E4B}`