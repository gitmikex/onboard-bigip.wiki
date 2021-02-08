Workflow 2 uses 2 playbooks

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-app_workflow.png)


* **appBuilds.yaml**
* **mapAppFQDNs.yaml**




***



* **appBuilds.yaml**

This play is responsible for the following

* _Determine the active host_
* _From the app-repo, obtain the truths about an application and use it to build an as3 declaration._
* _To achieve this, it builds the app components for each app first. Then it loops each app inside of the template to create the AS3 declaration for that tenant. Then AS3 API is invoked with the body consisting of a declaration for the tenant.  This same process is repeated for all tenants_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow2/appbuilds.png)

* **mapAppFQDNs.yaml**

This play is responsible for the following

* _Talk to the App repository and get the current IP of the Production VIP_
* _Make REST calls to the IPAM API and map the Application FQDNs to the corresponding production VIP_
* _All the tasks in this play run based on the 'upgrade' variable, only the first task runs in this workflow, which expects the 'upgrade' variable to not exist._


![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow2/app-workflow-map-fqdns.png)