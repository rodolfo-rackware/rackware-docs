# RackWare RMM 7.7 – Getting Started Guide

**Install RMM | Migrate your first server | Add Disaster Recovery protection**

Version 2.0 · December 2026 · For RackWare Management Module (RMM) 7.7

*The screens in this guide are from RMM 7.7.6.5 on Oracle Cloud Infrastructure (OCI). The names and IP addresses are examples.*

<!-- end-cover -->


## About this guide

This guide gives you the procedures to start with RackWare, step by step. It is not necessary to know RackWare before you start. When you complete this guide, you will have:

- **An installed RackWare Management Module (RMM).** The RMM is the appliance that does all the work.
- **A server that you migrated to the cloud.** RMM makes the target virtual machine (VM) for you.
- **A server with Disaster Recovery (DR) protection.** You do a DR test that has no effect on the production server.

For the first server, plan approximately **1-2 hours**. For most of this time, you wait for the cloud resources. All screenshots are from an RMM 7.7 on OCI. In the example, RMM migrates a Rocky Linux server (**GCP-RockyLinux-SRC**) from Google Cloud to an OCI instance (**rocky-guide-demo**). Then the same server gets DR protection.

> [!NOTE]
> This guide uses ASD-STE100 Simplified Technical English. A NOTE gives information. A CAUTION tells you about a risk of damage to data, to a license or to a service.

If you have a problem, speak to your RackWare partner or to RackWare Support:

- Email: **support@rackwareinc.com**
- Telephone: **+1 844 797 8776**

For license information, send an email to **licensing@rackwareinc.com**.


## 1. How RackWare RMM operates

RackWare RMM is one Linux appliance (a virtual machine) in your network. Usually, you put it in the **target** cloud or data center. The RMM does these steps:

1. It finds your source servers through SSH (discovery). The source servers can be physical servers, or VMs on VMware, Hyper-V, Nutanix, AWS, Azure, GCP, OCI and other platforms.
2. It **makes the target VM** for you through the cloud API. The name of this function is **auto-provisioning**. As an alternative, RMM can use a VM that you made.
3. It **copies the full server** while the source server continues to operate. The copy includes the operating system, the applications, the data and the settings.
4. It **keeps the copy current** with fast delta syncs. A delta sync copies only the changes. Thus the final cutover (migration) or the recovery (DR) is a short procedure of some minutes.

   | Source servers |   | RackWare RMM |   | Target |
   |---|---|---|---|---|
   | Linux and Windows servers on all platforms, on premises or in a cloud | → | Linux appliance with a web console. It uses SSH to the sources and targets, and the API of the cloud. | → | OCI, OCVS, Compute Cloud@Customer, PCA, OLVM, Azure, GCP, AWS, IBM VPC, VMware, Nutanix and other platforms |


### Agentless design

- **Linux:** It is not necessary to install software. RMM connects with an SSH key and a usual user with sudo rights.
- **Windows:** Each server must have one small service, **RWSSHD**. Your RMM supplies this SSH service.
- **Targets:** It is not necessary to prepare a VM that RMM makes with auto-provisioning. If you use a VM that you made, you must prepare it for SSH access in the same way as a source server (section 7).


### The two sync types

| Sync type | How the data moves | Use |
|---|---|---|
| Direct Sync | Source → target, through the RMM. The RMM does not keep a copy. | Migrations. It is easy and does not use more storage. |
| Stage 1 and Stage 2 | Stage 1: source → image on the RMM (ZFS pool). Stage 2: image → target. | Disaster Recovery and backup. The image on the RMM gives recovery points and fast syncs after the first sync. |


### Key terms in the web console

| Term | Meaning |
|---|---|
| Host (source) | A server that you migrate or that has DR protection (**Hosts → Source**). |
| Target VM | The VM that receives the copy. RMM can make it (**Autoprovision**), or RMM can use a VM from **Hosts → Target**. |
| Standby VM | A target VM in the DR site. It receives the DR syncs. |
| Cloud User | The credentials that RMM uses to make VMs in your cloud. For OCI: an API key or an instance principal. |
| Wave | A group of hosts that you migrate together. You start a wave with the **Play** button. |
| Image / ZFS pool | The copy of a host that Stage 1 syncs keep on the RMM. The RMM keeps the images in a ZFS storage pool on its DR disk. |
| DR Policy | A schedule for the DR syncs of hosts. Its interval sets your RPO. |
| Failover Group | Hosts that start together in a failover, in a boot sequence (tiers). For example: databases first, then applications, then web servers. |


## 2. Checklist before you start

Read this list before you start. In first projects, the usual causes of problems are a closed firewall port or a missing permission. The RMM Dashboard has a built-in checklist (section 5.2).


### 2.1 The RMM virtual machine

| Item | Recommendation |
|---|---|
| Size | Recommended: 4 OCPU / 32 GB on OCI (1 OCPU = 2 vCPU), or 4-8 vCPU / 32 GB on other platforms. For each 5 servers that sync at the same time, add 1 OCPU. The Marketplace listing gives 1 OCPU / 16 GB as the minimum. Use this minimum only for small evaluations. The lab RMM in the screenshots has 8 vCPU / 23 GB. |
| OS disk | 100-150 GB. The default boot volume of the OCI Marketplace image is sufficient. |
| DR disk (DR only) | One more empty block volume. Its size must be equal to or larger than the used space of all servers with DR protection. RMM makes it into its ZFS image pool. It is not necessary for migrations. |
| Operating system | The OCI Marketplace image includes it. For a manual installation: Oracle Linux, Rocky Linux or RHEL 8.x (8.10 recommended). |
| Firmware | Secure Boot off. On OCI, do not select **Shielded instance**. |
| Location | Usually in the target cloud and region, in a subnet that can connect to the source servers and to the target subnet. |


### 2.2 Network ports

Open these ports in the operating system firewall and in the cloud firewall of the two sides. Examples of cloud firewalls are the OCI Security List or NSG, the AWS Security Group, the Azure NSG and the GCP VPC firewall rule.

| From | To | Port | Function |
|---|---|---|---|
| Your PC | RMM | TCP 443 (and 22) | Web console (HTTPS) and SSH administration |
| RMM | Source servers | TCP 22 | Discovery and data sync (SSH). In the cloud firewall of the source, add a rule for the public or private IP of the RMM. |
| RMM | Target subnet | TCP 22 (+ 445 for Windows) | To write the copy to the target VM |
| RMM | Cloud API | TCP 443 outbound | To make target VMs (auto-provisioning) |
| RMM | Internet | 80/443 | Only for the installation or an upgrade (packages) |


### 2.3 License and access

