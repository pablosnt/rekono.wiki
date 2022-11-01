**Rekono** combines other hacking tools and its results to execute complete pentesting processes against a target in an automated way. The findings obtained during the executions will be sent to the user via email or Telegram notifications and also can be imported in [Defect-Dojo](https://github.com/DefectDojo/django-DefectDojo) if an advanced vulnerability management is needed. Moreover, Rekono includes a Telegram bot that can be used to perform executions easily from anywhere and using any device.


## Features

- Combine hacking tools to create pentesting `processes`
- Execute pentesting `processes`
- Execute pentesting `tools`
- Review `findings` and receive them via `email` or `Telegram` notifications
- Use `Defect-Dojo` integration to import the findings detected by Rekono
- Execute `tools` and `processes` from `Telegram Bot`
- `Wordlists` management


## Why Rekono?

Do you ever think about the steps that you follow when you start pentesting? Probably you start performing some OSINT tasks to gather public information about the target. Then, maybe you run hosts discovery and ports enumeration tools. When you know what the target exposes, you can execute more specific tools for each service, to get more information and maybe, some vulnerabilities. And finally, if you find the needed information, you will look for a public exploit to get you into the target machine. I know, I know, this is an utopic scenario, and in the most cases the vulnerabilities are found due to the pentester skills and not by scanning tools. But before using your skills, how many time do you spend trying to get as information as possible with hacking tools? Probably, too much.

Why not automate this process and focus on find vulnerabilities using your skills and the information that Rekono sends you?

> The `Rekono` name comes from the Esperanto language where it means _recon_.


## How does Rekono work?

The main Rekono feature is the execution of external hacking tools, and it can be performed in two different ways: including them in pentesting processes or independently. Pentesting processes are groups of different tools and configurations that will be executed together automatically. For example, in the picture above, you can see one default process that includes all the supported tools in Rekono:

<img width="1241" alt="1-all-tools-process" src="https://user-images.githubusercontent.com/69458381/199279135-278a409b-2472-46f4-9902-2954491ecb4f.png">

The pentesting processes can be created dynamically, by including only the hacking tools that the auditor needs for his purposes. This is possible because the dependencies between the different tool executions are established based on the inputs and the potential results for each one. For example, given a process that includes Nmap, SSH audit, CMSeeK and Metasploit, the executions will be launched in that order:

* **Nmap**: this execution will find hosts, ports and services exposed by the target.
* **SSH audit**: this execution will be executed on SSH services found by Nmap to identify vulnerabilities.
* **CMSeek**: this execution will be executed on HTTP services found by Nmap to identify CMS technologies and vulnerabilities.
* **Metasploit**: this execution will process all the CVE found by SSH audit and CMSeeK to look for known public exploits.

In this case, SSH audit and CMSeeK can be executed at the same time because there are no dependencies between them.
Rekono uses an element called project to organize the different resources involved in the pentesting exercises: targets, executions, findings and auditors. As the projects group all the pentesting information, they are very useful to create specific metrics and to restrict the access to the resources. In the next picture, you can see the details for the project Demo:

<img width="1246" alt="2-demo-project" src="https://user-images.githubusercontent.com/69458381/199279583-2eda2720-61d3-4ead-8dd6-c3b3fc17528d.png">

Within one project, it’s possible to create all the targets included in the pentesting scope. They can be domain names, host address, network address or IP ranges:

<img width="1423" alt="3-targets" src="https://user-images.githubusercontent.com/69458381/199279761-417ab6de-4acd-4296-840a-5b199dfbb969.png">

Moreover, it’s possible to add more context information about the target, like known open ports, known technologies or known vulnerabilities. This information may be needed to execute some tools outside of pentesting processes. For example, Metasploit looks for known public exploits but it needs a CVE to perform the search, if it’s executed within a pentesting process the CVEs can be obtained from the previous executions, but if it’s executed alone, a known vulnerability is needed. In the following image you can see an example of this information:

<img width="1215" alt="4-targets-context" src="https://user-images.githubusercontent.com/69458381/199279911-0b6b7050-0adc-42a9-8edf-fb2e61989302.png">

After the target definition, it’s possible to execute processes or tools against them, by the creation of tasks following the next form:

<img width="693" alt="5-task-form" src="https://user-images.githubusercontent.com/69458381/199279980-9bf1deda-f386-465a-bc9c-6db5a0d8398b.png">

As you can see, the task intensity can be configured. In the case of the pentesting processes, only the tools that support an equal or lower intensity than the configured one will be executed. Moreover, the tasks can be created with time configuration, so that they can be executed on a specific date, after a specific time or periodically. The last one is a very interesting feature, because it allows the automatic check of different targets, so the users will note if new vulnerabilities appear for those targets:

<img width="692" alt="6-scheduled-task" src="https://user-images.githubusercontent.com/69458381/199280306-cb95aa42-042e-4e31-bf89-e389761fb52a.png">

<img width="692" alt="repeated-task" src="https://user-images.githubusercontent.com/69458381/199280362-67e767a8-5bd5-4867-9426-4ffe10550ebe.png">

After requesting the execution, Rekono will redirect the user to the task page where it’s possible to review the execution progress and its results. In the next picture, we can see an Nmap execution:

<img width="1240" alt="tool-task-findings" src="https://user-images.githubusercontent.com/69458381/199280510-b1f08012-e8e6-4468-b91e-3d54dbe4d1df.png">

In the case of the process executions, it’s possible to review the pending tool executions and the findings for each one. In the following example, there are some executions already completed and two Dirsearch executions still running:

<img width="1230" alt="process-task-findings" src="https://user-images.githubusercontent.com/69458381/199280600-f766a9e8-a42f-4e47-b65f-6ee435bee7fb.png">

Moreover, if the auditor needs to review the original tool output, it’s possible by clicking on the Output tab. In the next picture, the original Nmap output is shown:

<img width="1234" alt="process-task-output" src="https://user-images.githubusercontent.com/69458381/199281106-baafd1b9-fd41-4c10-8388-6ce08d2c7d89.png">

At project level, it’s possible to review the execution history in the tasks page. As you can see, this includes the target, executed tool or project, status, auditor who requests the execution and the execution date:

<img width="1235" alt="tasks" src="https://user-images.githubusercontent.com/69458381/199281244-7c103ca0-9e3a-4664-b563-f49dfc3360b5.png">

Finally, the findings identified during the execution of pentesting tasks against the targets, can be reviewed directly in the platform at project level:

![8-findings](https://user-images.githubusercontent.com/69458381/199281335-bf2c8935-982e-4df6-b539-42c8d9fa57ed.png)

This page displays all the findings information by target and includes multiple filtering options. At first, this page only displays hosts and findings without relations with other findings, like OSINT data. Then, the user can select one finding and the page will show the related findings. For example, if the user clicks on one host, the page will show the ports exposed by this host; then, if the user selects one port, the page will show the technologies and vulnerabilities found in that port. Moreover, when the user clicks on one finding, the details of these findings are shown in the bottom, for example, when is the finding detected, by what tool and other specific finding details.


## Supported tools

The supported tools by Rekono can be reviewed in the Tools page, where the user can review the configurations and intensities supported by each tool, and the details about the required input parameters for its execution and its potential results. Moreover, as in the processes page, the user can order tool executions from the tool page:

<img width="1238" alt="Captura de Pantalla 2022-09-29 a las 11 30 03" src="https://user-images.githubusercontent.com/69458381/199281544-ad91ee0d-f107-45aa-846a-dddb4f92eb31.png">

Nowadays, Rekono supports the following 17 hacking tools:

|Tool|Stage|Description|
|----|-----|-----------|
|[theHarvester](https://github.com/laramies/theHarvester)|OSINT|Get OSINT information like subdomains or emails|
|[EmailHarvester](https://github.com/maldevel/EmailHarvester)|OSINT|Get emails from public sources|
|[EmailFinder](https://github.com/Josue87/EmailFinder)|OSINT|Get emails from public sources|
|[Nmap](https://nmap.org/)|Host discovery and port enumeration|Get up hosts, open ports and details about running services|
|[Sslscan](https://github.com/rbsec/sslscan)|Service analysis|Analysis of vulnerabilities in TLS configuration|
|[SSLyze](https://nabla-c0d3.github.io/sslyze/documentation/)|Service analysis|Analysis of vulnerabilities in TLS configuration|
|[SSH Audit](https://github.com/jtesta/ssh-audit)|SSH service analysis|Analysis of vulnerabilities in SSH services|
|[SMBMap](https://github.com/ShawnDEvans/smbmap)|SMB service analysis|Enumeration of SMB shares|
|[Dirsearch](https://github.com/maurosoria/dirsearch)|HTTP service analysis|Enumeration of endpoints in web services|
|[GitLeaks](https://github.com/zricethezav/gitleaks) & [GitDumper](https://github.com/internetwache/GitTools/tree/master/Dumper)|HTTP service analysis|Get code from exposed Git repositories and then find hardcoded credentials in the source code|
|[Log4j Scanner](https://github.com/cisagov/log4j-scanner)|HTTP service analysis|Check if a web service is vulnerable to Log4Shell|
|[CMSeeK](https://github.com/Tuhinshubhra/CMSeeK/)|HTTP service analysis|Get information about the CMS used by a web service|
|[OWASP JoomScan](https://github.com/OWASP/joomscan)|HTTP service analysis|Analysis of web services that use Joomla as CMS|
|[OWASP ZAP](https://www.zaproxy.org/)|HTTP service analysis|Analysis of vulnerabilities in web services|
|[Nikto](https://github.com/sullo/nikto)|HTTP service analysis|Analysis of vulnerabilities in web services|
|[SearchSploit](https://www.exploit-db.com/searchsploit)|Exploitation|Look for public exploits|
|[Metasploit](https://www.metasploit.com/)|Exploitation|Look for public exploits|


## Telegram Bot

Rekono platform includes three clients: web application, command line interface (CLI) and Telegram bot. The Rekono bot makes the pentesting process easy, making the platform available for all users from all devices, including the operations from the target’s creation to the findings revision.

At first, the auditor can create a target using the `/newtarget` command:

<img width="372" alt="9-bot-newtarget" src="https://user-images.githubusercontent.com/69458381/199281912-d7cb7e06-5425-49b0-babe-8427f5809450.png">

Then it’s possible to request the execution of tools or processes against this target using the `/tool` or `/process` commands as shown in the following screenshots:

![Captura de Pantalla 2022-09-29 a las 13 01 46](https://user-images.githubusercontent.com/69458381/199282015-f1b41f8e-0840-464c-ad18-a3908832065f.png)

![Captura de Pantalla 2022-09-29 a las 13 01 34](https://user-images.githubusercontent.com/69458381/199282075-485cc25d-5977-4b00-be7c-3064d10e962a.png)

As you can see, the bot asks the user for the execution details: target, tool or process depending on the command, configuration to apply if it’s a tool execution, wordlist to apply if it’s needed by some tool and the execution intensity. Then the bot asks the user to confirm the task execution, and finally it creates the task.

After the executions, if the user has enabled the Telegram notifications, he will receive the findings details directly in the Telegram chat. In the next picture, you can see the results of an Nmap execution:

![Captura de Pantalla 2022-09-29 a las 13 02 18](https://user-images.githubusercontent.com/69458381/199282220-c870689f-aa6c-42f9-9b5a-b0ec42207f13.png)

Of course, the Rekono bot is protected by authentication, based on a one-time token that should be used to link Telegram chats with Rekono users.


## User notifications

Rekono supports different notification preferences, based on the content and the platform used to receive the notifications. At first, it’s possible to configure what execution results the user wants to receive: all the results of his projects or only his own executions. Then, it’s possible to configure the email notifications or Telegram notifications (already seen in the Telegram bot section). In the next picture, you can see the configuration options:

<img width="839" alt="Captura de Pantalla 2022-09-29 a las 13 13 44" src="https://user-images.githubusercontent.com/69458381/199282377-5b9f3051-c262-4d65-ac14-0984416b019c.png">

In the following pictures, you can see an example of user notification via email:

![Captura de Pantalla 2022-09-29 a las 13 17 54](https://user-images.githubusercontent.com/69458381/199282429-321084e1-2083-4f1d-9129-78d39b24fb17.png)

Rekono supports three different user roles: administrators, auditors and readers. The user notifications can be very useful for all of them due to different reasons:

* Administrators are often people with responsibilities in the pentesting exercises, so that they could be interested in being up to date about the work progress.
* Auditors need user notifications to know the latest findings of their automatic analysis, so that they can use this information during their manual testing.
* Readers are often people in charge of follow up vulnerabilities or the target system responsible, so they should be informed about the security situation.


## Defect-Dojo integration

The findings obtained after task executions are processed automatically by Rekono: CVE information is completed using the NVD NIST API, user notifications are sent and findings are imported in Defect-Dojo when the integration is enabled for these Rekono projects. Defect-Dojo is a vulnerability management platform where:

* The findings can be stored to keep traceability of the security situation of the products
* The findings can be reported to the product responsible
* Tickets in bug trackers like JIRA can be created from the findings
* The security risk related to the findings can be treated in a proper way
   
For example, in the next picture you can see the summary information for one Defect-Dojo product:

<img width="1250" alt="dd-product" src="https://user-images.githubusercontent.com/69458381/199282847-be45835b-6977-4ce9-92bd-ce7074c91e67.png">

The findings can be reviewed directly in the Rekono platform, but it is an automation tool, it isn’t a vulnerability management tool, and sometimes a more advanced vulnerability management is needed. So, Rekono includes an integration with Defect-Dojo in an automated way at project level. Defect-Dojo integration is highly customizable, allowing the user to decide how the findings should be imported in the platform and creating the Defect-Dojo products and engagements when needed. In the next picture, the Defect-Dojo integration form can be seen:

<img width="688" alt="dd-form" src="https://user-images.githubusercontent.com/69458381/199282920-4e4ab044-20f4-4cd3-9f37-a6f528d42a70.png">

The most comfortable way of working is enabling the automatic creation of products and engagements, to let Rekono deal with all Defect-Dojo elements. Remember that the findings only will be imported when the synchronization is enabled at project level. Rekono always imports the original tool outputs in Defect-Dojo when it’s supported, so the original tool tests will appear in Defect-Dojo. In the following image are two Nmap tests imported in Defect-Dojo from Rekono integration:

<img width="1237" alt="dd-tests" src="https://user-images.githubusercontent.com/69458381/199283035-7255f5f8-35e9-469a-b258-8a8644079919.png">


## Wordlists

As the name says, wordlists are lists of words that can be used during pentesting processes to perform enumeration or brute force tasks. Rekono can execute tools that may need wordlists to work correctly, for example, Dirsearch, to find exposed endpoints in web services. For that reason, Rekono also includes wordlist management features directly in the platform, so users can create their own wordlists and upload them to Rekono. All the pentesting resources in Rekono, including wordlists, are shared between all users, so everyone can access the most useful wordlists. By default, Rekono supports some Kali Linux wordlists, shown in the next picture:

<img width="1240" alt="Captura de Pantalla 2022-09-29 a las 13 29 04" src="https://user-images.githubusercontent.com/69458381/199283333-c8475472-9f9c-4695-bd0c-b645d243194d.png">


> Some of this content has been published by [PenTest Magazine at October 2022](https://pentestmag.com/product/pentest-open-source-pentesting-toolkit/)