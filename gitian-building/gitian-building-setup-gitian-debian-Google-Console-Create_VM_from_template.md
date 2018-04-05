

1. ## Create VM from instance template

   You can create VM directly from your instance templates:

   ![Create VM](figs/gitian-google-coonsole/How-to-Google-Console-Create_VM_from_template/01_Create_VM_from_instance_template_-_Create_VM.png)

   ![Instance template list](figs/gitian-google-coonsole/How-to-Google-Console-Create_VM_from_template/02_Create_VM_from_instance_template_-_Create_VM_v1.png)

1. ## Check instance

   Check if all settings are corrected, in this guide we have settings which we used in our [guide how to create instace](gitian-building-setup-gitian-debian-Google-Console-Create-instance-template.md).

   For this guide we will setup first linux instance, later we will do the same for windows and mac instance having 3 separate VM's.

   _With current setup plan with 3 instances we will use 12 cpu's and 24gb ram together_.

   ![Create gitian instance - linux](figs/gitian-google-coonsole/How-to-Google-Console-Create_VM_from_template/03_Create_VM_from_instance_template_-_Create_Instance.png)

   create instance by clicking on

   ![](figs/gitian-google-coonsole/How-to-Google-Console-Create_VM_from_template/04_Create_VM_from_instance_template_-_Create_button.png)
   
1. ## Wait until instance is created

   wait until your instance is created, for this guide it looks like that:

   ![Gitian Debian 8 Instance Ccreated](figs/gitian-google-coonsole/How-to-Google-Console-Create_VM_from_template/05_Create_VM_from_instance_template_-_Instance_created_gitian-debian8-linux.png)

1. ## Repeat this step (otional)

   If you plan to use 3 separate VM's for gitian building, then repeat previous steps from this guide to create `gitian-debian8-windows` and `gitian-debian8-mac` VM's.

   We have in this guide linux, windows and mac VM's
   
   _we additionally ensure that gitian VM's are not running as we **DO NOT WANT TO PRODUCE UNREQUIRED COSTS***_:

   ![VM's for this guide](figs/gitian-google-coonsole/How-to-Google-Console-Create_VM_from_template/06_Create_VM_from_instance_template_-_Linux_Win_Mac_instances_created.png)