- **License:** The OCI Marketplace **Paid** listing includes the license. With the **BYOL** listing, you can get **2 trial licenses for 30 days** for a proof of concept (POC). You do not pay for the trial licenses. Or you can use the licenses that you bought. For the BYOL listing and for manual installations, you get the license file with the procedure in section 5.1.
- **License count:** Each source server uses one license. The server uses its license the first time that an operation uses that server. More syncs of the same server do not use more licenses. The Dashboard shows the remaining licenses, for example "8/10 remain".
- **Cloud access:** An OCI user or dynamic group with permission to make instances and volumes and to use the networks in the target compartment (section 6).
- **Source access:** A Linux user with sudo rights, or a local administrator on Windows to install RWSSHD (section 7).


## 3. Install RMM from the OCI Marketplace (recommended)

The OCI Marketplace has an RMM image that you can use immediately. With this procedure, you get RMM in approximately 15 minutes.


#### Step 1 – Find RackWare in the Marketplace

1. Log in to the OCI Console. At the top right, select the **region** for the RMM.
2. Open the menu. Go to **Marketplace → All Applications**.
3. In the search box, type **RackWare**.

   ![Figure 1 – RackWare listings in the OCI Marketplace](images/i01_marketplace_search.jpg)

   *Figure 1 – RackWare listings in the OCI Marketplace*

   | Listing | Use it when |
   |---|---|
   | RackWare BYOL for Servers/VMs | You bought RackWare licenses from RackWare or from a partner, or you do a trial or a POC. |
   | Migration for Servers/VMs (Paid) | You want to pay with your Oracle Universal Credits. The license is included. |
   | C3 Image - RackWare for Servers/VMs | You install RMM on Compute Cloud@Customer or on Private Cloud Appliance. |
   | Listings with "SWIFT" or "Containers" in the name | Only for Kubernetes and OpenShift containers. This is a different product. This guide does not include it. |


#### Step 2 – Start the instance

1. Open the listing. The listing page has links to the official user guides.
2. At the top right, click **Launch Instance**.

   ![Figure 2 – RackWare BYOL for Servers/VMs listing (version 7.7.6.5)](images/i02_marketplace_listing.jpg)

   *Figure 2 – RackWare BYOL for Servers/VMs listing (version 7.7.6.5)*

3. Select the **compartment**.
4. Keep the default **version**.
5. Read the terms. Select "I have reviewed and accept the Oracle Terms of Use and Publisher terms and conditions".
6. Click **Launch Instance**.

   ![Figure 3 – Select the compartment and version, accept the terms, then click Launch Instance](images/i04_launch_dialog_terms.jpg)

   *Figure 3 – Select the compartment and version, accept the terms, then click Launch Instance*


#### Step 3 – Name, placement and shape

The **Create compute instance** form has five sections: Basic information, Security, Networking, Storage and Review. To go to the subsequent section, click **Next** at the bottom right.

1. Type a clear **name** for the instance, for example `rackware-rmm`.
2. Make sure that **Create in compartment** shows the correct compartment.
3. Select an **availability domain** with capacity for the shape.
4. Under **Shape**, click **Change shape**.
5. Select **VM.Standard.E5.Flex**.
6. Expand the shape. Set **4 OCPU** and **32 GB** memory.
7. Click **Select shape**.

   ![Figure 4 – Instance name and placement](images/i05_create_basic.jpg)

   *Figure 4 – Instance name and placement*

   ![Figure 5 – Recommended shape: 4 OCPU / 32 GB](images/i06_shape.jpg)

   *Figure 5 – Recommended shape: 4 OCPU / 32 GB*


#### Step 4 – Security

1. Do not select **Shielded instance** or **Confidential computing**. RMM operates only with Secure Boot off.

   ![Figure 6 – Keep Shielded instance off](images/i07_security.jpg)

   *Figure 6 – Keep Shielded instance off*


#### Step 5 – Networking and SSH key

1. Select a **VCN and subnet**. RMM must connect from this subnet to your source servers and to the subnet of the target VMs. The connection can be through VPN, FastConnect or the internet.
2. If you will open the web console through the internet, select **Automatically assign public IPv4 address**. If not, connect to the private IP through a VPN.
3. Under **Add SSH keys**, make or upload a key pair.
4. Save the private key. You must have this key to log in to the RMM as user `opc`.

   ![Figure 7 – Select the VCN and subnet for RMM](images/i08_network.jpg)

   *Figure 7 – Select the VCN and subnet for RMM*

   ![Figure 8 – Public IP and SSH key](images/i09_publicip_ssh.jpg)

   *Figure 8 – Public IP and SSH key*


#### Step 6 – Storage

For a migration only, keep the default boot volume. Then go to step 7.

For Disaster Recovery, add a block volume:

1. Click **Attach block volume → Create new volume**.
2. Set a size that is equal to or larger than the used data of the servers with DR protection.
3. Select the attachment type **Paravirtualized**. With this type, the disk shows automatically in the RMM.
4. Keep the new volume empty. In step 9, you add it to the RMM.

You can attach the volume subsequently from the instance page: **Attached block volumes → Attach block volume**.

![Figure 9 – Boot volume and optional block volume for DR](images/i10_storage.jpg)

*Figure 9 – Boot volume and optional block volume for DR*


#### Step 7 – Make the instance

1. Examine the summary. The Security row shows the security features of the image. These features stay off if you did not select them in step 4.
2. Click **Create**. After 2-3 minutes, the instance state is **Running**.
3. Record the public or private IP address of the instance.

   ![Figure 10 – Examine the settings, then click Create](images/i11_review.jpg)

   *Figure 10 – Examine the settings, then click Create*

4. Open the ports from section 2.2. In the OCI Console, go to **Networking → Virtual cloud networks → &lt;your VCN&gt; → Security Lists → &lt;list of the RMM subnet&gt; → Add Ingress Rules**.
5. Add a rule: source CIDR &lt;your IP&gt;/32, IP protocol TCP, destination port 443.
6. Add the same rule for port 22.
7. Make sure that the RMM can connect to the source servers (port 22) and to the target subnet (port 22, and 445 for Windows).


#### Step 8 – Make the web console user (all Marketplace listings)

You must be **root** for all RackWare commands.

1. On macOS or Linux, set the permissions of the key file: `chmod 400 <your-private-key>`.
2. On your PC, type these commands. On the first connection, type **yes** to accept the host key.

   ```bash
   ssh -i <your-private-key> opc@<RMM-IP>
   sudo su -
   useradd admin                      # If the user is there, do only the passwd command
   passwd admin                       # Type the web console password
   ls /root/.ssh/id_rsa.pub || ssh-keygen -t rsa -N "" -f /root/.ssh/id_rsa   # RMM uses this key to connect to your servers
   ```

3. Optional: to update the operating system, type `dnf -y update`. Then reboot the RMM. Do this before section 5.1.

   After `rwadm relicense` in section 5.1, you cannot reboot the RMM until you install the license. Thus, the update and the reboot must occur before section 5.1.

> [!NOTE]
> The users of the web console are Linux users of the RMM. To log in to https://&lt;RMM-IP&gt;, you use the user and the password from this step.


#### Step 9 – Add the DR disk to the RMM (DR only)

Do this step only for DR. If you attached a block volume for DR, add it to the RMM image pool (ZFS):

