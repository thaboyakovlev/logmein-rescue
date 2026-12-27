<h1 align="center">Logmein Rescue - Remote Support Console for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Logmein Rescue, remote support software, technician console, attended access, Windows troubleshooting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Logmein Rescue on Windows, reference page banner" width="100%"></p>

<h2 align="center">Launch the Installer</h2>

<p align="center">
  <a href="https://thaboyakovlev.github.io/logmein-rescue/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A is a helpdesk lead at a mid-sized managed services provider who has run Logmein Rescue for about seven years. Most days are spent jumping onto client machines, clearing tickets live, and handing sessions off to tier two when a problem outgrows a fifteen-minute call.

## Opening question

> Q: What does a normal day with Logmein Rescue actually look like for you?

The day starts in the Technician Console, usually with a queue of tickets pulled from our PSA. I send the customer a session link from the applet, they click through the nine-digit PIN, and I am on their desktop. Reboot and reconnect in the same session is the feature I lean on most, since half of Windows fixes need a restart.
​
## On the workflow

> Q: How do you start a session without making the end user feel lost?
​
I generate the support link and PIN directly in the Technician Console and read them out on the phone while they click. If they are nervous, I switch to the Calling Card view so it is just one big button. Attended access beats walking someone through a remote desktop tool they have never opened.

> Q: What happens mid-session when you need to see more than the screen?

Multi-monitor handling and the keyboard and mouse lock are what I reach for. If a driver update is stalling, I drop into the command line over the session rather than asking them to describe an error box. Built-in screen capture lets me log the fault without pausing to ask permission for a screenshot tool.

> Q: How do you close out a call?

I use session reporting to generate the summary and attach the chat transcript to the ticket. If the issue needs escalation, I transfer the session to a tier-two tech instead of starting a new one. Then I end the session from the console so the end user is disconnected cleanly.

## Hot takes

| Topic | Hot take |
|---|---|
| Reboot reconnect | worth learning early |
| Calling Card | best kept at defaults |
| Multi-monitor | underrated |
| Session reporting | overrated for small tickets |
| Transferring sessions | worth the setup |

## Closing question

> Q: What would you tell someone starting with Logmein Rescue today?

Set up unattended access on your own machines first and practice on your own PC before you touch a client. Learn the reboot and reconnect flag early. Everything else about the console makes sense once you have survived a failed reconnect on a real ticket.
​
## Notes

Logmein Rescue is a trademark of LogMeIn, Inc. Product behavior shifts between releases and licensing tiers, so check the current vendor documentation for the features your organization has.

<!-- m:4c297eb36b -->

