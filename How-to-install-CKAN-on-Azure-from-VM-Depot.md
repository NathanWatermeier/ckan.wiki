There are two methods to install CKAN on Azure using the [images available on VM Depot](http://vmdepot.msopentech.com/List/Index?search=ckan&sort=Date): through the management interface and using the command line tool.  These instructions cover both.

## Through the Azure command line tool

1. Install the command line tool. Details on how to set it up [can be found here](http://www.windowsazure.com/en-us/manage/linux/other-resources/command-line-tools/).

2. Search for [CKAN in VM Depot](http://vmdepot.msopentech.com/List/Index?sort=Featured&search=ckan).

3. Click on the deployment script link next to the CKAN 2.0 WEB VM located under the star ratings and select a region you want CKAN deployed to.  A script to run will appear.

 ![Azure VM Depot deployment script](http://ckan.org/files/2013/06/001-deployment-script.png)

4. Copy the script and fill in the gaps.  For example:

 `azure vm create ckantest -o vmdepot-1398-1-32 -l "West Europe" user pass`

 This creates a new VM with DNS_PREFIX ckantest.  Run this script.

5. Now click on the deployment script for CKAN 2.0 DB VM as in point 3 and select the same region as before.

6. Copy this script, making sure you use the same DNS_PREFIX as before.  Also **importantly** add a **-c** flag to the command to connect this VM to the previous one.  For example:

 `azure vm create ckantest -o vmdepot-1397-2-32 -l "West Europe" user pass -c`

 `azure vm endpoint create-multiple ckantest 80:80`

 The second part of this script opens up port 80 to the outside world.  Run both of these.

7. CKAN should be available at <DNS_PREFIX>.cloudapp.net e.g. ckantest.cloudapp.net

## Through the Management Portal Interface

1. Create an Azure account and login to the management portal.  See http://www.windowsazure.com

2. Click on the Virtual Machines section and then click on the images tab.

 ![Azure VM Depot Virtual Machines tab](http://ckan.org/files/2013/06/01-virtual-machines-tab.png)

3. Click on BROWSE VM DEPOT at the bottom.

4. Find CKAN 2.0 WEB in the library and follow the instructions to install it in the region of your choice.   It will take some time to download this image to your local storage.

 ![Azure VM Depot choose VM image](http://ckan.org/files/2013/06/02-choose-image.png)

5. While downloading, you should follow step 4 again but this time select CKAN 2.0 DB.   Make sure you select the same region for both of them when asked.

6. Once downloaded make sure you register both VMs by clicking on the register button at the bottom.

 ![Azure VM Depot register virtual machines](http://ckan.org/files/2013/06/03-register-vms.png)

7. Now click the **new** button in the bottom left-hand corner of the interface and select Virtual Machine from gallery.

 ![Azure VM Depot new database virtual machine](http://ckan.org/files/2013/06/04-new-virtual-machine-DB.png)

8. Find the CKAN 2.0 DB in the image list and select it.

 ![Azure VM Depot select DB virtual machine](http://ckan.org/files/2013/06/05-select-DB-virtual-machine.png)

9. Follow the wizard, calling the instance what-ever name you like (making sure you remember what you named the VM).  Something with "web" in the name may be useful, e.g. "ckanweb".  Call the DNS name what you want the address to be, e.g. if you call it "ckantest" the address will be end up being "ckantest.cloudapp.net".  You can call the user what-ever name you like and supply a password or public key.

10. Wait for the VM to stop provisioning.  

11. Follow steps 7 and 8 again this time selecting the CKAN 2.0 WEB.

12. This time, when going through the wizard, when it asks if you want to create a standalone virtual machine or connect to an existing virtual machine, make sure you **connect **to the VM you created above.  The previous VM has to have stopped provisioning before you can select it.

 ![Azure VM Depot connect the two virtual machines](http://ckan.org/files/2013/06/06-connect-vms.png)

13. Once the wizard is complete and the virtual machines are provisioned, i.e. have the status of **running**. Click on the web VM to open details about it and then on the endpoints tab to add a new endpoint.  Call the endpoint "web" and put 80 in both of the ports fields.  This opens up your instance to the web.

 ![Azure VM Depot set endpoints](http://ckan.org/files/2013/06/07-set-endpoints.png)

14. Once this task has finished your site should be accessible at what-ever you named it, e.g. ckantest.cloudapp.net