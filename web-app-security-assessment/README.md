# Web Application Security Assessment

A full security test of a real web application, from the outside in.

This one is a web app penetration test. I took a requisition and approval platform (think of it as the system that controls how an organization raises, approves and pays for spending) and I tried to break into it the way an attacker would. Then I opened the hood and read the actual code to check that the locks were real and not just painted on.

The client details are redacted here. This is the portfolio version, so you will not find the real name, the real URLs or the backend address anywhere in the report. The findings are all real.


## What I actually did

I worked in three stages, each one with more access than the last.

**Stage one, as a total stranger.**

No login, no account, nothing. I checked whether a logged out person could reach pages they should not, whether the login form quietly tells you which emails are real, whether the password reset leaks the same thing, and whether the security headers were set up properly.

**Stage two, as a logged in staff member.**

Now I had an account, a low one. I logged in as a normal staff user and then as a department manager, and I tried to do things I was not allowed to do. Approve another department's request. Approve my own. Reach money data meant for finance. The whole point of this stage is one question: can someone with a small amount of power grab a big amount of power.

**Stage three, reading the code.**

This is the part most people skip. A hidden button is not security. So I went into the database and read the actual rules and the actual functions that approve requests and move money, line by line, to make sure the server itself says no, even when there is no button to click.


## What I found

The short version: it held.

I came in expecting to walk out with a list of holes. On the server side I did not find an exploitable one. Access control was enforced everywhere I looked, the money actions checked who you were before they did anything, and even the file storage for receipts was locked down and kept receipts from being deleted after the fact.

I did write up three low level observations, the small hardening stuff, plus a clear next steps section showing where a deeper pass would go. A report that says everything is perfect is a report nobody should trust, so I showed the full picture, strengths and roadmap both.


## What is in this folder

`Web_Application_Security_Assessment.pdf` is the full report. Executive summary, scope, the methodology, the findings, the controls I verified, and what is still left to test.


## Why this one matters to me

The SOC investigation I did was me watching traffic and spotting an attack. This one is the other side of the coin. This is me thinking like a builder and an attacker at the same time, which is pretty much the whole job of application security.

I build web apps for a living. So reading someone's auth logic and asking "okay but what stops me from doing the bad thing" is not a stretch for me, it is home turf. That is the point of putting this here.


## Tools

Browser developer tools, the database SQL console for reading the rules, and a lot of patience. Methodology follows the OWASP testing guide.
