Workflow 3 uses the following playbooks on top of workflow1 being reused

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow.png)

* **onboarding workflow [(workflow 1 reused)](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow1)**
* **prepUpgradeEnv.yaml**
*  **checkAS3URI.yaml**
*  **appBuilds.yaml [(workflow 2 reused)](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow2)**
*  **testAppsNew.yaml**
*  **testAppsCurrent.yaml**
*  **compareAppStatus.yaml**
*  **mapAppFQDNs.yaml**

The onboarding workflow and the appBuilds are re-used from the first two workflows and are exactly the same


***

* **prepUpgradeEnv.yaml**

This role is responsible for the following

* _Cleanup the temp directories to prepare for use._
* _Share the 'upgrade' variable upstream (set to true indicating that this is the upgrade workflow - this will be used later in mapping of the FQDNs appropriately)_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-prep-env.png)

*  **checkAS3URI.yaml**

This role is responsible for the following

* _Check whether the AS3 API is available for taking requests - this is just a safety measure_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-checkAS3URI.png)

*  **testAppsNew.yaml** and   **testAppsCurrent.yaml**

Theses role is responsible for the following (for new BIG-IP HA pair, and Existing HA pair )

* _Obtain the availability status of the pools of the new apps and the current apps in variable format_
* _Pass these values upstream for comparison_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-testApps.png)

*  **compareAppStatus.yaml**

This role is responsible for the following


* _Compare the availability status of the new and old pools (these values are passed from the previous play)_
* _If they are the same set the variable 'test_success' to true_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-compare-status.png)

*  **mapAppFQDNs.yaml**

This role is responsible for the following

* _Obtain the new(alternate) VIP IP addresses for the apps_
* _Talk to the IPAM API and map the new IP to the FQDN (if 'upgrade' and 'test_success' are true). This process will be repeated for each app._
* _Talk to the IPAM API and un-map the old IP to the FQDN (if 'upgrade' and 'test_success' are true). This process will be repeated for each app._

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-map-fqdns.png)

