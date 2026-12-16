# ticket-lifecycle

<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle: Intake Through Resolution</h1>
This tutorial is designed to allow me to work through a ticket lifecycle while working as an agent and an end user. I create support tickets (as a user), respond to tickets (as an agent), focus on priorities through SLA while resolving issues in a timely manner. 

The purpose is to understand how to work through a ticket lifecycle, over observing the system interface.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows Server 22 (21H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake
- Assignment and Communication
- Working the Issue
- Resolution

<h2>Prerequisites</h2>

Complete Labs 1 & 2. Confirm the following exist:
• Departments: Support, SysAdmins, Online Banking

• Agents created

• SLAs: Sev-A, Sev-B, Sev-C & levels created

• Users created

• Help topics created in Lab 2

<h2>Lifecycle Stages</h2>
Ticket Lifecycle

Intake → Triage → Classification → Assignment/Transfer → 

Investigation → Communication → Resolution → Closure

<h3>Part 1 — Ticket 1: Business-Critical Banking Outage </h3>

As an end user, create a ticket with a scenario similar to:
“The entire mobile and online banking system is unavailable. Customers cannot log in or complete transactions.”

Triage the ticket as Agent 1
1. Sign in as Agent 1

2. Open the ticket.
   
3.. Before changing anything, record or observe:
   • Priority
   • Department
   • SLA
   • Assigned agent/team
   • Status
   
4. Consider the business impact: Example- A customer-facing banking platform is unavailable for many users.

5. Set the ticket properties:

<img src="images/osticket-post11.png" alt="osTicket logo"/>

/Users/ericseil/Documents/GitHub/ticket-lifecycle/osticket-post11.png

• Department: Online Banking
• SLA: Sev-A
• Priority: use the highest appropriate priority available in your lab.
• Assignment: Assign to an appropriate agent or the Major Incident Team if configured.

6. Access-Control Exercise
-After transferring the ticket to Online Banking, remain signed in as agent
-Determine whether he can still view or modify it. Document what you observe and why you think the behavior changed.

Then sign in as the administrator to ensure the ticket can be worked by an authorized agent.

7. Work the ticket to resolution

Add at least two internal or user-facing updates that demonstrate investigation and communication. 

Example stages:
• Initial acknowledgement and impact assessment.
• Resolution update describing the simulated corrective action and service restoration.

Resolve the ticket only after the work log makes the sequence understandable to another technician.

<h3>Part 2- CFO Laptop Issue </h3>

Ticket 2: Executive Laptop Failure

1. As an end user, create a ticket with a scenario similar to:
“The CFO's laptop will no longer power on.”

2. Choose Personal Computer Issues.

3. Triage the ticket as Agent 1

Consider both technical severity and business impact. A single device is affected, but the user is a senior executive whose inability to work may create significant business impact.

4. Set the ticket properties:

   • Department: Support

   • SLA: Sev-B

   • Assign to: Agent 1

   • Priority: choose the level you believe is justified and be prepared to explain it.

5. Work the ticket to resolution

Add realistic notes such as:
• Verified power source and charger.

• Performed basic hardware troubleshooting.

• Determined that replacement or repair is required.

• Provided a loaner or replacement-device plan.

Resolve the ticket with a clear user-facing summary

<h3>Part 3 — Department Visibility and Escalation Exercise</h3>

Use one resolved or test ticket to explore ticket access.

1. Sign in as Agent 1

2. Move or transfer a ticket from Support to SysAdmins.

3. Observe whether Agent 1 can still view and modify the ticket.

4. Switch to an administrator account.

5. Grant agent 1 or extended access to SysAdmins if your osTicket configuration supports it.

6. Return to Agent Panel.

7. Observe what he can see and what he can change.

8. Compare view access with edit/ownership permissions.

<h3>Part 4- Review the Ticket History</h3>

1. Open each ticket and review its thread or history. Identify evidence of:

• Ticket creation

• Changes in department or assignment

• SLA or priority changes

• Agent responses

• Internal notes, if used

• Status changes

• Resolution

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
