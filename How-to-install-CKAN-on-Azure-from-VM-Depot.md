There are two methods to install CKAN on Azure using the [images available on VM Depot](http://vmdepot.msopentech.com/List/Index?search=ckan&sort=Date): through the management interface and using the command line tool.  These instructions cover both.

## Through the Azure command line tool

1. Install the command line tool. Details on how to set it up [can be found here](http://www.windowsazure.com/en-us/manage/linux/other-resources/command-line-tools/).

2. Search for [CKAN in VM Depot](http://vmdepot.msopentech.com/List/Index?sort=Featured&search=ckan).

3. Click on the deployment script link next to the CKAN 2.0 DB VM located under the star ratings and select a region you want CKAN deployed in.  A script to run will appear.

 ![Azure VM Depot deployment script](http://ckan.org/files/2013/06/001-deployment-script.png)

4. Copy the script and fill in the gaps.  For example:

 `azure vm create ckantest -o vmdepot-1398-1-32 -l "West Europe" user pass`

 This creates a new vm with DNS_PREFIX ckantest.  Run this script.

5. Now click on the deployment script for CKAN 2.0 DB VM as in point 2 and select the same region as before.

6. Copy this script making sure you use the same DNS_PREFIX as before.  Also importantly add a -c flag to the command this connect this vm to the previous one.  For example:

 `azure vm create ckantest -o vmdepot-1397-2-32 -l "West Europe" user pass -c`

 `azure vm endpoint create-multiple ckantest 80:80`

 The second part of this script opens up port 80 to the outside world.  So run both of these.

7. CKAN should be availiable at <DNS_PREFIX>.cloudapp.net i.e ckantest.cloudapp.net

Through the Management Portal Interface

1.  Create Azure account and login to management portal.  See http://www.windowsazure.com

2.  Click on Virtual Machines section and then click on the images tab.


3.  Click on BROWSE VM DEPO at the bottom.

4.  Find CKAN 2.0 Web in the library and follow the instructions to install it in the region of your choice.   It will take some time to download this image to your local storage.

5. Whilst downloading you should follow step 4 again but this time select CKAN 2.0 DB.   Make sure you select the same region for both of them when asked.

6. Once downloaded make sure you register both vms by clicking on the register button at the bottom.


7.  Now click the new button in the bottom left hand corner of the interface and select vitual machine from gallery.


8.  Find the CKAN 2-0 DB in the image list and select it.


9.  Follow the wizard calling the instance whatever name you like (making sure you remember what you named the vm) somthing with web in the name will be useful i.e “ckanweb”.  Call the DNS name what you want the address to be i.e if you call it ckantest the address will be end up being ckantest.cloudapp.net.  You can call the user whatever name you like and supply a password or public key.

10.  Wait for the vm to stop provisioning.  

11.  Follow steps 7 and 8 again this time selecting the CKAN 2-0 WEB.

12.  This time when going through the wizard when it asks if you want to create a standalone virtual machine or connect to an existing virtual machine, make sure you connect to the vm you created above.  The previous VM has to have stopped provisioning before you can select it.


13.  Once the wizard is complete and the virtual machines are provisioned, i.e have the status of running. Click on the web vm to open details about it and then on the endpoints tab and add a new endpoint.  Call the endpoint “web” and put 80 in both of the ports fields.  This opens up your instance to the web.


14.  Once this task has finished your site should be accessible at whatever you named it.  i.e ckantest.cloudapp.net