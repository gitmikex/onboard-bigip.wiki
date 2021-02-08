### Explanation of playbooks/roles common to workflows

### manage-secret [role]

We use a role called **manage-secret** to manage all the secrets. The key-values pairs are defined in main.yaml and the values for the sensitive data are defined in secrets.yaml, which is explicitly imported.

**`NOTE: The manage-secret is the first role every playbook calls so that it can consume all the secrets to use in tasks`**

To change the vault password 

`ansible-vault rekey roles/manage-secret/secrets.yaml`

To decrypt 

`ansible-vault decrypt roles/manage-secret/secrets.yaml`

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/manage-secret.png)

### build_provider (BIG-IP) [task] 

Commonly used throughout to build the provider variable from secrets. This fact "{{provider}}" is used to authenticate to the BIGIP across several tasks.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/bigip-provider.png)

**Variables used in the manage-secret role**

These can be found in main.yaml of the role manage-secret. The sensitive items will be in "{{ }}", and these are entered in secrets.yaml and that is encrypted using vault.

* bigip_username - username to login to BIG-IP
* bigiq_pass - password for BIG-IP
* bigip_port - BIG-IP port (443)
* validate_certs - Do you want to validate certs (no if using self signed cert)

* ipam_hostname - IPAM host/IP
* ipam_username - IPAM username
* ipam_password - IPAM password

* bigiq - BIG-IQ hostname
* bigiq_user - BIG-IQ user
* bigip_password - BIG-IQ password
* lic_pool - This is the name of the license pool on BIG-IQ 

* tower_username - Ansible tower username
* tower_password - Ansible tower password


* VRA_username - vRA username
* VRA_tenant - vRA tenant being used
* VRA_password - vRA password

* catalog_map - This is used for blueprint ID, this is a dictionary with keys as versions and values as the ID's for the corresponding VRA blueprint

* type_filter_map - This is used for type_filter, this is a dictionary with keys as versions and values as the type_filter's for the corresponding VRA blueprint


* business_group_id - This is the business_group_id for vRA
* requestedFor - this field is the requestedFor field from vRA (typically username@tenant)

### build_provider (ipam/nios) [task] 

Commonly used throughout to build the provider variable from secrets. This fact "{{nios_provider}}" is used to authenticate to the IPAM across several tasks.


![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/nios-provider.png)


### Detailed explanation of playbooks/roles for each workflows


* [Workflow1](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow1)
* [Workflow2](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow2)
* [Workflow3](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow3)
* [Workflow4](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow4)