```bash
lsblk                               # The new empty disk has no partitions (for example sdb)
rwadm zfs configure                 # Type A to add the empty disk, then F (Finish)
rw pool show                        # Shows the pool size and the free space
```

The Dashboard shows the pool size under **Storage & Compute Info → ZFS pool storage**. For example, Figure 11 shows "1.89 GB / 398 GB".


## 4. Alternative: install RMM on a Linux VM

Use this procedure on VMware, Nutanix, OLVM, Azure, GCP, AWS or physical servers. RackWare or your partner gives you the download link for the installer file `rackware-v7.7.x-x86_64.sh`.

1. Make a VM with **Oracle Linux**, **Rocky Linux** or **RHEL 8.x** (minimal installation). Give it 4 vCPU, 32 GB RAM and a 100-150 GB OS disk. For DR, add one more empty disk. Set **Secure Boot** to off.

2. Update the operating system. Then reboot the VM:

   ```bash
   sudo dnf -y update && sudo reboot
   ```

3. After the reboot, install the prerequisites for the kernel that the VM uses:

   ```bash
   # Rocky Linux / RHEL, and Oracle Linux if uname -r does NOT contain "uek"
   sudo dnf -y install wget tar kernel-devel-$(uname -r)
   # Oracle Linux with the UEK kernel (uname -r contains "uek")
   sudo yum -y install wget tar kernel-uek-devel-$(uname -r)
   ```

4. Type these commands to download the installer and start it as root:

   ```bash
   wget -O rackware-v7.7.x-x86_64.sh "<download link from RackWare>"
   chmod +x rackware-v7.7.x-x86_64.sh
   sudo ./rackware-v7.7.x-x86_64.sh
   ```

5. Give these answers to the installer:

   - EULA: accept it.
   - Install the packages and update the firewall (iptables) rules: type **Y**.
   - Rescue ISO: download it **only** if your target is vCenter/OCVS, OLVM, KVM or OpenShift.
   - Log retention: type **30** (days).
   - GUI type: type **L**. This is the standard web console and the default.
   - Type the **admin** web console password and a **database passphrase**. Keep the passphrase in a safe location.
   - At **[A]dd disks / [R]emove / [F]inished**, for DR, type **A**, select the empty disk, then type **F**.
   - At **[A]dd disks / [R]emove / [F]inished**, for a migration only, type **F**. The installer tells you that you did not add a data disk. Type **R** (Resume).
   - Listening interfaces: type **A** (Add), type `all`, then type **F** (Finished).
   - Type your **NTP** server.
   - NAT IP: type **F** (Finished, no NAT).
   - At "Reboot now?", type **N**.

6. Get and install your license (section 5.1). Do not reboot before you install the license.

7. Make sure that the services operate:

   ```bash
   sudo rwadm status all        # All services must show running
   sudo rw rmm show             # Shows the version, roles and license data
   ```

   Open https://&lt;RMM-IP&gt; in a browser. The browser shows the RackWare login page.


## 5. License and access to the web console


### 5.1 Get and install a license (BYOL and manual installations)

Do this procedure for the BYOL listing and for manual installations. For the **Paid** listing, go to section 5.2. Each license file is for one RMM only. Thus each new RMM must have a new license file.

1. On the RMM, as root, make the license "preinstall" file. A manual installation makes this file automatically.

   ```bash
   rwadm relicense            # Type Y
   ls /etc/rackware/rwlicense_preinstall_*
   ```

2. Copy the file to your PC:

   ```bash
   # On the RMM. On a manual installation, replace opc with your login user.
   cp /etc/rackware/rwlicense_preinstall_* /home/opc/ && chown opc /home/opc/rwlicense_preinstall_*
   # On your PC
   scp -i <your-private-key> opc@<RMM-IP>:rwlicense_preinstall_* .
   ```

3. Send the file to **licensing@rackwareinc.com**. Include your company name. For OCI, include your tenancy name and region. For the **2 trial licenses** (30 days), write "trial" in your email.

4. RackWare sends you the license file. Copy the license file from your PC to the RMM with `scp`.

5. Install the license with `rwadm apply-license`. Obey the instructions in the email from RackWare. You can install the license while syncs operate.

6. Examine the **License Details** panel on the Dashboard. The status must be **Valid**. The panel shows the license type (for example Disaster Recovery) and the remaining server count.

   > [!CAUTION]
   > After `rwadm relicense`, do not stop or reboot the RMM until you install the new license. If you do, the old license stops when the RMM starts again.
   >
   > Do not keep the RMM off for more than 8 days. If you do, the license stops.


### 5.2 Open the web console

1. Open **https://&lt;RMM-IP&gt;** in Chrome, Edge or Firefox.
2. Accept the browser warning. The RMM uses a self-signed certificate.
3. Log in as **admin** with your password (section 3 step 8, or the installer in section 4). If you cannot log in, refer to section 10.

   The **Dashboard** shows the number of waves, hosts, images, DR policies, backup policies and failover groups. It shows the jobs of the last 24 hours and the license details. It shows the RMM version and the storage, with the ZFS pool for DR.

   ![Figure 11 – RMM Dashboard (RMM 7.7.6.5, Disaster Recovery license, 398 GB ZFS pool)](images/01_dashboard.jpg)

   *Figure 11 – RMM Dashboard (RMM 7.7.6.5, Disaster Recovery license, 398 GB ZFS pool)*

4. Under **RMM Pre-requisite checklist**, click **Click Here**.
5. Read each item. Each line has a PDF with more information.
6. Select **Yes** for each item, or select **Yes to all**. **Proceed to Add Host(s)** is available only when you select all items.

   ![Figure 12 – The built-in pre-requisite checklist](images/05b_prereq_checklist.jpg)

   *Figure 12 – The built-in pre-requisite checklist*


## 6. Connect RMM to your cloud (Cloud User)

RMM must have permission to make the target VMs. Do these two procedures one time for each cloud account and region:

1. Give the permissions in OCI (section 6.1).
2. Add the credentials in RMM as a **Cloud User** (section 6.2).


### 6.1 Prepare the OCI permissions (do this first)

Select one of these authentication types:

| Authentication type | Use it when |
|---|---|
| Instance principal (Use Metadata) | The RMM operates in OCI. Recommended, because you do not have to manage keys. The tenancy must have identity domains. |
| API key | The RMM is not in OCI, or you want a different OCI user for RMM. |


#### Option A – Instance principal

1. Copy the **OCID of the RMM instance**: **Compute → Instances → rackware-rmm → Instance information → OCID → Copy**.

2. In the search bar of the OCI Console, type **Dynamic groups**. The path is **Identity & Security → Domains → Default → Dynamic groups**.

3. Click **Create dynamic group**. For the name, type **RackWareRMM**.

4. Type this matching rule:

   ```text
   ALL {instance.id = '<OCID of the RMM instance>'}
   ```

5. Go to **Identity & Security → Policies**. Select the **root compartment** (tenancy).

