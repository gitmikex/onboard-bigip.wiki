Workflow 1 uses 4 playbooks 

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-onboardingworkflow.png)


* **buildSOTF5Tenant.yaml**
* **pushSOTF5Tenant.yaml**
* **onboardHAPair.yaml**
* **buildInfra.yaml**



**buildSOTF5Tenant.yaml**

This role is responsible for the following

* _Get all the IPs necessary to build the HA pair, i.e. mgmt IPs, self IPs, float IP. For this , it talks to the IPAM and gets the next available IP._

* _Talk to the tower API and create a group called `{{bigip1_hostname}}_{{bigip2_hostname}}_{{ version }}`. Then talk to the tower API again and add the BIG-IP1 and BIG-IP2 host in that group._

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildSOTF5Tenant/buildSOTF5Tenant.png)

**pushSOTF5Tenant.yaml**

This role is responsible for the following

* _Gather the different IPs shared by the previous playbook. Populate a template using these values_

* _Push this populated template to the infra-repo for future use_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/pushSOTF5Tenant/pushSOTF5Tenant.png)

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/pushSOTF5Tenant/PustSOTF5Tenant-template.png)

**onboardHAPair.yaml**

This role is responsible for the following

* _Login to the vRA and do basic auth to get a token. This token is used in the tasks from now on for authentication. _

* _Initiate a deployment to the vRA. It needs to pass certain variables in a specific format. The vRA API details are here._

* _There are two variables which are different per blue print. The catalog_item_id and the type_filter. There is a map in manage-secret role which determines which one to use based on the version. The onboardHAPair role just references that map. For example 
`catalog_item_id: "{{ catalog_map.v15 }}"`

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/onboardHAPair/onboardHAPair.png)

**buildInfra.yaml**

This role is responsible for the following

* _Obtain the data required for creating the HA pair from the infrastructure repository_

* _Upload and install the DO and AS3 RPMs_

* _Populate the values into a pre existing template and create the body for declarative onboarding_

* _Post the body to the API of DO to create a HA pair in a sync group_


![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildInfra/buildInfra.png)

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildInfra/buildInfra-do.png)