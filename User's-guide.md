# Connection

To connect you need to be inside SBU local network. If you're inside SBU you're all set but if you are connecting remotely you need to connect to VPN first.

## VPN

SBU has two main VPN protocols, l2tp and pptp.

On windows get the required config [SBU VPN](https://ictc.sbu.ac.ir/vpn). On linux first install pptp and l2tp plugins for NetworkManager (each one respectively for pptp config and l2tp config)

```bash
# Debian based (Ubuntu, Mint, Debian, etc)
sudo apt install network-manager-pptp network-manager-l2tp
# Arch based
sudo pacman -S networkmanager-pptp networkmanager-l2tp
```

Then from your DE's networkmanager settings or from `nm-connection-editor` copy these settings for PPTP.

![pptp.png](Pics/VPNPPTP.png)

Or these for l2tp

![l2tp.png](Pics/VPNL2TP.png)

# Jupyter

## Connection

After that you get connection to SBU local network, you can connect to jupyterhub using the following URL:

https://jupyter.islabccg.ir

## Logging in

After you open jupyterhub you are presented with the following page, login with your username and password. If you don't have an account yet, go to FAQ section.

![Screenshot_20250902_093238.png](Pics/JHSignIn.png)

## Profile Selection

After you login there is multiple options given to you:

![Screenshot_20250902_093510.png](Pics/JHProfileSelection.png)

Most options here are self-explanatory. Here is a quick rundown of them

- First choice will run a CPU server on the machine with lowest load.
  
  > Note: There is no guarantee about given machine be same every time you request for a server

- Second choice lets you customize your requested CPU server. It allows you to choose a machine and lets you select the prebuild CCG image or your own customized image (See FAQ for container images and why & how to create them). It also allows for manual base URL selection for advanced users (See FAQ, Other notebook ui part)
  
  > Note: Please make sure to choose your machine wisely and take your code complexity and other people into consideration to make sure no single machine gets overloaded. This option gives you the power to change machine but with great power comes great responsibility

- Third choice is like the last one, it allows you to customize your requested server but this option requests a GPU server. At the time of writing this guide only Giv has a usage GPU.
  
  > Note: The default JupyterCCG image doesn't have any cuda, nvidia driver, etc stuff installed. Make sure to use an image with all your needed gpu drivers and libraries. To create a customized container image check FAQ

## Server request

After you select your profile, choose start to request a server. Then you'll see something like this:

![Screenshot_20250902_094833.png](Pics/JHServerLaunch.png)

Wait for a bit and your server should get launcher and you'll be redirected to your selected notebook ui.

> Tip: Click on event log button to check creation log, you can double check selected machine and selected image in there.

If you encounter any problems during server launching be sure to check FAQ.

> Note: If you're logging in for the first time, it is normal for it to hang a bit on NodeSelection event, But if it is stuck for a long time (more than 10 minutes), check FAQ

## Notebook

Now you're presented with your selected notebook UI, Here we only focus on two main UIs: JupyterNotebook and JupyterLab

| ![](Pics/JupyterLabUI.png) |
|:--------------------------:|
| *JupyterLab UI*            |

| ![](Pics/JupyterNotebookUI.png) |
|:-------------------------------:|
| *JupyterNotebook UI*            |

### Programming in IPyNotebook

Normally you would use *IPyNotebook* to prototype your code and debug it. After your code is complete and you want to run it for a long time, for better reliability and having access to standard output, input and error of your code, it is recommended to run it in a *terminal session*

### Prototyping and debugging code

#### JupyterLab

In JupyterLab UI, select ipython notebook to get started

| ![](Pics/JupyterLabCreateIPynb.png)       |
|:-----------------------------------------:|
| *Creating a new IPyNotebook in JupyteLab* |

Then you're presented with this screen

| ![](Pics/JupyterLabEditor.png)     |
|:----------------------------------:|
| *IPyNotebook editor in JupyterLab* |

> Here you can have multiple *cells* which you can write your code in and they all share the same *kernel*. Explaining ipynb format is out of scope of this guide please refer to Jupyter and ipython documentation for more info.

#### JupyterNotebook

Select New button and then create a ipykernel notebook

| ![](Pics/JupyterNotebookCreateIPynb.png)        |
|:-----------------------------------------------:|
| *Creating a new IPyNotebook in JupyterNotebook* |

After that, the new IPyNotebook will automatically open

| ![](Pics/JupyterNotebookEditor.png)     |
|:---------------------------------------:|
| *IPyNotebook editor in JupyterNotebook* |

> Here you can have multiple *cells* which you can write your code in and they all share the same *kernel*. Explaining ipynb format is out of scope of this guide please refer to Jupyter and ipython documentation for more info.

### Running code

To run code use a *terminal session*

> **Warning!** There is no guarantee about long running IPyKernels not being culled so you might experience interruption to running kernels, **You Have Been Warned!**

#### JupyterLab

First you need to export your IPyNotebook to a normal python file. To do this select export as executable script

| ![](Pics/JupyterLabExportPy.png)         |
|:----------------------------------------:|
| *Exporting IPyNotebook as python script* |

Then you can run it in a *terminal session*. To open a *terminal session*, open *launcher* using the top plus button and then select terminal

| ![](Pics/JupyterLabLaunchTerminal.png)     |
|:------------------------------------------:|
| *Opening a terminal session in JupyterLab* |

Then run your code with following command.

```bash
python yourfilepath.py
```

| ![](Pics/JupyterLabRunPython.png)                                  |
|:------------------------------------------------------------------:|
| *Running a python script file in a terminal session in JupyterLab* |

#### JupyterNotebook

First you need to export your IPyNotebook to a normal python file. To do this select export as executable script

| ![](Pics/JupyterNotebookExportPy.png)    |
|:----------------------------------------:|
| *Exporting IPyNotebook as python script* |

Then you can run it in a *terminal session*. To open a *terminal session*, click on new button and then choose terminal

| ![](Pics/JupyterNotebookLaunchTerminal.png)     |
|:-----------------------------------------------:|
| *Opening a terminal session in JupyterNotebook* |

Then run your code with following command.

```bash
python yourfilepath.py
```

| ![](Pics/JupyterNotebookRunPython.png)                                  |
|:-----------------------------------------------------------------------:|
| *Running a python script file in a terminal session in JupyterNotebook* |

## Important notices and warnings

#### Power

Unfortunatly, currently we have some power outages therefore please implement some kind of snapshotting system for your codes to not lose progress. It is always a good idea to implement this system even in ideal conditions to help prevent any losses in case of a failure.

#### Server Management

Kindly please stop your server after you are done working with it. Automatic server culling is disabled for your convenience and if a lot of servers are opened at the same time, it might cause slowdowns. 

To stop your server, first go to *control panel* by selecting File > Hub control panel, then choose *stop my server*

| ![](Pics/ControlPanelFromJupyter.png) | ![](Pics/JHControlPanel.png)             |
|:-------------------------------------:|:----------------------------------------:|
| *Going to hub control panel*          | *Stopping server from hub control panel* |

# Data management

Launched servers are based on container images so root file system is recreated ondemand, so all data **except** everything in your *home* directory is preserved between server launches and between all computers.

> Note: Your username inside server is *jovyan*, your home directory is mounted on /home/jovyan

### User data

As said all user data in *home* is automatically shared between computers.

#### Package data

There is two types of packages:

1. System package
   
   > Note: As mentioned before root is recreated everytime so installing packages in a running server does not make sense and it is disabled.
   > 
   > Therefore if you need a specific system package please create your own customized container image. (Refer to FAQ for guide).

2. Python package

You can install python packages on your home by creating a *vitual environment*. By default conda is included in *Jupyter CCG* image. You can create a conda environment in your home using:

```bash
conda create -p ~/envname
```

> Note: Your username is *jovyan* inside the server. Make sure to use that instead of your real username in your scripts

# Accessing data

To access user data and other data shares, use the **samba server** url:

<div>
smb://<i style="color:red;">username</i>@nas.islabccg.ir
</div>

- For MacOS use *go to network address*.

- For linux and windows use the builtin network tab in your file manager.

Username and password is given to you by admin and workgroup if needed is:

```
WORKGROUP
```

## Shares

There is two main shares for each user at the time of writing this guide:

- Shared Data
  
  > This is a share that all users have access to and is common. All data here is accessible by everyone. Currently this share is readonly and if you need to put data in there you need to contact admin.

- Personal share
  
  > This is your own share that contains your user data that is mounted on home in jupyter. This share is read-write so you can upload files in it

| ![](Pics/SambaShares.png)                                                                 |
|:-----------------------------------------------------------------------------------------:|
| *Share list in samba server. Note that danial is an example username and print$ is a bug* |

# FAQ

## Account

### Q: I don't have an account! How can I get one?

A: You have to request for account. Send an email with your request to admin **from your official SBU email account**

## Connection

### Q: I can't access any of the services

A: This could have different reasons. First make sure that you are connecting correctly to VPN if connecting from outside. A simple check would be:

```bash
ping 192.168.80.180
```

### Q: I can't connect to VPN

A: Unfortunatly SBU's IT departement doesn't give proper profiles for connecting from linux, so first of all check that if you can connect using a windows machine and the profile from SBU IT's helpdesk.

- If even that doesn't work then there might a problem with your beheshti ID

- If it works then there is some problem with your configuration in linux. Make sure to match settings as given. If it still doesn't work try to change vpn.sbu.ac.ir to vpn1.sbu.ac.ir and vice versa. In most distros can get some logs from journalctl to help you debug the issue. If you still couldn't figure it out and all configs are correct then there might be a change in SBU VPN itself, inform admin to update the guide.
  
  ```bash
  sudo journalctl -xef
  ```

### Q: I am connected to VPN but none/some of services are accessible

A: If you are sure that you are connected to VPN but still you can't connect to any of jupyter or samba, then there might be a power outage. Wait a bit and try again.

Try to ping the server both by ip and domain

```bash
ping 192.168.80.49
ping jupyter.islabccg.ir
```

If pinging by ip works but not domain, then disable *dns rebind attack protection* in your router. If all services are not accessible even after some hours or some services are down, inform system admin about the problem.

## Data

### Q: I want to copy a large file to my share by using my own drive

A: Connect your drive to *Rostam*, then connect to your share from there and copy your file. If the speed isn't still enough, inform admin to copy your data directly to the filesystem.

## Container

### Q: What are containers and why we are using it

A: **Containers** are a small and fast isolated environments for development. They allow us to have a robust environment that can be shared and used in different places without breaking the environment for runtime and development. Essentially containers are very similar to VMs but because they use the host kernel, the overhead is very small and therefore much more performant than VMs. We use _kubernetes_ as our container manager and each jupyter server launched, is a container. Each container is created from a **container image** and Images are stored either locally or on a **container registry**. We have a container registry on `jupyter.islabccg.ir:5000` and we have created a custom container image with most used packages in it (Jupyter CCG Image).

### Q: How can I create a custom container image and use it for my container?

A: If there is a system package that you need or you want more control over your container, you might want to consider creating your own container image. One the easiest ways to create a container image is by using **Dockerfile**.
1. Prepare your Dockerfile with all modifications you need. Please refer to docker documentation for Dockerfile syntax and features to learn more. The Dockerfile for Jupyter CCG Image is shared for your reference. See image requirements
2. Build your image either with podman or docker:
```bash
docker build -t yourtagname path/to/directory/containing/Dockerfile
or
podman build -t yourtagname path/to/directory/containing/Dockerfile
```
3. Tag your image for pushing to registry:
```bash
docker tag yourtagname jupyter.islabccg.ir:5000
or
podman tag yourtagname jupyter.islabccg.ir:5000
```
4. Push your image:
```bash
docker push jupyter.islabccg.ir:5000/yourtagname:latest
or
podman push jupyter.islabccg.ir:5000/yourtagname:latest
```

### Q: What are the required packages for my custom image?
A: Your container image must have jupyter installed either lab or notebook and it should support the start script found in **jupyter docker stacks** images as our spawning method relies on some initialization done by that script. It is recommended to also include an init process in your image such as tini.
All of these requirements are met in images made by **jupyter docker stacks** therefore it is recommended to use their images (e.g minimal jupyter) as your base image in your Dockerfile and do not explicitly set _CMD_ or _ENTRYPOINT_ unless you're an advanced user and you know what you're doing. See Jupyter CCG Dockerfile for an example.

### Q: I want to push but there is an error about server giving http response.
A: Our container registry is not configured to use https (because it is running in a local trusted environment) so it must be marked as insecure to allow pushing. Either mark is as insecure in your system registry config or use `--tls-verify=false`.
```bash
podman push --tls-verify=false jupyter.islabccg.ir:5000/yourtagname:latest
```

## Jupyter

### Q: I want to use some other notebook UI

A: If you want to use some other notebook UI like R notebook, Select an image containing the UI you want and then change base URL to URL of that UI. For example for JupyterLab it is 

```url
/lab/
```

And for JupyterNotebook

```url
/tree/
```

### Q: My server is not launching and it is stuck

A: If your server is stuck on launching first check event logs to see which step it is getting stuck in.

- If it is getting stuck on PVC creation and it is your first time launching a server then wait for at least 5 mins. It is normal for PVC creation to take a while for the first time.
- If it is getting stuck on PVC for more than 5 mins, then there might be something wrong with our NAS, contact system admin.
- If it getting stuck on assigning pod to node then the worker machine you chose might be overloaded. Wait and try again later.

If the problem still persists even after some time, then inform system admin.

## Package

### Q: I want to install system package *XYZ* and sudo is giving me errors

A: You can't use sudo therefore you can't install packages using the server package manager. Refer to docker section in FAQ to create your own image with your package included.

### Q: I want to install python package XYZ but it is giving me errors / the package is getting removed

A: Don't install packages globally. Create an environment using conda and install your package there.

### Q: Conda gives an error about not having permission when creating environment.

A: You should create your conda environment in your home. Refer to Data Management > Package data for the command. Or alternatively you can change conda default environment installation. Google is your friend
