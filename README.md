# osTicket---Post-Configuration-Setup

This tutorial demonstrates the post configuration setup of the osTicket system .



We have successfully configured osTicket from scratch. Now we will do some system administration and work on some post installation setup. First we will configure new roles within the help desk. In order to do so go to Admin panel-> Agents-> Roles. We will create a Supreme Admin. Click on "Add new role" then enter the name of the new role. You can also modify any specific roles permissions. In this case since we are creating a Supreme Admin they will be given all permissions. Keep in mind roles are used to determine an agents permissions so not all agents will have unlimited access. If you followed the steps correctly your screen should like something like this. As you can see we have successfully created the "Supreme Admin" role.

<img width="1048" height="463" alt="image" src="https://github.com/user-attachments/assets/b89be3ac-3685-4e3f-a534-f54caa702d98" />








Select the "Departments" button in the agents tab. Here we will be able to create a new department. Each Agent is assigned to a specific department depending on their assigned role within the helpdesk. In this case we will be creating the "System Administrators" department, this is where the Supreme Admins will be designated. Other specific settings such as SLAs, managers and other email settings can be set up in the departments tab. 



<img width="1053" height="854" alt="image" src="https://github.com/user-attachments/assets/3d8a084e-26a9-43ba-8a71-e9ffe810da40" />

After configuring a new department we will set up a new team. Teams allow you to pull agents from different departments you can have an A team that has top technicians from specific departments. For example you can create a help topic that correlates with a product you produce, and assign it to a team of agents that specialize in that particular product. To set up a team go to Agents->Teams. A Level I support team has been created by default, in this example we will create a Level II Support Team. 



<img width="1051" height="745" alt="image" src="https://github.com/user-attachments/assets/74ff30d0-93e6-4dfb-8cbf-cdb7c48ecd1b" />


Now that we have set up a new team we will create a new setting that will allow anyone to create tickets. Admin Panel->Settings->User Settings.


<img width="1014" height="706" alt="image" src="https://github.com/user-attachments/assets/ba38a5cc-fc82-444b-b388-f780c180455a" />




It is now time to create Agents. Agents are the employees of the helpdesk that actually work on solving tickets. Agents are assigned primary departments and given a primary role for tickets sent to their department. Agents can be given access to other departments other than their own, they can also have different roles depending on which department they are in. Permissions, Access, & Teams are be assigned in the Agents tab. 



<img width="981" height="939" alt="image" src="https://github.com/user-attachments/assets/d82a43e8-95ed-45dc-99e6-da66695e523e" />





After creating some agents we will create users. Users are customers that create tickets when they are having issues. A user is identified with their E-mail address. To create a user follow this path Agent Panel->Users->User Directory->Add new. 



<img width="1029" height="432" alt="image" src="https://github.com/user-attachments/assets/49276a28-42f1-481b-b328-ea7bb3486bd1" />





SLAs Plans provide a length of time in which the help desk is expected to take in order to solve a specific ticket. SLA Plans are created by going to Admin Panel->Manage->SLA Plans. Each SLA has a schedule and within that schedule there is a grace period. In this example SEV-A has a 24/7 and a one hour grace period. 



<img width="1000" height="695" alt="image" src="https://github.com/user-attachments/assets/91a56f64-d8e0-45a4-ab6a-8af45f92d72b" />




Help topics help users categorize their tickets. In the example below we have made a help topic for "Business Critical Outage" this can be if customers cannot access mobile banking. 


<img width="999" height="665" alt="image" src="https://github.com/user-attachments/assets/3760bc79-b81a-4db4-bce7-2987d3ff1b2b" />
