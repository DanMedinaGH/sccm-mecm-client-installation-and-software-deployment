![sccm-banner](./assets/images/sccm-banner.jpg)

# SCCM MECM Client Installation and Software Deployment
**Microsoft Enpoint Configuration Manager (MECM)**, formerly known as **System Center Configuration Manager (SCCM)** is a software that is used for
remotely installing software, patch and update management, remote assistance and troubleshooting, deploying operating systems, and more.

SCCM/MECM is **integrated with Active Directory** to discover and manage devices.

## Acknowledgments
This lab was created with the help of [Cobuman's SCCM lab series](https://www.youtube.com/watch?v=s-E0ezzwSLo&t=1731s).

## SCCM Access
To access SCCM, we launch the Configuration Manager Console located at:

```Start > Microsoft Endpoint Manager > Configuration Manager Console```

### Assets and Compliance Overview
![cm-console-overview](./assets/images/cm-console-overview.png)

In the ```Assets and Compliance > Overview``` section on the left we have **Users, Devices, etc.**

#### Devices
Under devices we have the computers in the organization, whether they're a client computer, they're Active state, etc.

##### Inactive Icon
If a computer icon has an **"X"**, this means it is offline.

![offline-cpu](./assets/images/offline-cpu.png)

##### Client 
If the **Client** section says "No", this means the computer does not have the SCCM client software installed on it.

![cpu-client](./assets/images/cpu-client.png)

## Installing Client Software
The **Software Center** client software allows to view applications and updates made available for download by the IT department. 

To install Software Center on a client machine, we right-click the desired computer and select ```Install Client```. This will open the client installation Wizard. 

On the **Installation Options** page we select **Install the client software from a specified site** and select our SCCM server site, then we continue with the rest of the default options and **finish**.

![client-installation-options](./assets/images/client-installation-options.png)

Software Center should now be installed on the client.

![software-center](./assets/images/software-center.png)

If we check the Configuration Manager Console we will see that the client software is installed by a green check mark.

![client-connected](./assets/images/client-installed.png)

### Troubleshooting Installation
If the client software is not installed then we share a copy of the setup executable in a Network share. The setup executable ```ccmsetup``` is located in:

```c:\Program Files\Microsoft Configuration Manager\Client```

![ccmsetup](./assets/images/ccsmsetup.png)

## Installing and Deploying Software Packages
We can deploy software packages in SCCM by using the **Software Library** section.

**Software packages** are containers that hold the sources files, scripts, and deployment settings (where to install, etc.) needed to install software.

Microsoft software packages are stored as **.msi**  or **Microsoft installer** files in Windows.

SCCM software packages are stored in the SCCM Software Library as an SCCM Package.

.msi packages are used locally, but SCCM packages are deployed over a network.

### Packages
To view the packages we have in our server we go to ```Software Library > Overview > Application Management > Packages```

![software-library-packages](./assets/images/software-library-packages.png)

### Package Creation
We will store all of the .msi files we want to manage in SCCM in a local folder. We will call it **Packages** and store it in our **C drive**.

We must make sure the folder's NTFS permissions enables the **Read and execute** setting for our AD **Domain Computers** group. This is so our clients are able to install the software.

![read-and-execute](./assets/images/read-and-execute.png)

To create a package we right-click the **Packages** icon on the left pane and select ```Create Package``` or ```Create Package from Definition```

![create-package-from-definition](./assets/images/create-package-from-definition.png)

**Create Package from Definition** is a simplified way of creating SCCM packages.

We select the desired settings we want to include in our package, such as the source .msi package file and folder, and then finish.

![package-source-file-and-folder](./assets/images/package-source-file-and-folder.png)

After we should have the package in our packages list.

![packages](./assets/images/packages.png)

### Package Deployment
After the package is created, we then deploy it to install it in a client machine. To deploy a package we right-click it and select **Deploy**, from the pop-up Wizard we can then select the deployment settings.

![deployment-wizard-general](./assets/images/deployment-wizard-general.png)

From this wizard we can select different options:
- The **Software** option in the **general** page determines if the software installation is **attended** or **unattended**.
    - **Attended** means the user must interact with the software installation wizard from the client Software Center
    - **Unattended** means the install happens in the background without client interaction.
- The **Collection** option in the **general** page determines the **group of devices** the software is being deployed to.

![deployment-collection](./assets/images/deployment-collection.png)

In the **Content** page we can select the **distribution point** or **distribbution point group** where the software is installed by the client.

The software package is usually not downloaded directly from the SCCM server, but a distribution point. This is allows the server to any unwanted interruptions to its service by removing unncessary load.

![deployment-content](./assets/images/deployment-content.png)

On the **Deployment Settings** page we can select whether the deployment is **Available** or **Required**:
- **Available** means the software installation has to be initiated by the client.
- **Required** means the software installation is iniated by the server  immediately or on a schedule.

![deployment-schedule](./assets/images/deployment-schedule.png)

If there are settings we want to modify we can do that in the other sections of the wizard. If all is configured as desired we can **finish**.

### Client Software Center
If the Package was deployed as **Available** we will have to launch the Software Center in the client and initiate the software package installation.

The package will appear in the **Application** section of the Software Center.

![software-center-applications](./assets/images/software-center-applications.png)

Since we chose the **Attended** deployment option in our server, we will have to use the Wizard to install the package.

![software-center-application-wizard](./assets/images/software-center-application-wizard.png)

#### Troubleshooting Software Center
If software updates are not appearing in Software Center, then we must run Software Center scripts to force it to work.

```Control Panel > Configuration Manager > Configuration Manager Properties > Actions```

![cm-actions](./assets/images/cm-actions.png)
