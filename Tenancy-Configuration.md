**Overview**

This document outlines key definitions, terms, common use cases and steps to prepare your tenancy for a Code Innovate event leveraging an Oracle Management Cloud use case. 

**Contacts**
- jacob.harless@oracle.com - 1-703-364-1708 – [Zoom URL](https://oracle.zoom.us/my/jacob.harless?pwd=SFJGZWhyS2hONHZqRlVrVmVtaXgzdz09)
- tyler.mast@oracle.com - 1-703-364-1725 – [Zoom URL](https://oracle.zoom.us/j/7761153781?pwd=WDNETG9Ya3pwWVROUnA0cEozNzNDUT09)
- shawn.cartwright@oracle.com - 1-703-364-4237 – [Zoom URL](http://oracle.zoom.us/my/shawn.cartwright)  Password: 012095

**Pre-Code Innovate Coaching sessions:**

Before the Code Innovate, Oracle Contacts will work with you to get everything properly configured. The steps below serve as a reference.

For an optimal Code Innovate experience we recommend you identify at least 2 systems to monitor before the event. Configure OMC and collect data on those systems for a period of 1-2 weeks.

| System Name | Status (Completed, In Progress, Not Started |
|---|---|
|  | 	|
|  | 	|
|  | 	|

**Key Definitions**

- O**racle Management Cloud:**  Is a suite of next-generation integrated monitoring, management, and analytics cloud services that leverage machine learning and big data techniques against operational data from all parts of the application stack.
- **Oracle Enterprise Manager:**  Is Oracle’s on-premises management platform, providing a single pane of glass for managing all of a customer's Oracle deployments, whether in their data centers or in the Oracle Cloud

**Common Use Cases (can demo beforehand)**
- **OMC for EBS/PSFT:** Full stack monitoring from Application Performance and User Experience down to Database and Host.
- **OMC Log Analytics:** Quickly sift through millions of logs with an analytical tool to speed up error resolution.
- **OMC for Exadata:** Fleet wide view of database resource consumption on the Exadata platform. Monitor which Exadata’s are both under and over utilized and forecast resource usage for proactive monitoring.
- **Enterprise Manager Reporting:** Create intuitive reports with Enterprise Manger to be used by both technical and business purposes.
- **Application Monitoring:** Use out of the box tooling to provide insight into Java, .NET, Ruby, Node.js application servers that are connected to a database; track transactions from user sessions down to the SQL queries resulting from them; and view system/app server/database logs in conjunction to drill down into the root cause of issues.

**OMC Requirements Summary**

- [Spinning up OMC:](https://docs.oracle.com/en/cloud/paas/management-cloud/omcgs/access-oracle-management-cloud.html#GUID-0B6FDEB5-621A-4E08-A97C-F395638968D9)
  - Use the root user to create the tenancy and follow the steps below.
- Adding users to OMC
  - In the Oracle Cloud Infrastructure Console, click the Navigation Menu icon, scroll down the navigation menu, and under Governance and Administration, click Identity > Federation.
  - Click your Oracle Identity Cloud Service federation. For most tenancies, the federation is named OracleIdentityCloudService and the same will be used in this section. 
  - Under resources, press ‘Groups’ and then press ‘Create IDCS Group’. Give it the name OMC Admin. And the users you want to be admins to the group(we recommend all Code Innovate users should be in this group). Then press ‘Create’
  - Click into the Group and press ‘Manage Roles’
  - Under the Service OMC External, select the options button and press ‘manage instance access’. Add the ‘OMC Administrator’ Role. Press ‘Update Instance Settings’ and then ‘Apply Role Settings’
  - Optionally you can create another group called ‘OMC user’ and add additional users to that group following the same steps.
  - [Description of Roles](https://docs.oracle.com/en/cloud/paas/management-cloud/ebsms/oracle-management-cloud-roles-and-users.html)
  - Add user groups to OMC Admin and User Application Roles in IDCS
- Identify workloads you want to monitor with OMC for the Code Innovate
  - From the list of common use cases above, identify what workloads you want to monitor with OMC. 
  - To make things easier, OMCs integration with OEM provides automated discovery of EM targets. Choosing these targets will speed up the process of setting up monitoring before the Code Innovate.
    - [Pre-Reqs for installing a data collector agent on OEM](https://docs.oracle.com/en/cloud/paas/management-cloud/emaig/prerequisites-installing-data-collector.html)
  - Identify any additional workloads that you want to monitor from this list of [OMC supported entities](https://docs.oracle.com/en/cloud/paas/management-cloud/monmr/list-supported-entities.html)
- Networking Requirements
  - Agent installed on servers must be able to communicate on port 443 with OMC over an outbound connection. Enterprise customers typically use a “gateway agent” to avoid creating firewall rules for every server in scope.
  
![Architecture link](https://github.com/chipbaber/virtualCodeInnovate/blob/master/img/arch.png)

  - [OMC Agent Generic Pre-Reqs](https://docs.oracle.com/en/cloud/paas/management-cloud/emaig/generic-prerequisites-deploying-oracle-management-cloud-agents.html)
- Monitoring Users – Gathering Credentials
  - For the workloads you have identified, you will need User Credentials to set up the monitoring services. [Here](https://docs.oracle.com/en/cloud/paas/management-cloud/moncs/prerequisites-and-monitoring-credentials.html) are examples.
  - Oracle Database: Will need to [create a monitoring user](ttps://docs.oracle.com/en/cloud/paas/management-cloud/moncs/discover-oracle-db-systems.html)
    - Privileges must be granted by a SYSDBA user
  - WLS: [User with a 'Monitor' role for monitoring Web Logic Servers](https://docs.oracle.com/en/cloud/paas/management-cloud/moncs/add-oracle-weblogic-server.html)
  - EBS: [need a database monitoring user and an owner of the application tier](https://docs.oracle.com/en/cloud/paas/management-cloud/ebsms/perform-prerequisite-tasks.html#GUID-4D33C705-8083-4DB2-BD55-FF5354E9C48F)
  - PSFT: Will need a database monitoring user and a Peoplesoft admin User. There are also [steps](https://docs.oracle.com/en/cloud/paas/management-cloud/omcps/getting-started-oracle-management-cloud-peoplesoft.html#GUID-EAA5FE11-6ECC-486E-BF9A-C2C0589AC435) for changing People Soft settings.
  - Integration with OEM: [Database user created in OMR repository with SYSDBA role](https://docs.oracle.com/en/cloud/paas/management-cloud/emaig/prerequisites-installing-data-collector.html
).

**EM Requirements:**
- Ensure teams have access to EM and the OMR repo that are monitoring the workloads we want to create reports and customizations for.
- If targets have not been added to EM, teams will need to go through process to add targets to EM prior to code innovate.