6. Click **Create policy → Show manual editor**. Paste the statements from "Policy statements" below. Replace &lt;target-compartment&gt; with the compartment of the new VMs.


#### Option B – API key

1. Make or select an OCI user. Make a group for it, for example **RackWareAdmins**. Use **Identity & Security → Domains → Default → User management**.

2. On the RMM, as root, make an API key. Show the public key and the fingerprint:

   ```bash
   mkdir -p /root/.oci && cd /root/.oci
   openssl genrsa -out oci_api_key.pem 2048 && chmod go-rwx oci_api_key.pem
   openssl rsa -pubout -in oci_api_key.pem -out oci_api_key_public.pem
   cat oci_api_key_public.pem        # Paste this key in OCI: your user -> API keys -> Add API key
   openssl rsa -pubout -outform DER -in oci_api_key.pem | openssl md5 -c   # Fingerprint
   ```

3. In the OCI Console, open the user. Click **API keys → Add API key → Paste public key**.

4. Record the **user OCID**, the **fingerprint** and the **tenancy OCID** (Profile menu → Tenancy).

5. Make the policy in the root compartment, as in Option A. In the statements, replace `dynamic-group RackWareRMM` with `group RackWareAdmins`.


#### Policy statements

These statements give the minimum permissions for auto-provisioning. The source is the RackWare Cloud Parameters and Operations guide.

```text
Allow dynamic-group RackWareRMM to read instance-images in compartment <target-compartment>
Allow dynamic-group RackWareRMM to manage instances in compartment <target-compartment>
Allow dynamic-group RackWareRMM to inspect vcns in compartment <target-compartment>
Allow dynamic-group RackWareRMM to use subnets in compartment <target-compartment>
Allow dynamic-group RackWareRMM to inspect private-ips in compartment <target-compartment>
Allow dynamic-group RackWareRMM to read public-ips in compartment <target-compartment>
Allow dynamic-group RackWareRMM to use vnics in compartment <target-compartment>
Allow dynamic-group RackWareRMM to inspect vnic-attachments in compartment <target-compartment>
Allow dynamic-group RackWareRMM to inspect compartments in tenancy
```

For servers with more than one disk, add these statements:

```text
Allow dynamic-group RackWareRMM to manage volumes in compartment <target-compartment>
Allow dynamic-group RackWareRMM to manage volume-attachments in compartment <target-compartment>
```

- For a shorter policy, give "manage" for instance-family, volume-family and virtual-network-family in the target compartment. Add "inspect compartments in tenancy". These permissions give more access.
- If the VCN is in a different compartment from the VMs, write the network statements for the network compartment. The network statements are for vcns, subnets, vnics, private-ips and public-ips.
- If your dynamic group or group is not in the **Default** identity domain, write `dynamic-group '<domain-name>'/'RackWareRMM'`.

> [!NOTE]
> If a permission is missing, the autoprovision operation subsequently gives an error, for example "Authorization failed or requested resource not found".


### 6.2 Add the Cloud User in RMM

1. In the left menu, go to **Configuration → Cloud Users**. The page title is "Cloud User".
2. Click **Add Cloud User**.
3. Type a **Name**. Select the **Provider** (OCI in this example). The form shows the fields for that cloud.

   ![Figure 13 – Add Cloud User – OCI fields](images/07_add_cloud_user_oci.jpg)

   *Figure 13 – Add Cloud User – OCI fields*

4. Type or select the values in the fields:

   | Field | Value for OCI |
   |---|---|
   | Use Metadata | Select it for Option A (instance principal). Then the User ID, key, fingerprint and Region fields are not available. Only Tenant ID is necessary. |
   | User ID | Option B: the OCID of the OCI user. |
   | Private Key File | Option B: select **File path on RMM** and type `/root/.oci/oci_api_key.pem`. |
   | Fingerprint | Option B: necessary for API keys. The form does not show an asterisk for this field. |
   | Tenant ID | The tenancy OCID (Profile menu → Tenancy). Necessary for the two options. |
   | Passphrase | Only if your private key has encryption. For the key from Option B, keep it empty. |
   | Region | Option B: the region of the target VMs, for example us-phoenix-1, sa-saopaulo-1, sa-santiago-1, mx-queretaro-1. |
   | Parameter Type | **Name**: you type names (the compartment here, and the VCN and subnet in Autoprovision Config, section 8.3). **ID**: you paste OCIDs. |
   | Compartment Name | The default compartment for the target VMs. For the root compartment, keep it empty. |
   | Certificate | Only for Oracle Private Cloud Appliance (PCA). |

5. Click **Add**. After some seconds, the state of the cloud user is **Ready**.

   ![Figure 14 – The cloud user is Ready](images/02_cloud_users.jpg)

   *Figure 14 – The cloud user is Ready*

> [!NOTE]
> Other clouds use the same procedure. The **Provider** menu shows AWS, Azure, Digital Ocean, Google, Huawei, IBM Cloud VPC, KVM, Linode, OCI, OLVM, OpenShift, vCenter, Zadara and other providers. Each provider has different fields.


## 7. Prepare your source servers


### 7.1 Linux servers

1. On the source server, make a user for RackWare. As an alternative, use a sudo user that you have.

   ```bash
   sudo useradd -m -s /bin/bash rackware
   ```

2. Give the user the sudo rights that RMM must have. On the RMM, show the text for these rights:

   ```bash
   cat /opt/rackware/docs/sudo-config.txt
   ```

3. On the source server, type `sudo visudo`. Paste the text at the end of the file. If your user is not rackware, replace the user name in the text. To make sure that the rights are correct, type `sudo -l -U rackware`. The command shows the commands that the user can use.

4. Copy the RMM public key to the source server. On the RMM, show the key. If the file is not there, make it with the ssh-keygen command from section 3 step 8.

   ```bash
   cat /root/.ssh/id_rsa.pub        # Copy the full line
   ```

5. On the source server, paste the key into the authorized_keys file of the user:

   ```bash
   sudo -u rackware mkdir -p /home/rackware/.ssh
   sudo -u rackware vi /home/rackware/.ssh/authorized_keys   # Paste the key line and save
   sudo chmod 700 /home/rackware/.ssh && sudo chmod 600 /home/rackware/.ssh/authorized_keys
   sudo restorecon -Rv /home/rackware/.ssh                  # Only if SELinux is on
   ```

6. In the cloud firewall of the source server, add a rule for TCP 22 from the RMM IP (section 2.2). If firewalld operates on the source server, add the same rule to the OS firewall:

   ```bash
   sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=<RMM-IP>/32 port port=22 protocol=tcp accept'
   sudo firewall-cmd --reload
   ```

7. Do a test from the RMM. On the first connection, type **yes** to accept the host key. Then the command must show OK. It must not show a password prompt.

   ```bash
   ssh rackware@<source-IP> "sudo -n true && echo OK"
   ```

8. Make sure that these conditions are correct on the source server:

   - Each LVM volume group has 15-20% free space. RMM uses LVM snapshots to get a correct copy of the server.
   - `/tmp` and `/var/tmp` do not have the `noexec` mount option.
   - The antivirus software has an exclusion for `/mnt/rackware`.


