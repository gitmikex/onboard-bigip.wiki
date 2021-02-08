## Basic Setup

Some basic setup needs to be done in ansible tower before it can run the playbooks successfully.

Create an inventory (in our case we call it 'virtualDataCenter')
![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-inventory.png)

* _Create a credential of Source Control type and enter your private key. Ansible tower will automatically encrypt it and make it invisible to GUI users but it can be used from now on. The public key needs to be added to the repository. _

* _Create another credential of type vault, and use the password that will be used for encrypting using vault. The default is 'admin'_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-credential.png)

* _Create a project of type GIT, use the SCM credential created previously and point the SCM url to the onboard-bigip.git repository. _

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-proj.png)

## Workflow 1 - onborading workflow

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-workflow1.png)

* _Create the following Templates, with vault credentials, place it in the project you created and the inventory and use the corresponding playbook as indicated. Example shown below._

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-buildSOTF5Tenant.png)

* buildSOTF5Tenant - buildSOTF5Tenant.yaml
* pushSOTF5Tenant - pushSOTF5Tenant.yaml
* onboard-HA-pair - onboardHAPair.yaml
* build-Infra - buildInfra.yaml

Create an on-boarding workflow template and stitch the previously created templates in order.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-create-workflow-template.png)

The flow will ultimately look like the following after the previous step.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-onboardingworkflow.png)

Create a survey on the on-boarding workflow template created previously with 3 text variables, bigip1_hostname, bigip2_hostname, version.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-workflow-survey-1.png) 


![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-workflow-template-survey2.png)

## Workflow 2 - app workflow

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-workflow2.png)

Create the following Templates, with vault credentials, place it in the project you created and the inventory and use the corresponding playbook as indicated.

* buildApp - appBuilds.yaml
* mapAppFQDNs - mapAppFQDNs.yaml

Create an app workflow template and stitch the previously created templates in order.The flow will ultimately look like the following after the previous step.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-app_workflow.png)

Add the same survey to this workflow template as we did for the first workflow. i.e. with variables bigip1_hostname, bigip2_hostname, version.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-app-workflow-survey.png)


## Workflow 3 - upgrade workflow
![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-workflow3.png)

Create the following Templates, with vault credentials, place it in the project you created and the inventory and use the corresponding playbook as indicated.

* onboarding_workflow - this is the workflow template created for workflow 1 (we will reuse this)
* prepUpgradeEnv - prepUpgradeEnv.yaml
* checkAS3URI - checkAS3URI.yaml
* checkErrors - This is just an approval node ( in case if there is an error, it gives control to the user)
* buildApp - appBuilds.yaml
* testAppsNew - testAppsNew.yaml
* testAppsCurrent - testAppsCurrent.yaml
* compareAppStatus - compareAppStatus.yaml
* mapAppFQDNs - mapAppFQDNs.yaml

Create an upgrade workflow template and stitch the previously created templates in order.The flow will ultimately look like the following after the previous step.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow.png)

Create a survey with variables bigip1_hostname, bigip2_hostname, current_version and version. Please note that for this workflow, the 'current_version' is the version that the BIG-IP's are on and 'version' is the version that they want to go to.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow-survey.png) 

Finally, for this workflow we also have to add an extra-variable of 'Upgrade" set to True as shown in the diagram below.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow-extra-variables.png)

## Workflow 4 - update RPM

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-workflow4.png)

For this workflow we need only one template with the playbook updateAS3RPM.yaml . No workflow template is required. There needs to be a survey with the same variables as workflow 1 or 2, i.e. bigip1_hostname, bigip2_hostname and version.
