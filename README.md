# Comprehending-Tickets-with-Spiceworks

<h1>Overview : Comprehending Tickets Using Spiceworks</h1>

This repository outlines my home lab dedicated to **Understanding Tickets Using Spiceworks** in a **VirtualBox** setting. The purpose of the lab is to investigate how Spiceworks can facilitate the management of IT tickets, monitor service requests, and enhance support workflows.

<h2>Objectives</h2>

- **Learn Spiceworks Ticketing System:** Establish and configure Spiceworks to create, oversee, and monitor IT support tickets.
- **Ticket Management:** Gain insight into how to classify, prioritize, and allocate tickets to team members within a virtualized network environment.
- **Reporting and Analysis:** Discover how to produce reports on ticket resolution times, trends, and overall support performance.

<h2>Walkthrough</h2>

In this lab, we will concentrate on the ticketing services provided by Spiceworks, which is available at no cost, and examine how Remote Support can aid users.

To start, we will register for a Spiceworks account using an email address. After creating the account, we will configure a domain, which will be the same one we have utilized in our earlier labs, [RedForce.com](http://RedForce.com/). Once both the account and domain are established, we will access the IT Cloud Helpdesk via the IT tools tab located at the top of the Spiceworks interface.

From that point, we will explore the ticketing system to gain insights into its functionality and how we can leverage it for managing IT support requests.




1. <p align="center">
   <img src="https://i.imgur.com/ZotM7gQ.png" height="80%" width="80%" alt="Ticketing System 1"/>
   <br />
   <br />
</p>

On the Spiceworks dashboard, we offer a unified interface designed for IT professionals. It presents a straightforward summary of essential metrics, such as new, open, and unassigned tickets. Furthermore, it showcases network inventory, device health, and alerts, providing us with a thorough overview of the IT landscape and current support operations.

2. <p align="center">
   <img src="https://i.imgur.com/0aCJmXV.png" height="80%" width="80%" alt="Ticketing System 2"/>
   <br />
   <br />
</p>

Let's take a look at creating a ticket and the properties involved in the process. Start by selecting the Ticket tab on the left-side panel, then click on the blue "New Ticket" button at the top right.

3. <p align="center">
   <img src="https://i.imgur.com/MkrmMc9.png" height="80%" width="80%" alt="Ticketing System 3"/>
   <br />
   <br />
</p>


Let's analyze the various properties of a ticket:

- **Organization**: This denotes the domain or company that the helpdesk serves, ensuring that tickets are linked to the appropriate organization.
- **Contact**: This refers to the individual reporting the issue. It may be an employee, user, or an external contact seeking assistance.
- **Assignee**: The individual or team designated to resolve the issue. Typically, this is a member of IT support or a specific group responsible for the resolution.
- **Summary**: A concise description of the issue, outlining the current situation. This offers a quick snapshot of the ticket for anyone reviewing it.
- **Priority**: This signifies the urgency of the issue. Depending on the context, priority can vary from low to high, helping to establish expectations regarding when the issue will be addressed.
- **Category**: This categorizes the ticket into a specific group, such as **Email**, **Hardware**, **Network**, **Software**, or other classifications. It aids in organizing tickets by their nature and directs them to the appropriate team for resolution.


4. <p align="center">
   <img src="https://i.imgur.com/i6kipiY.png" height="80%" width="80%" alt="Ticketing System 4"/>
   <br />
   <br />
</p>

Let's create a simulation of a helpdesk environment utilizing Spiceworks' ticketing system. Our goal is to showcase effective ticket management by creating, assigning, prioritizing, and resolving tickets, while accurately documenting each step of the process.

To begin, we need to add a helpdesk technician who will be tasked with managing the tickets. Please follow these steps:

1. Navigate to the **Settings** panel located on the left side.
2. Choose **Employee Administration**.
3. Click on **Add Employee**.

Assign the role of **Tech** to the newly added helpdesk technician to ensure they have restricted access to tickets and settings.

5. <p align="center">
   <img src="https://i.imgur.com/QSaC5Kb.png" height="80%" width="80%" alt="Ticketing System 5"/>
   <br />
   <br />
</p>

s

6. <p align="center">
   <img src="https://i.imgur.com/qi9vn14.png" height="80%" width="80%" alt="Ticketing System 6"/>
   <br />
   <br />
</p>

We will require a valid email address, but setting up the email should be straightforward. After we create an employee, we then choose the option to 'Add employee'. 

7. <p align="center">
   <img src="https://i.imgur.com/2EoYnKs.png" height="80%" width="80%" alt="Ticketing System 7"/>
   <br />
   <br />
</p>

Next, let's generate a sample issue. In this case, a user named Bob is having trouble logging into his computer, **Desktop2**, due to his account being locked. To report this issue, Bob will send an email to our Helpdesk.

Bob should utilize the following email address to submit his request: **help@myownluckystar.on.spiceworks.com**. This email can be located under the **General** tab, linked to the MyOrganization domain.

Upon receiving Bob’s email, we will create a new ticket in the system to record and resolve his issue

8. <p align="center">
   <img src="https://i.imgur.com/3lsmylE.png" height="80%" width="80%" alt="Ticketing System 8"/>
   <br />
   <br />
</p>

In this phase, I will assume the role of Bob and compose an email to the domain's Helpdesk to report the problem. The email will be sent to the Helpdesk address, and we should expect it to arrive in our Spiceworks ticketing system. Upon receipt of the email, a new ticket will be automatically created for us to manage and address.

9. <p align="center">
   <img src="https://i.imgur.com/3Wn8k4c.png" height="80%" width="80%" alt="Ticketing System 9"/>
   <br />
   <br />
</p>

Now that our ticket has been issued, we can accept the ticket and assign it to our helpdesk technician, "Magnus."

10. <p align="center">
    <img src="https://i.imgur.com/L4QQbmc.png" height="80%" width="80%" alt="Ticketing System 10"/>
    <br />
    <br />
</p>


Upon receiving the email, we will click Accept to start working on the ticket. After that, we will assign the ticket to our Helpdesk technician, Magnus. The Priority will be marked as High since the user is unable to log in and cannot perform any tasks. Additionally, we will set a Due Date for the following day to ensure a prompt resolution. For the Category, we will keep it as "Other."

11. <p align="center">
    <img src="https://i.imgur.com/Myrcw9M.png" height="80%" width="80%" alt="Ticketing System 11"/>
    <br />
    <br />
</p>

We can also establish tasks to assist our Helpdesk technician. I have created three tasks for Magnus to help him with the account lockout ticket. Furthermore, we can monitor the time dedicated to this issue by choosing the “+15m” option.


12. <p align="center">
    <img src="https://i.imgur.com/ISuqrtN.png" height="80%" width="80%" alt="Ticketing System 12"/>
    <br />
    <br />
</p>

Our support team will contact Bob as soon as the issue is fixed. Once everything is settled, we can proceed to close the ticket.

13. <p align="center">
    <img src="https://i.imgur.com/u5eVASJ.png" height="80%" width="80%" alt="Ticketing System 13"/>
    <br />
    <br />
</p>

We can review our previous tickets by changing the selection from "Open" to "Closed" in the drop-down menu.


14. <p align="center">
    <img src="https://i.imgur.com/AL7bXzY.png" height="80%" width="80%" alt="Ticketing System 14"/>
    <br />
    <br />
</p>

Spiceworks provides a distinctive feature that allows for remote support to users requiring help. To utilize this feature, navigate to Tools and select Remote Support.

15. <p align="center">
    <img src="https://i.imgur.com/JrjbQlg.png" height="80%" width="80%" alt="Ticketing System 15"/>
    <br />
    <br />
</p>

Next, click on Start Remote Session, and a code will be created. This code must be given to the user to enable them to join the remote session.

16. <p align="center">
    <img src="https://i.imgur.com/B8DCkxA.png" height="80%" width="80%" alt="Ticketing System 16"/>
    <br />
    <br />
</p>

Now, let's access Bob's account on **Desktop2 VM** to participate in the remote session. First, we must connect to the internet as we are using a static IP. Please follow these steps:

1. Navigate to **Devices** → **Network** → **Network Settings** → and then select **NAT**.
2. Open the **Control Panel** → select **View Network Status and Tasks** → and then **Change Adapter Settings**.
3. Right-click on **Ethernet** → choose **Properties**.
4. Double-click on **Internet Protocol Version 4 (TCP/IPv4)**, and then adjust the setting to **Obtain an IP address automatically**.

17. <p align="center">
    <img src="https://i.imgur.com/Fu6DCZz.png" height="80%" width="80%" alt="Ticketing System 17"/>
    <br />
    <br />
</p>

Next, please open the browser you are currently using. In the browser, go to the Zoho URL you have and input the session ID. Click on Agree and Download, then execute the ZA_Connect.exe file to participate in the remote session.



18. <p align="center">
    <img src="https://i.imgur.com/V4cGfeX.png" height="80%" width="80%" alt="Ticketing System 18"/>
    <br />
    <br />
</p>

Now, back in our Spiceworks browser, we have full remote access to Desktop2 VM on Bob’s account.

19. <p align="center">
    <img src="https://i.imgur.com/43zo78H.png" height="80%" width="80%" alt="Ticketing System 19"/>
    <br />
    <br />
</p>

With Remote Support, we have access to numerous tools. A particularly helpful feature is the Chat option located on the left side of the panel, enabling direct communication with the user. The chat box will appear on the right side of the screen.

20. <p align="center">
    <img src="https://i.imgur.com/b33CnUy.png" height="80%" width="80%" alt="Ticketing System 20"/>
    <br />
    <br />
</p>

On our Desktop2 virtual machine, it is evident that the Chat feature is accessible for users to interact with the Helpdesk.

21. <p align="center">
    <img src="https://i.imgur.com/D74ZDVH.png" height="80%" width="80%" alt="Ticketing System 21"/>
    <br />
    <br />
</p>

We can execute various commands for tools, such as launching the command prompt.


22. <p align="center">
    <img src="https://i.imgur.com/MjXqqsv.png" height="80%" width="80%" alt="Ticketing System 22"/>
    <br />
    <br />
</p>

We can additionally access Device Manager.

23. <p align="center">
    <img src="https://i.imgur.com/jFXj0EX.png" height="80%" width="80%" alt="Ticketing System 23"/>
    <br />
    <br />
</p>

To access Admin Mode, please utilize your Administrator credentials. Begin by selecting the session from the left side panel, and then click on Elevate to Admin Mode. For the user, input Administrator@RedForce.com and enter the password.


24. <p align="center">
    <img src="https://i.imgur.com/w1xvjnv.png" height="80%" width="80%" alt="Ticketing System 24"/>
    <br />
    <br />
</p>

With Admin Mode activated, we can now utilize the session tool by sending Alt+Ctrl+Del.

25. <p align="center">
    <img src="https://i.imgur.com/2tiTZVP.png" height="80%" width="80%" alt="Ticketing System 25"/>
    <br />
    <br />
</p>


These are merely a selection of the numerous features that **Spiceworks Remote Support** provides to help Helpdesk teams deliver assistance to users. At this point, we can terminate the remote session on our **Desktop2 VM** and revert the network to the static IP.

With this, we have effectively finished this home lab, acquiring a comprehensive understanding of the functionality of the **Spiceworks Ticketing System** and **Remote Support Tool**.
