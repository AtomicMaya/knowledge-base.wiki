# Splunk 2

For this box I used the browser based attack box.

Link: [Splunk 2 Room on TryHackMe](https://tryhackme.com/room/splunk2gcd5)

## Task 1

### Question 1

Deployed the virtual machine and connected to the website found at $ip:8000

Answer: `No answer needed`

## Task 2

### Question 1

I'm ready to get hunting with Splunk.

Answer: `No answer needed`

## Task 3

### Question 1

Amber Turing was hoping for Frothly to be acquired by a potential competitor which fell through, but visited their website to find contact information for their executive team. What is the website domain that she visited?

By following along the instructions we use the command `index="botsv2" amber` to get some information about Amber.

With `index="botsv2" sourcetype="pan:traffic" amber` we can find the following IP address: `10.0.2.101`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.1-1.png?raw=true)

To look for HTTP connections including that IP, we use `index="botsv2" sourcetype="stream:http" 10.0.2.101`.

This yields 2147 events, but we can whittle it down.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.1-2.png?raw=true)

We can attempt to remove duplicate sites visited by using the `dedup` command, like so: `index="botsv2" sourcetype="stream:http" 10.0.2.101 | dedup site`

This brings the number of results down to 107.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.1-3.png?raw=true)

We can restrict the view to a table of the site column using: `index="botsv2" sourcetype="stream:http" 10.0.2.101 | dedup site | table site`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.1-4.png?raw=true)

Finally, a competitor is in the same industry, so we can add that as a search keyword:

`index="botsv2" sourcetype="stream:http" 10.0.2.101 *beer* | dedup site | table site`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.1-5.png?raw=true)

Answer: `www.berkbeer.com`

### Question 2

Amber found the executive contact information and sent him an email. What image file displayed the executive's contact information? Answer example: /path/image.ext

By using the `index="botsv2" sourcetype="stream:http" 10.0.2.101 www.berkbeer.com` query, we can find a few datapoints:

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.2-1.png?raw=true)

We can further filter it to just the image collected by piping it through to the `table uri_path` command:

`index="botsv2" sourcetype="stream:http" 10.0.2.101 www.berkbeer.com | table uri_path`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.2-2.png?raw=true)

The two images that could be the correct answer are `/images/ceoberk.png` and `/images/chiefscience.png`. Chief Science Officers are rarely involved in such dealings so I went with the former.

Answer: `/images/ceoberk.png`

### Question 3

What is the CEO's name? Provide the first and last name.

To start, we need Amber's email address. 

The command `index="botsv2" sourcetype="stream:smtp" amber` produces the address `aturing@froth.ly`.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.3-1.png?raw=true)

We can then use the command `index="botsv2" sourcetype="stream:smtp" aturing@froth.ly berkbeer.com | table _raw` to get 4 results (in raw format).

A text search for "berk" will reveal an "mberk@berkbeer.com", a search for that will reveal a "Martin Berk".

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.3-2.png?raw=true)

Answer: `Martin Berk`

### Question 4

What is the CEO's email address?

Answer: `mberk@berkbeer.com`

### Question 5

After the initial contact with the CEO, Amber contacted another employee at this competitor. What is that employee's email address?

By going back to our initial emails view and scrolling down, we find:

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.5.png?raw=true)

Answer: `hbernhard@berkbeer.com`

### Question 6

What is the name of the file attachment that Amber sent to a contact at the competitor?

From the previous view, we can expand the attach_filename array to show the name of the filename.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.6.png?raw=true)

Answer: `Saccharomyces_cerevisiae_patent.docx`

### Question 7

What is Amber's personal email address?

By working off of the hint prompting us to look for encoded content, I found this base64 encoded block of text:

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.7-1.png?raw=true)

I put that block into [Cyberchef](https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true)) to get the following:

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/3.7-2.png?raw=true)

Answer: `ambersthebest@yeastiebeastie.com`

## Task 4

### Question 1

What version of TOR Browser did Amber install to obfuscate her web browsing? Answer guidance: Numeric with one or more delimiter.

The suggested searchstring is `index="botsv2" amber tor`, which yields hundreds of results. When attempting to download Tor Myself, the installer filename on Windows is `torbrowser-install`.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.1-1.png?raw=true)

Searching for `index="botsv2" amber tor torbrowser-install` yields the following:

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.1-2.png?raw=true)

Answer: `7.0.4`

### Question 2

What is the public IPv4 address of the server running www.brewertalk.com?

By searching for `index="botsv2" sourcetype="stream:http" www.brewertalk.com` and scrolling a bit, we find:

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.2.png?raw=true)

Answer: `52.42.208.228`

### Question 3

Provide the IP address of the system used to run a web vulnerability scan against www.brewertalk.com.

By focusing on the day with the most events, we can investigate the most common src for all events involving the website.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.3.png?raw=true)

Answer: `45.77.65.211`

### Question 4

The IP address from Q#2 is also being used by a likely different piece of software to attack a URI path. What is the URI path? Answer guidance: Include the leading forward slash in your answer. Do not include the query string or other parts of the URI. Answer example: /phpinfo.php

By looking at this command `index="botsv2" sourcetype="stream:http" 52.42.208.228 | dedup uri_path` we can deduce that a number of filetypes exist (.css, .php, .js, etc.), but that this is likely a PHP backend. As such we expand our query `index="botsv2" sourcetype="stream:http" 52.42.208.228 php | dedup uri_path`

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.4.png?raw=true)

Answer: `/member.php`

### Question 5

What SQL function is being abused on the URI path from the previous question?

When looking at the responses from before, we can filter using this query: `index="botsv2" sourcetype="stream:http" uri_path="/member.php"`

If we look a bit further, we can see the word: `error`, we can see the `updatexml` function is called and producess a XPath syntax error.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.5.png?raw=true)

Answer: `updatexml`

### Question 6

What was the value of the cookie that Kevin's browser transmitted to the malicious URL as part of an XSS attack? Answer guidance: All digits. Not the cookie name or symbols like an equal sign.

By filtering again using the command `index="botsv2" sourcetype="stream:http" 52.42.208.228 uri_path="/member.php"`, we can look at the `set_cookie` array. 

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.6.png?raw=true)

There are two different values: `1502408194` and `1502408189`, although only the latter works.

Answer: `1502408189`

### Question 7

What brewertalk.com username was maliciously created by a spear phishing attack?

By searching for `index="botsv2" sourcetype="stream:http" kevin`, we can find 13 events, in the first, within the `form_data` field, we can see the homograph `kIagerfield` be used to log into an account.

![](https://github.com/AtomicNicos/knowledge-base/blob/main/writeup_resources/splunk2/4.7.png?raw=true)

Answer: `kIagerfield`

## Task 5

### Question 1
### Question 2
### Question 3
### Question 4
### Question 5
### Question 6
### Question 7

## Task 6

### Question 1
### Question 2
### Question 3
### Question 4
### Question 5
### Question 6
### Question 7

## Task 7

### Question 1

You leveled up your Splunk-fu thanks to the BOTSv2 dataset.

Answer: `No answer needed`