### 7.2 Windows servers

1. In an elevated PowerShell, open TCP port 22 on all firewall profiles:

   ```powershell
   netsh advfirewall firewall add rule name=rw-tcp22-in dir=in action=allow protocol=TCP localport=22 profile=any
   ```

2. In the cloud firewall, add a rule for TCP 22 from the RMM IP.

3. Download the RackWare SSH service installer from **https://&lt;RMM-IP&gt;/windows/RWSSHDService_x64.msi**. Accept the certificate warning. If the browser of the server does not let you download the file, download it on your PC. Then copy it to the server.

4. On the RMM, type `cat /root/.ssh/id_rsa.pub`. Copy the full line.

5. Start the MSI installer as administrator.

6. Paste the key into the **RMM SSH Key** field. Keep the user **SYSTEM**, an empty password and port **22**.

7. Do a test from the RMM: type `ssh SYSTEM@<windows-IP>`. Type **yes** to accept the host key. You get a command prompt from the Windows server without a password.

8. Make sure that these conditions are correct on the Windows server:

   - Drive C: has a minimum of 1 GB of free space.
   - Each volume has approximately 15% free space for VSS snapshots.
   - The antivirus software has exclusions for the RackWare processes (rsync.exe, rwattr.exe, rwchangesvc.exe) and folders (C:\Program Files\Rackware-winutil, C:\Windows\Temp\Rackware-winutil).
   - The default system language is English.

> [!NOTE]
> RMM can copy Windows servers in other languages, but one more step is necessary. RackWare Support has the procedure.


## 8. Migrate your first server

The migration has five parts: add the host, examine the target settings, make a wave, start the wave and examine the result. In our test, RMM migrated a Rocky Linux 9 server in Google Cloud (3.6 GB used) to a new OCI instance. The migration time was **7 minutes 38 seconds**.


### 8.1 Add the source server

1. Go to **Hosts → Source**. Click **Add Host → Add Specific Host**. To import many servers from a CSV template, click **Add Hosts in Bulk**.

   ![Figure 15 – Hosts → Source shows your servers (this lab has two servers)](images/03_source_hosts.jpg)

   *Figure 15 – Hosts → Source shows your servers (this lab has two servers)*

2. Type the details of the source server:

   - **Friendly Name**: a name without spaces.
   - **IP Address**: the IP address or the DNS name.
   - **Operating System**: the operating system of the server.
   - **SSH Port**: 22.
   - **Username**: the user from section 7.1. For Windows, keep it empty. The default is SYSTEM.

3. In **Target Config**, open **Target Options**. The default is "Do not set target host now". Select how RMM gets the target VM:

   ![Figure 16 – Target Options](images/04c_add_host_target_options.jpg)

   *Figure 16 – Target Options*

   | Target option | Use it when |
   |---|---|
   | Do not set target host now | You want only to discover and examine the server first. |
   | Set Existing Host as Target | You made the target VM, for example on VMware without API access, or for a DR standby VM. First, add it under **Hosts → Target** (section 8.2). |
   | Autoprovision Target | Recommended. RMM makes the target VM in the cloud for you, with the same size as the source server. |

4. For **Autoprovision Target**, type or select the values in these fields. Always select a **Sync Type**.

   | Field | Value |
   |---|---|
   | Cloud User | The cloud user from section 6. |
   | Target Friendly Name | The name of the new VM. It is optional. If it is empty, RMM makes a name. The name must be different from the names of all other target VMs. |
   | Provisioning Type | **Pre-Provisioning:** RMM makes the target VM at the first sync, when you start the wave. Then RMM keeps it. Use it for migrations and for "hot" DR. **Dynamic Provisioning:** RMM makes the VM only at failover. You pay for the VM only after a failover. **Fast Dynamic Provisioning:** the same as Dynamic Provisioning, but RMM keeps the images on a cloud node. This option can show only after you add a node in **Configuration → Node Management**. Speak to RackWare. |
   | Sync Type | **Direct Sync** for a migration. **Stage 1 and Stage 2** for DR. The options change with the Provisioning Type. With Dynamic Provisioning, only Stage 1 is available. |

5. Click **Add**. RMM connects to the server and gets its data (discovery) in approximately 30 seconds. RMM does not make cloud resources at this time.

   ![Figure 17 – Source host with an auto-provisioned OCI target, Pre-Provisioning and Direct Sync](images/05c_add_host_filled.jpg)

   *Figure 17 – Source host with an auto-provisioned OCI target, Pre-Provisioning and Direct Sync*

6. Close the dialog. In **Hosts → Source**, the **State** column shows **Discovered** in green. If it shows an error, refer to section 10.

   ![Figure 18 – Host Added Successfully](images/06c_add_host_success.jpg)

   *Figure 18 – Host Added Successfully*

   > [!CAUTION]
   > Before you add a server, make sure that its IP address is not in the host list. RMM uses the IP address to identify a source server. If the IP address is in the list, RMM changes that host. It does not add a new host.


### 8.2 Optional: use a VM that you have as the target

Do this procedure only for **Set Existing Host as Target**.

1. Prepare the VM for SSH in the same way as a Linux or Windows source server (section 7).
2. Go to **Hosts → Target → Add Host → Add Specific Host**.
3. Type the name, IP, OS, SSH port and user of the VM. Click **Add**.

The VM then shows in the **Target Host** list of the source host. RMM automatically adds the VMs that it makes with auto-provisioning to **Hosts → Target**.

![Figure 19 – Add a VM that you have under Hosts → Target](images/08b_add_target_host.png)

*Figure 19 – Add a VM that you have under Hosts → Target*


### 8.3 Examine the host and its target settings

1. Click the host name. **Host Details** opens. It shows the discovered hardware, disks, file systems, network and target configuration. To change the target and the sync type subsequently, click **Edit** in **General Info**.

   ![Figure 20 – Host Details: status Discovered, used and total size, CPU and memory](images/08_host_details.jpg)

   *Figure 20 – Host Details: status Discovered, used and total size, CPU and memory*

2. For Autoprovision hosts, open the **Autoprovision Config** tab. Only Autoprovision hosts have this tab.
3. Click **Edit**. Before you start the wave, type values in the necessary fields (red asterisk):

   | Field | Meaning |
   |---|---|
   | Region, AV Domain (necessary) | The location of the new VM. Fault Domain is optional. |
   | Resource Parameter Type | NAME: you select resources by their names. ID: you paste OCIDs. |
   | VCN Name, Subnet Name (necessary) | For each field, first select the compartment of the resource. Then select the name. |
   | Compartment Name | Optional: the compartment of the new VM. If it is empty, RMM uses the compartment of the cloud user. |
   | Shape / OCPUs / Memory | If these fields are empty, RMM selects the shape that is nearest to the source server. Or, set your values. |
   | Use Private IP | No (default): RMM connects to the new VM on its private IP. If RMM cannot connect to the private IP, it uses the public IP. Yes: RMM uses only the private IP. Select Yes when the RMM connects to the target subnet through the VCN, VPN or FastConnect. |
   | Private IP | Optional: a fixed private IP for the new VM. It must be in the selected subnet, and no other device can use it. If it is empty, OCI gives an IP. |
   | No Public IP | No (default): the new VM gets a public IP. Yes: the new VM has only a private IP. |
   | Storage Vault/Key, Provision Disks, NSG, Image Name, Dedicated Host, Capacity Reservation | Optional settings for special configurations. |

   ![Figure 21 – Autoprovision Config for OCI](images/09_autoprovision_config.jpg)

   *Figure 21 – Autoprovision Config for OCI*


