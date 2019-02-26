Welcome to the D365PSA-PMAccessRights wiki!

This repository has the plugin code to provide access to D365 PSA's Project Managers.
Project Manager is a separate field in D365 PSA as opposed to the Owner field. And Security Roles provide privileges based on the Owner of the record.
Out-of-the-box, PSA provides Parent Business Unit level access to Projects, means that Manager A has access to Manager B's Projects too.

Most firms don't want this. To overcome this, I've written a plugin that will Share the project with considerable rights with the Project Manager of the Project whenever it is changed/existing.


I've also provided Summary of the situation this my blog post: **[D365 PSA: Restrict Project access only to their Project Managers](https://d365demystified.com/2019/02/26/d365-psa-restrict-project-access-only-to-their-project-managers/)******