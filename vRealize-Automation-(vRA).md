<sub>* vRealize Automation version ​​7.6.0.850</sub><br>
<sub>* The following assumes you have a working vRA environment, appropriate credentials/permissions, and necessary prerequisites. We are starting at the point of building a blueprint.</sub>



# vRA Blueprints
In our case this serves as the template to build two BIG-IP virtual machines which will be used to create an HA BIG-IP pair.
We built two (almost) identical blueprints. One blueprint for BIG-IP v15 and the other for BIG-IP version v16.

* In vRA navigate to Design > Blueprints > New
* A window with 3 tabs will appear
  * General - give the Blueprint a name. In our case we used BIGIPHAPair_v15 and BIGIPHAPair_v16.
    * ![BlueprintName](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/blueprintName.png)
  * We left everything else default
* Select 'Machine Types' in the left hand column and then drag and drop two 'vSphere (vCenter) Machine' to the canvas
  * ![Canvas](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/canvas.png)
* Select one of the two vSphere machine on the canvas and configuration options will appear with 8 different tabs: General, Build Information, Machine Resources, Storage, Network, Security, Properties, Profiles
  * General
    * Provide a name (ie F5_appliance1 or F5_appliance2)
    * Provide maximum instance, in our case the max instance was 1.
    * ![appliance](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/generalTabMachine.png)
  * Build Information
    * We used Server > Create > ImportOvfWorkflow to create our BIG-IPs, the OVA was modified to request Mgmt IP, Gateway, Root & Admin passwords.
      * [see F5 documentation for modifying OVA](https://clouddocs.f5.com/cloud/public/v1/vmware/vmware_setup.html#ova-properties-file-for-setting-management-ip-address-and-default-passwords)
    * We set up a file server(Nginx) in this environment to provide the URL for this step to host the OVA
    * ![buildInfo](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/buildInfoMachine.png)
  * Machine Resources - set desired CPU, Memory, and Storage settings for your VEs
    * ![machineResources](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/machineResourcesMachine.png)
  * Storage - we left default
  * Network - here is where you add NICs and match them to the vlan defined in vSphere
    * Add four network Nics, 0 through 3
    * ![NetworkTab](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/networkMachine.png)
    * Nic 0
      * Select 'Custom Properties' for nic 0 and select New
        *![Nic0](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/networkCustProp2Machine.png)
      * Nic 0 = Management
      * In the Name field append 'Name' and in the value field enter the name of the vlan exactly as it's named in vSphere.  In our example this is: F5-MGMT
      * Click new again and enter a 'DNSSuffix' valid for your environment, this was only required for NIC0
    * Nic 1 thru 3
      * Select 'Custom Properties' for nic X and select New
      * In the Name field append 'Name' and in the value field enter the name of the vlan exactly as it's named in vSphere for each nic
      * ![AdditionalNics](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/networkCustPropRedMachine.png)
  * Security - empty in our use case
  * Properties > Custom Properties 
    * Here we add five custom properties, click New to add each one
      * ![custPropTab](https://github.com/arunhotra/onboard-bigip/blob/master/images/vRA/propertiespassMachine.png)
      * Name = "VMware.Ovf.Configuration.net.mgmt.addr"
        1. Value = can be empty; I added /27 as a reminder of the subnet for the mgmt network.  This will get overwritten when submitting the blueprint
        2. Check the box in the far right: "Show in Request". This tells the blueprint to open this field up for input when deploying the blueprint
      * Enter the appropriate information for the gateway, the passwords for root and admin.  Note: These can be fields that can be exposed when deploying the blueprint, to do so you would select "Show in Request". In our case we hard coded these values. 
      * Name = "Hostname" - we also exposed this field as input when the blueprint is deployed. This serves as the name you will see for the virtual machine in vSphere.
  * Profiles - empty in our use case
* Repeat the above steps for the second machine on the canvas using a different name in the General > ID field. All other settings should be the same.

# Finding the API endpoint to deploy blueprint:
* POST - ​Obtaining a token​
* GET - Obtaining the blueprint ID
* GET - Obtaining the blueprint declaration and required fields
* POST - Blueprint declaration to build virtual machines