### 8.4 Make a wave

1. Go to **Waves**. Click **Add Wave**. You can have other waves in the list. They have no effect on this procedure.
2. Type a **Wave Name**.
3. Select the servers for the wave. Click **Add**.

   ![Figure 22 – Add Wave – select the hosts that you migrate together](images/10_add_wave.jpg)

   *Figure 22 – Add Wave – select the hosts that you migrate together*

> [!NOTE]
> Usually, the servers that must move together are in the same wave, for example all tiers of one application. The **Parallel Count** list at the top of the wave page sets the maximum number of servers that sync at the same time.


### 8.5 Start the migration

The wave page has icon buttons. To see the name of an icon, put the mouse pointer on it.

![Figure 23 – Wave toolbar](images/tb_wave.png)

*Figure 23 – Wave toolbar*

| # | Button (tooltip) |
|---|---|
| 1 | Start Replications: starts the sync of the selected hosts |
| 2 | Restart Replications |
| 3 | Stop Replications |
| 4 | Pause Replications |
| 5 | Add Host: adds hosts to the wave |
| 6 | Move machine(s): moves hosts to a different wave |

1. Open the wave. Select the hosts. Click **Start Replications** (button 1).
2. In the dialog, click **Start**.

   ![Figure 24 – Start the wave](images/11_start_wave_confirm.jpg)

   *Figure 24 – Start the wave*

3. Monitor the progress in the **Status** column. RMM first makes the VM in the cloud (**Autoprovision**). Then RMM copies the data (**Sync Data**).

   ![Figure 25 – Status: Autoprovision – RMM makes the OCI instance](images/12_wave_autoprovision.jpg)

   *Figure 25 – Status: Autoprovision – RMM makes the OCI instance*

   ![Figure 26 – Status: Sync Data – the target VM is there and RMM copies the data](images/13_wave_sync_data.jpg)

   *Figure 26 – Status: Sync Data – the target VM is there and RMM copies the data*

   When the host status is **Successful**, the target VM is a copy of the source server, and it operates. The wave chart is green. The new VM shows in your cloud console.

   ![Figure 27 – The migration is complete: Successful in 07:38 min](images/14_wave_success.jpg)

   *Figure 27 – The migration is complete: Successful in 07:38 min*


### 8.6 Examine the target VM and plan the cutover

![Figure 28 – The migrated server operates in OCI](images/15_oci_instance_running.png)

*Figure 28 – The migrated server operates in OCI*

- **Login:** The target VM is a copy of the source server. Thus the users, passwords and SSH keys are the same as on the source server. The hostname is the same. RMM gets the IP address from the target subnet. Or, RMM uses the fixed **Private IP** from Autoprovision Config (section 8.3).
- **Same IP addresses:** The default is a new IP address with the same hostname. Thus you must update DNS at the cutover. Sometimes the target VM must keep the IP addresses of the source server, for example when the source and target subnets are the same. Then the RMM cannot connect to the source and target servers through the usual routes. This configuration has a special network design: NAT through a RackWare bridge server, or 1:1 NAT on a firewall that you have. You must plan it with RackWare or your partner before the first sync.
- **Tests:** You can do the application tests on the target VM. Each new sync writes over the target VM. Thus the next sync removes the changes that you make on the target VM during tests.

When you want to do the final cutover, do these steps:

1. Some time before the cutover window, open the wave. Click **Start Replications** again. RMM copies only the changes. Thus this sync is fast.
2. Stop the applications on the source server. Then the data does not change.
3. Start the wave again.
4. Stop the source server.
5. Change DNS and the load balancers to the IP address of the target VM.
6. Do your tests.
7. Keep the source server off for some days. Do not delete it. If a problem occurs, you can go back to the source server.

> [!NOTE]
> After the move to a new platform, the customer must manage the operating system and application licenses, for example the Windows activation.


## 9. Disaster Recovery protection for a server


### 9.1 How DR operates

- **Stage 1** copies the source server to an **image** in the RMM ZFS pool (the DR disk). It operates on a schedule: every 5-120 minutes, every 1-24 hours, daily, weekly or **Continuous**. The interval is your **RPO** (recovery point objective). The RPO is the maximum time of data changes that are not in the image.
- **Stage 2** copies the image to the **standby VM** in the DR site or cloud.
- At **failover**, RMM starts the standby VM with the data of the last sync. The RTO (recovery time objective) is usually **15-30 minutes** with a pre-provisioned standby VM. The RTO is longer when RMM makes the VM only at failover. You pay less for this option.
- The RMM gets the data through SSH. The servers with DR protection cannot open connections to the RMM. You can go back to a recovery point from before an attack. This gives protection against ransomware.

| Standby model | RTO | Cost | Host settings |
|---|---|---|---|
| Pre-provisioned (hot or warm) | Lowest | The standby VM is always there | Sync Type: Stage 1 and Stage 2. Target: Autoprovision with Pre-Provisioning, or a VM that you have |
| Dynamic provisioning (cold) | Higher | No VM until failover | Autoprovision with Dynamic Provisioning. Sync Type: Stage 1 only |
| Fast Dynamic provisioning | Medium | Images on a cloud node | Fast Dynamic Provisioning. Node Management is necessary. Speak to RackWare. |


### 9.2 Prepare the host for DR

1. Make sure that the ZFS pool of the RMM has sufficient space for the servers. Examine **Dashboard → ZFS pool storage**, or type `rw pool show`. If there is no ZFS pool, add the DR disk (section 3 steps 6 and 9, or the installer in section 4).

2. Select the standby VM for the host:

   - **New standby VM (recommended):** Set Target Options to **Autoprovision Target** and Provisioning Type to **Pre-Provisioning**. Type a **new** Target Friendly Name. If a target VM has this name, Stage 2 stops with the error RSP_FRIENDLYNAME_EXISTS. Set the DR region and subnet in Autoprovision Config.
   - **A standby VM that you have:** Select **Set Existing Host as Target**. Then select the VM in **Target Host**. You can use all VMs in **Hosts → Target**: VMs that you added (section 8.2) and VMs that RMM made before.

3. Open the host. In **General Info**, click **Edit**.

