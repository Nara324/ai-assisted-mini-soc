# Day 1: Reading a failed logon (Event ID 4625)

## What I did
I created two failed logons on my own Windows PC and compared the logs.

| Test | Logon Type | Sub Status | Meaning |
|---|---|---|---|
| User does not exist | 2 | 0xC0000064 | The username does not exist |
| Wrong password | 2 | 0xC000006A | The user exists, but the password is wrong |

## What I learned
- Always check the time and account name first. I almost read an old log as a new one.
- The Sub Status code shows the exact reason for a failed logon, even when the general error message is the same.

## Why it matters for a SOC
These codes help an analyst understand the attack. Many unknown usernames can mean username enumeration, while many wrong passwords on one account can mean password guessing.
