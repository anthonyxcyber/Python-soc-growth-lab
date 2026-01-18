# Python-soc-growth-lab
This repository is going to be about learning Linux from the ground up and sharing  as I go. It breaks down basic commands, concepts, and workflows in plain language for beginners who want to actually use Linux, not just read about it. Everything here is written from a learner’s perspective, so it’s practical, simple, and easy to follow.

What this repo is

Short lab repo to learn Python the way SOC analysts use it.

What Python is simply:

• A general-purpose programming language

• Used to automate tasks, analyze data, and glue systems together

• In cybersecurity, Python is a force multiplier

Python is like giving instructions to a very fast, very literal assistant. You tell it exactly what to do, step by step, and it never gets tired or forgets. The better and clearer your instructions are, the more powerful things it can help you build.

How Python is used in cybersecurity?

• Parsing logs

• Automating checks

• Detecting patterns

• Writing small tools

• Speeding up investigations

Python basics:
Variables

• Store data

• Examples: numbers, text, true or false

Concept: 

• Variables = labeled boxes holding information

Input and output

• print() shows output

• input() gets user input

Cyber use:

• Ask for filenames

• Show alerts

• Display results

Data containers:

Lists

• Ordered collections

• Can loop through them

Cyber use:

• IP lists

• User lists

• IOC lists

What Python is great for

- Automation (saving time)
  
- Data + scripts

- Cybersecurity tools
  
- Web apps
  
- AI / machine learning

Basic Linux Commands, Concepts, and Workflows 

This section covers the core Linux ideas and commands you actually need to *use* the system day to day. The goal isn’t memorization it’s understanding what’s happening so Linux stops feeling confusing and starts feeling logical.

The Terminal (what it really is)
The terminal is just a text-based way to talk to your computer.  
Instead of clicking buttons, you type clear instructions and Linux responds immediately.  
Think of it like texting commands to your system instead of using a mouse.


Where you are and what’s around you
Linux is built like a giant folder tree.

• `pwd` – shows where you are  
• `ls` – shows what’s in the current folder  
• `cd folder_name` – move into a folder  
• `cd ..` – go back one level  

Analogy: you’re walking through rooms in a building and asking “where am I?” and “what’s in this room?”


Reading and viewing files
Linux assumes you want to *see inside* files often.

• `cat file.txt` – show the whole file  
• `less file.txt` – scroll through a file  
• `head file.txt` – show the top lines  
• `tail file.txt` – show the bottom lines  

This is huge for logs, configs, and troubleshooting.

Permissions (why Linux sometimes says “no”)
Linux controls who can read, write, or run files.

• `ls -l` – view permissions  
• `chmod` – change permissions  
• `sudo` – run a command as admin

Analogy: files have locks. Some people can look, some can edit, some can execute.


Running programs and commands
Most Linux tools are small programs you run directly.

• `./script.sh` – run a script  
• `python3 file.py` – run Python  
• `which command` – find where a program lives  

almost everything is a command.


Pipes and redirection 
Linux lets you chain commands together.

• `|` – send output of one command into another  
• `>` – write output to a file  
• `>>` – append output to a file  

Example:
`ls | grep txt`  
Translation: list files → filter ones with “txt”


Searching and filtering text
Linux is excellent at finding needles in haystacks.

• `grep word file.txt` – search for text  
• `find /path -name file.txt` – find files  
• `wc -l file.txt` – count lines  

This is essential for logs, configs, and security work.


Processes (what’s running right now)
Your system is always running programs.

• `ps` – list processes  
• `top` / `htop` – live system view  
• `kill PID` – stop a process  

Analogy: task manager, but with precision control.


Networking basics
Linux exposes the network clearly.

• `ip a` – see network interfaces  
• `ping google.com` – test connectivity  
• `ss -tuln` – see listening ports  

Understanding this removes a lot of “why isn’t it working?” moments.