4. Set **Sync Type** to **Stage 1 and Stage 2**. Set the target from step 2. Click **Save**.

   ![Figure 29 – Host with DR settings (here with a standby VM that you have)](images/28_host_existing_target_staged.png)

   *Figure 29 – Host with DR settings (here with a standby VM that you have)*

> [!NOTE]
> To make the example shorter, this guide uses the OCI VM from section 8 (rocky-guide-demo) as the standby VM. In a customer project, the standby VM is a different VM in the DR region.


### 9.3 Make a DR policy

1. Go to **DR Policy**. Click **Create Policy**.

2. On **Policy Configuration**, type or select the values:

   | Field | Meaning |
   |---|---|
   | Policy Name | A name, for example ERP-DR. |
   | Parallel Sync Count | The number of hosts of the policy that sync at the same time. The default is 1. 0 = no limit. |
   | Policy Start Time | Optional. If it is empty, the policy can start immediately when you set it to On. |
   | Schedule Name | The name of this schedule, for example Every_1_Hour. |
   | Periodicity | By Schedule (daily or weekly at a time), By Frequency, Once or Continuous. |
   | Repeat Unit / Interval | Only for By Frequency: Minutes (5-120) or Hours (1-24), and the interval. |
   | Exclude From / To | Only for By Frequency, optional: a time window when no sync starts, for example business hours. |
   | Sync Profile | Optional. If it is empty, RMM uses the default sync settings of the host. |

3. Click **Next**.

4. Optional: on **Notification Settings**, select "Only When Sync fail" or "When Sync succeed or fail". Type an **Email Subject**. Type the email address. Click **+Add**. The RMM must have a connection to an email server. If you do not receive notifications, speak to RackWare Support.

5. Click **Next**.

6. On **Confirmation**, examine the summary. Click **Create**.

   ![Figure 30 – Policy configuration – a sync each hour](images/20_dr_policy_config.jpg)

   *Figure 30 – Policy configuration – a sync each hour*

   ![Figure 31 – Notification settings](images/21_dr_policy_notify.jpg)

   *Figure 31 – Notification settings*

   ![Figure 32 – Confirmation](images/22_dr_policy_confirm.jpg)

   *Figure 32 – Confirmation*

   ![Figure 33 – The new policy (Off and without hosts)](images/23_dr_policy_list.jpg)

   *Figure 33 – The new policy (Off and without hosts)*


### 9.4 Add hosts to the policy and start the first sync

Click the policy name to open the policy. The page has three tabs: **Applied Host(s)**, **Schedule(s)** and **Notification Settings**. It has three icon buttons:

![Figure 34 – DR policy toolbar](images/tb_drpolicy.png)

*Figure 34 – DR policy toolbar*

| # | Button |
|---|---|
| 1 | Policy On / Off: sets the schedule to on or off |
| 2 | Sync policy to schedule immediately (lightning icon) |
| 3 | Retry failed syncs |

1. On **Applied Host(s)**, click **Add Host → Add Specific Host**.
2. Select the servers. Click **Apply**.

   ![Figure 35 – Add the host to the DR policy](images/25_dr_apply_host.jpg)

   *Figure 35 – Add the host to the DR policy*

   If the list is empty with the message in Figure 36, go back to section 9.2 step 4. The sync type of the host is not Stage 1.

   ![Figure 36 – The message when no host has a Stage 1 sync type](images/24_dr_requires_staged.png)

   *Figure 36 – The message when no host has a Stage 1 sync type*

3. Click the **lightning** button (2).
4. Select **Sync entire policy** (all hosts) or **Sync only selected hosts**.
5. Select the schedule. If necessary, change the **Parallel Sync Count**.
6. Click **Sync Now**. RMM starts the first sync immediately.

   ![Figure 37 – Start the first DR sync immediately](images/26_dr_sync_now.jpg)

   *Figure 37 – Start the first DR sync immediately*

   ![Figure 38 – The DR sync operates](images/27_dr_syncing.jpg)

   *Figure 38 – The DR sync operates*

   ![Figure 39 – The first DR sync is complete: 2 successful runs (Stage 1 and Stage 2), status Idle](images/29_dr_sync_success.jpg)

   *Figure 39 – The first DR sync is complete: 2 successful runs (Stage 1 and Stage 2), status Idle*

   When the sync is completed, **Image Health** and **Target Health** show 100. The **Sync Runs** chart is green.

7. Click **Policy On / Off** (button 1) to set the policy to **On**. Then RMM does the syncs automatically on the schedule.

> [!NOTE]
> If a sync is not successful, the small (i) icon near **Failed** shows the error and the job log file.


### 9.5 Make a failover group

You start a failover from **DR Failover Group**. A failover group contains the hosts that must start together in the DR site. Each host has a **Tier** (boot sequence), for example databases in tier 0, application servers in tier 1 and web servers in tier 2. A host can be in only one group.

1. Go to **DR Failover Group**. Click **Add Failover Group**.
2. Type a **Failover Group Name**.
3. Keep **Host(s) added to DR Policy**. The other options add hosts that are not in a DR policy, or load a CSV file.

   If the list shows "No spare hosts from any DR Policy are available to add", do not click **Add**. The host is not in a DR policy (section 9.4), or it is in a different failover group.

4. Select the hosts. Set the **Tier** of each host.
5. Keep the default **Failover / Fallback Profile**. Click **Add**.
6. To change a tier subsequently, click the edit icon of the host (**Modify Host Configuration**). **Boot Delay** adds a wait time after the host starts, in minutes or hours. Keep 0 unless an application must have more time to start.

   ![Figure 40 – Add Failover Group](images/36_add_failover_group.png)

   *Figure 40 – Add Failover Group*

   ![Figure 41 – Modify Host Configuration: Tier and Boot Delay](images/37_modify_host_tier.png)

   *Figure 41 – Modify Host Configuration: Tier and Boot Delay*

   ![Figure 42 – A failover group with one host: image, target, tier and DR policy](images/31_failover_group_details.jpg)

   *Figure 42 – A failover group with one host: image, target, tier and DR policy*

The failover group page has icon buttons and a **Parallel Sync Count** for failover operations:

![Figure 43 – Failover group toolbar](images/tb_failover.png)

*Figure 43 – Failover group toolbar*

| # | Button |
|---|---|
| 1 | Add Host(s) to the group |
| 2 | Move Host(s) to a different group |
| 3 | Failover |
| 4 | Fallback |
| 5 | Complete Failover |

Each host row has icons for these operations on that host only: modify, failover, fallback, move and remove.


### 9.6 Do a DR test (no effect on production)

1. Set the DR policy to **Off**, or make sure that no sync operates. If a Stage 1 sync operates, the failover is not successful.
2. Make sure that the DR network has no route to the production network. Only the RMM can connect to the two networks. This prevents problems between the test copy and the production server, for example the same hostname or Active Directory.
3. Open the failover group. Click **Failover** (button 3).
4. Select **Entire group** or **Selected hosts**.
5. Do not select **Override Boot Order**. This option does not use the tiers.
6. Select **Test Mode**. Click **Failover**.

   ![Figure 44 – Failover with Test Mode](images/32_failover_test_mode.png)

   *Figure 44 – Failover with Test Mode*

   The production server continues to operate. RMM starts the standby VM with the data of the last sync. You can log in and do the application tests. The next Stage 2 sync writes over the changes that you make during the test.

   ![Figure 45 – Status: (Test) Failed Over](images/33_test_failed_over.jpg)

   *Figure 45 – Status: (Test) Failed Over*

