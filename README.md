# Router-Switch-Configuration

Simple and beginner-friendly guide for configuring routers and switches using PuTTY, including console setup, basic commands, and SSH access.

📌 Overview

PuTTY is a lightweight terminal tool used to configure network devices such as routers and switches via:

Console

SSH

Telnet

For beginners, Console + PuTTY is the most reliable and recommended method.

🧰 Requirements

To configure a router or switch using PuTTY, you need:

A physical Router/Switch (e.g., Cisco)

Console Cable

(RJ45 to USB / RJ45 to Serial)

Laptop/PC

PuTTY installed

🔌 1. Console Connection (Most Common & Easiest)

✅ Step 1: Connect Cable

Console cable → device Console port

Other end → USB port of your laptop

✅ Step 2: PuTTY Setup

Open PuTTY

Select Serial

Serial Line → Check in Device Manager (COM3 / COM4 / COM5)

Speed (Baud Rate) → 9600

Click Open

You will now see the device’s CLI (Command Line Interface).

⚙️ 2. Basic Router/Switch Configuration

🔹 Enter Privileged Mode

enable

🔹 Enter Global Configuration

configure terminal

🔹 Set Hostname

hostname R1

🔹 Set Enable Password

enable secret cisco123

🔹 Configure Interface (Router Example)

interface g0/0

ip address 192.168.1.1 255.255.255.0

no shutdown

🔹 Save Configuration

write memory


or

copy running-config startup-config

🔐 3. SSH-Based Configuration

After performing basic configuration via Console:

Set IP

Set username/password

Enable SSH

Then in PuTTY:

Connection type → SSH

IP address → device IP

Port → 22

Now you can configure the device remotely.

📝 4. Summary

Topic	Answer

Can PuTTY configure routers & switches?	✔ Yes

Best method for beginners?	✔ Console cable (Serial)

Can SSH/Telnet be used?	✔ Yes, after initial setup

Why PuTTY?	Lightweight, reliable, widely used  
