![OSC](https://www.osc.edu/sites/default/themes/contrib/osc/logo.svg)

Account Setup
============

If you are interested in obtaining more information about using the services at OSC for your research needs, please contact UMaine’s [ARCSIM](https://umaine.edu/arcsim/) group at  [um.arcsim@maine.edu](mailto:um.arcsim@maine.edu).

**_If you have been contacted by your research advisor, or project coordinator about joining an existing project on OSC, please use the information provided below to get started._**

1. Please go to [https://my.osc.edu/](https://my.osc.edu/) and click on the blue 'Sign Up' button to create a new account.

2. Complete the New User Registration form with your information, but DO NOT check the box for PI-eligible.
> IF you have been invited to a current project by email, enter the project ID and access number in the box labeled 'Project Access' in the lower right of the registration screen to be added to the given project.

3. Then watch for the account confirmation email and click on the link in that email to confirm your identity.

4. Once you have done that, go back to the portal and login again to confirm account setup. (It might take 24 hours for our system to accept the new account. If it doesn’t work the first time, don’t panic!)

5. Email Kevin Wentworth at [kevin.wentworth@umaine.edu](mailto:kevin.wentworth@umaine.edu) with your account information and he will attach your account to the project allocation.

If you need assistance with HPC account setup, storage allocations, or login access please fill out the Advanced Research Computing [services request form](https://umaine.edu/arcsim/arc-services-request/).

Once your user account is attached to the correct project, you should be able to follow the user guide (see below) for the system you are on. 

<br />

>Any questions regarding getting things working can be directed to OSC via the "Consulting">”Submit a Ticket” link on the user portal detailed in the help section below.
<br>

Help Desk
============

If you need to access support from OSC, you can do so through the following options. OSC staff members are typically available Monday through Friday, 9AM to 5PM Eastern:

1. By email at <oschelp@osc.edu>

2. During virtual office hours by signing up for a scheduled slot on the [calendar](https://library.osu.edu/researchcommons/ohio-supercomputer-center).

3. By phone at Toll Free: (800)686-6472

4. Creating a [consulting ticket](https://www.osc.edu/contact/client_support_request) by completing the form shown here.

![Help Ticket](https://github.com/umaine-research/OSC_Training/blob/main/images/OSC_help_ticket.png)

<br>

User Guides
============

Please read through the user guide associated with the specific cluster you are using to run your jobs. The primary resource used by UMaine-eDNA is the Owens supercomputer. 

[New User Training](https://www.osc.edu/content/new_user_training)

[Owens User Guide](https://www.osc.edu/resources/technical_support/supercomputers/owens)

[Pitzer User Guide](https://www.osc.edu/resources/technical_support/supercomputers/pitzer)

[GPU User Guide](https://www.osc.edu/resources/technical_support/supercomputers/gpu_computing)

<br>

To get an introduction to High-Performance Computing, please read the [HPC Basics page](https://www.osc.edu/resources/getting_started/hpc_basics).

If you want to learn more about using the command line, we have some useful resources on [UNIX Basics](https://www.osc.edu/documentation/tutorials/unix-basics).

For detailed instructions on how to perform some important tasks on our systems, check out our [HOWTO articles](https://www.osc.edu/resources/getting_started/howto).

<br>

Connecting to OSC
============

The ‘ssh’ command is the standard way to connect to the Owens cluster. SSH is available within Linux and from the terminal app in the MAC OS. If you are using Windows, you will need an SSH client, such as [PuTTY](http://www.putty.org/), [Bitvise](http://www.bitvise.com/), [OpenSSH](http://www.openssh.com/). Initiate a login session as follows to connect to any available node on Owens:  

```ssh username@owens.osc.edu```

To connect with X11 support (usually required for applications with graphical user interfaces):  
```ssh -X username@owens.osc.edu```

You will then be prompted to enter your OSC password.

<br />

Directories
============

There are currently four main directories that you will need to know: 

![directories](https://github.com/umaine-research/OSC_Training/blob/main/images/OSC_directories.png)


1. **Home directory:** This directory has a quota of 500GB of storage. This directory is backed up regularly, and not purged. Additionally, home directories are shared across nodes and called by their environmental variable or username:

	```$HOME``` or ```~username```

    
2. **Project Directory:** This directories quota storage is set for each individual project. 

     ```fs/project/projectID```


3. **Scratch Directory**: This directory has no storage quota. This directory is a temporary storage space. Files that have not been accessed in 180 days are subject to purge. Deliberately modifying file access time (using any method, tool, or program) for the purpose of circumventing purge policies are prohibited.

3. **Compute**: This directory has storage quota of 1TB on Owens. This directory is a temporary storage space and purged when a job is complete.

<br />
