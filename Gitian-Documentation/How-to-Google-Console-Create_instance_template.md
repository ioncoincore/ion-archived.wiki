

Create instance template
========================

1. ## Go to Instance templates 

   Go to "_Computer Engine > Instance Templates and create new template

   ![Instance Templates](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/01_Create_instance_template_-_Go_to_instance_Templates.png)

1. ## Set your instance name

   Choose your instance name. We will use `gitian-debian8`for this guide.

   ![Instance Templates](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/02_Create_instance_template_-_Set_instance_name.png)

1. ## Select OS and Disk size

   Select Debian 8 as os and set HDD disk size to min. 40GB

   ![Select Debian 8](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/03_Create_instance_template_-_Select_Debian_8.png)

1. ## Disable HTTPS and manage settings

   Disable HTTPS and click to manage to manage settings (_like ssh, network and spme other settings(_unless you really require it for something which is not covered by this guide_)
   
   ![Disable HTTP & Manage additional settings](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/04_Create_instance_template_-_Disable_HTTP_and_ManageDisksNetSSH.png)

   - ## Availability policy

     1. ### Preemptibility 

        Gitian builds will finish building in few minutes or around 1 hour on fresh building. Thats why we will **switch Preemptibility on** and this will allow us to get better .
        
        _A preemptible VM costs much less, but lasts only 24 hours. It can be terminated sooner due to system demands_

        [Learn more about Preemptibility](https://cloud.google.com/compute/docs/instances/preemptible?hl=en_US&_ga=2.225970905.-296015856.1522868733).

        ![Preemptibility](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/05_Create_instance_template_-_Manage_settings_-_Preemptibility_On.png)

     1. ### Automatic restart

        We will **disable automatic restart** as we will run these scrupts on request only. _You could leave them on too_.

        _Compute Engine can automatically restart VM instances if they are terminated for non-user-initiated reasons (maintenance event, hardware failure, software failure, etc.)_ 
     
        ![Automatic restart](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/06_Create_instance_template_-_Manage_settings_-_Automatic_Restart.png)

     1. ### On host maintenance

        When Compute Engine performs periodic infrastructure maintenance it can migrate your VM instances to other hardware without downtime

        ![On host maintenance](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/07_Create_instance_template_-_Manage_settings_-_On_host_maintenance.png) 

   - ## SSH Keys

        **Add your ssh key and you will be able to connect as submitted user**. When you paste your key, **you can see on the left side which username will be used**.
        
        _Please remember that some keys are saved and used globably, if you restrict access, please do always double check which keys have access and which do not_.

        _You can block project-wide SSH keys if you do create something which you will publish but you do not want your public key inlcluded or simply some another key has to be used_.

        ![Paste your public key (SSH)](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/08_Create_instance_template_-_Manage_settings_-_Add_gitianuser_ssh_key.png)

1. ## Set machine type

   With Preet mptibility switched on and no requirement to run all the time (at least there is no for gitian), you can choose much higher settings. Costs shold be calculated according to the usage factor where if your machine is switched off you will not require to start it. In later guides for advanced users we will which tools google console does offer for combining machine power of your instances and managing them. For this guide we will stay with simple scenario.

   For current guide I will use following machine type:

   ![Machine type for this guide](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/09_Create_instance_template_-_MachineType_and_Price-ForCurrentGuide.png)

   _You can also use very basic setting which will work too, first build will take some time but all following will be fast. This machine type would satisfy all requirements for gitian building_:
   ![Machine type and price](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/10_Create_instance_template_-_MachineType_and_Price.png)

   _Google offers you much more power than required, for some performance junkies who love to find out borders, they could even try such settings_ (__**!!!just ensure that you switch that machine off after bulding, it should require less than 10 minutes!!!**__)
   ![Machine type and price](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/11_Create_instance_template_-_MachineType_and_Price-MaxCPUAmount.png)

1. ## Finished

   That's it, recheck your settings and if everything is ok click on `Create`.

   ![Finished](../assets/Gitian-Documentation/How-to-Google-Console-Create_instance_template/debian8/12_Create_instance_template_-_finished.png)