7. When the tests are completed, click **Complete Failover** (button 5). In the dialog, click the button to continue (Figure 46). The test stops, and the group status changes to **Idle**.
8. Set the DR policy to **On** again.

   ![Figure 46 – Stop the test with Complete Failover](images/34_complete_failover_confirm.jpg)

   *Figure 46 – Stop the test with Complete Failover*

   ![Figure 47 – The test is complete and the group is Idle again](images/35_failover_complete_idle.jpg)

   *Figure 47 – The test is complete and the group is Idle again*

> [!NOTE]
> **Complete Failover** has two different effects. After a test failover, it stops the test. After a production failover (not a test), it makes the DR site your production site.

> [!CAUTION]
> After a Test Mode failover, do not use the **Fallback** buttons. RMM cannot do a fallback after a Test Mode failover.


### 9.7 In a disaster: failover and fallback

1. Set the DR policy to **Off**. Make sure that no Stage 1 sync operates.
2. In the failover group, click **Failover**. Do not select **Test Mode**.

   RMM does a last Stage 2 sync. Then RMM starts the hosts tier by tier. A reverse Stage 1 sync starts automatically for the servers in the DR site. This sync uses the same ZFS pool. Thus the pool must have free space.

3. Change DNS and the network to send users to the DR site.
4. Make sure that the original site operates again. The servers must operate, and the RMM must connect to them on TCP 22 (445 for Windows).
5. Click **Fallback**. RMM copies the changes back (reverse Stage 1 and Stage 2). Then RMM starts the original servers.
6. Change DNS back to the original site.
7. Set the DR policy to **On** again.

> [!CAUTION]
> After a production failover (not a test), click **Complete Failover** only if you will not go back to the original site. After **Complete Failover**, you cannot do a fallback.


### 9.8 Stop the DR protection for a server and remove the objects

Remove the objects in this sequence. For each step, use the trash icon of the object.

1. **DR Failover Group:** Remove the host from its group (row icon **Remove Host**).
2. **DR Policy:** Open the policy. Remove the host from **Applied Host(s)**. When the policy has no hosts, delete the policy.
3. **Waves:** Delete the waves that you do not use. When you delete a wave, RMM does not delete its hosts.
4. **Hosts → Target:** Delete the target VMs that you do not use. The dialog has the option **Delete VM**. Then, in the cloud console, make sure that the VM is not there. If necessary, delete the VM in the cloud console.
5. **Hosts → Source:** If you will not sync the source host again, delete it.

> [!NOTE]
> RackWare can tell you if the removal of a host gives its license back to your license pool.


## 10. Troubleshooting

| Symptom | Cause and solution |
|---|---|
| You cannot open the web console or log in | TCP 443 is closed from your PC, the admin user is not there (section 3 step 8), or the RMM has no license. |
| Host discovery is not successful, or RMM shows a password prompt (Linux) | On the RMM, type `ssh rackware@<source-IP> "sudo -n true && echo OK"`. If it does not show OK, examine the permissions of .ssh (700) and authorized_keys (600). Examine the SELinux context (`restorecon`), the sudoers text and the firewalls. |
| Host discovery is not successful (Windows) | Port 22 is closed in a firewall profile or in the cloud firewall. Or RWSSHD does not have the RMM key. Or antivirus software stops the RackWare tools. |
| Sync error with "examine", "deploy" or "noexec" | /tmp or /var/tmp has the noexec option. Remove noexec, or speak to RackWare Support about a different temporary directory. |
| Snapshot or LVM error | The volume group does not have sufficient free space. Add a disk and extend the volume group to 15-20% free space. |
| Autoprovision error "Authorization failed or requested resource not found" | Examine the cloud user state (**Ready**) and the OCI policy statements (section 6.1). Examine the necessary fields in Autoprovision Config and the cloud service limits for the shape. |
| Stage 1 storage error | There is no ZFS pool, or the pool is full. Stage 1 must have a minimum of 5% free space. Add a disk with `rwadm zfs configure`. |
| RSP_FRIENDLYNAME_EXISTS | A target VM has that name. Select a different Target Friendly Name, or use Set Existing Host as Target. |
| The failover is not successful | A Stage 1 sync operated. Set the DR policy to Off. Wait until the sync stops. Then try again. |
| No new syncs after 30 days of a trial | The BYOL trial licenses are for 30 days only. Get a license (section 5.1). |
| The license stopped after the RMM started again | You did `rwadm relicense`, and the RMM started again before you installed the new license. Send an email to licensing@rackwareinc.com. |


### More information

- **History** (left menu): each operation with its status and Job ID. To get a file, click **Export To CSV** or **Generate Report**. The log files are in `/var/log/rackware/` on the RMM.
- **Reports:** DR Summary Report (Auto Generated or User Generated).
- **Documents on the OCI Marketplace listing:** RMM Planning - Deployment - Prerequisite Guide, GUI Operations Guide, RackWare Disaster Recovery, Getting Started for Oracle Marketplace (BYOL).
- **RMM Cloud Parameters and Operations guide:** all cloud parameters and permissions. You can get it from RackWare Support.
- **RackWare Support:** **support@rackwareinc.com**, +1 844 797 8776, or the **Contact Support** button on the Dashboard.
- **Commands file:** this guide has a file with all its commands as plain text, **getting-started-commands.txt**. Use it to copy and paste the commands.


## Appendix – One-page checklist

| # | Task | Done |
|---|---|---|
| 1 | The RMM VM is installed (4 OCPU / 32 GB recommended, Secure Boot off), from the Marketplace or with a manual installation. |  |
| 2 | The ports from section 2.2 are open in the OS and cloud firewalls. |  |
| 3 | The web console user is there (Marketplace). The license operates (Paid, trial or license file). |  |
| 4 | You logged in to https://&lt;RMM-IP&gt; and read the pre-requisite checklist. |  |
| 5 | The OCI permissions are there (dynamic group and policy, or API key, group and policy). The Cloud User is Ready. |  |
| 6 | The source servers are prepared (Linux: user, sudo and key. Windows: RWSSHD). The SSH test from the RMM is successful. |  |
| 7 | The host is Discovered. The necessary fields of Autoprovision Config have values. |  |
| 8 | The wave is Successful. You examined the target VM and planned the cutover. |  |
| 9 | DR: the block volume is attached and added with `rwadm zfs configure`. The host has Stage 1 and Stage 2 and a standby VM. The DR policy is there, the first sync is successful and the policy is On. |  |
| 10 | DR: the failover group is there, and a Test Mode failover is completed. |  |
