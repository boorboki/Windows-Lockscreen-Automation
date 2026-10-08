# Windows-Lockscreen-Automation
This process is designed to deploy company-branded images, create and configure the Windows Task that rotates the image, along with enforcing rotation per the defined cycle. Whether your organization is fully-onsite, remote, or hybrid - this process can be deployed via an RMM solution or GPO.

The configuration consists of: <br>
• Locally stored image library on desired endpoint <br>
• Power-Shell based master script to deploy the process <br>
• Windows PersonalizationCSP registry configuration <br>
• Windows scheduled task <br>
• Local rotation state <br>
• Local logging <br>
