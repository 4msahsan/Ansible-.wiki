Azure  Create VM using Ansible Playbook
<pre>




ahsan@Azure:~$ cat main
- name: Create Azure VM
  hosts: localhost
  connection: local
  tasks:
  - name: Create resource group
    azure_rm_resourcegroup:
      name: myResourceGroup
      location: westus3
  - name: Create virtual network
    azure_rm_virtualnetwork:
      resource_group: myResourceGroup
      name: myVnet
      address_prefixes: "10.0.0.0/16"
  - name: Add subnet
    azure_rm_subnet:
      resource_group: myResourceGroup
      name: mySubnet
      address_prefix: "10.0.1.0/24"
      virtual_network: myVnet
  - name: Create public IP address
    azure_rm_publicipaddress:
      resource_group: myResourceGroup
      allocation_method: Static
      name: myPublicIP
    register: output_ip_address
  - name: Public IP of VM
    debug:
      msg: "The public IP is {{ output_ip_address.state.ip_address }}."
  - name: Create Network Security Group that allows SSH
    azure_rm_securitygroup:
      resource_group: myResourceGroup
      name: myNetworkSecurityGroup
      rules:
        - name: SSH
          protocol: Tcp
          destination_port_range: 22
          access: Allow
          priority: 1001
          direction: Inbound
  - name: Create virtual network interface card
    azure_rm_networkinterface:
      resource_group: myResourceGroup
      name: myNIC
      virtual_network: myVnet
      subnet: mySubnet
      public_ip_name: myPublicIP
      security_group: myNetworkSecurityGroup
  - name: Create VM
    azure_rm_virtualmachine:
      resource_group: myResourceGroup
      name: myVM
      vm_size: Standard_DS1_v2
      admin_username: azureuser
      ssh_password_enabled: false
      ssh_public_keys:
        - path: /home/azureuser/.ssh/authorized_keys
          key_data: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQCiV7fX1YadoFImPIRknuIW04PFbyRo+S23eFOKwkB7ZA6TCeheZUkx2+uNs3XZrOw8EJNzxetaolglA1WXdcosXRs8Nq3X+5XgWaYc6RQVYX6zO2F8XNvekxq2eAJCXZtg3tsyV8Hxr6w9b6y/EglrdECXjMMG16Le9aqG5wx79+LbxGUIHKUHhc/uO8u4vLfbBPm0r3SKvJXPAjC/IkPm+6mmVv275yAgw15BXGFSiSJ/nvaQXI9xsazT8XghChkLZsoHwv612MVjz2G7oEUsyoGopHOJozQ16VguPBbDmATxmbAgtQRZfDL/G8RwzQmq3RENviruy/LbrAJGD7a0xD2Z+FfRxwopal3Da7xmeEsr/F31HXTCtAQOnA0jSOGGZjROoFezzqyRM0XvbXEIUJmJWuIR+C/qogbGOV5FCiiK8YFjcqec++xRO36ImxuVw13JzH2i0XnPMF6Ui5NpIOpYXh2NmMmHEQyD+F4EaDDjOdKKREMUCHxaCPS5aXqiZE9AjWBHLqlkGyD1c7kiCTgGhjxY2TzotwVJWRLhxclxVadYj9OcExC9zYTuHaCpciWAVUHo1+Ojzdw7D+iwpF+4DiguiFGqGvbwOT3tqQM4XedwdzEV+Rj3M8Hem8Ik7tPPckQ4/Tln9pQ8Za72ghIOR7xyPh1fgTHD8TPe0Q== ahsan@cc-a0a686f2-5cd86d897c-bxglz"
      network_interfaces: myNIC
      image:
        offer: CentOS
        publisher: OpenLogic
        sku: '7.5'
        version: latest
ahsan@Azure:~$ 




hsan@Azure:~$ ssh-keygen -m PEM -t rsa -b 4096
Generating public/private rsa key pair.
Enter file in which to save the key (/home/ahsan/.ssh/id_rsa): 
Created directory '/home/ahsan/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/ahsan/.ssh/id_rsa.
Your public key has been saved in /home/ahsan/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:u73EZU6B490nNRdkZaNRFHZr3jVcudqTQmkrlfrTnl0 ahsan@cc-a0a686f2-5cd86d897c-bxglz
The key's randomart image is:
+---[RSA 4096]----+
|             .+XO|
|           .  *o*|
|          o ..o*=|
|         . o Ooo*|
|        S . X *.+|
|         o B + * |
|        . o + o E|
|         +   o .+|
|        . o.  oo.|
+----[SHA256]-----+
ahsan@Azure:~$ ls -ltr
total 0
lrwxrwxrwx 1 ahsan ahsan 22 Aug  8 18:43 clouddrive -> /usr/csuser/clouddrive
ahsan@Azure:~$ ls -la
total 40
drwxr-xr-x 4 ahsan ahsan 4096 Aug  8 18:43 .
drwxrwxrwx 3 root  root  4096 Aug  8 18:42 ..
drwx------ 5 ahsan ahsan 4096 Aug  8 18:43 .azure
-rw------- 1 ahsan ahsan   41 Aug  8 18:43 .bash_history
-rw-r--r-- 1 ahsan ahsan  220 Apr 18  2019 .bash_logout
-rw-r--r-- 1 ahsan ahsan 3812 Aug  8 18:43 .bashrc
lrwxrwxrwx 1 ahsan ahsan   22 Aug  8 18:43 clouddrive -> /usr/csuser/clouddrive
-rw-r--r-- 1 ahsan ahsan  807 Apr 18  2019 .profile
drwx------ 2 ahsan ahsan 4096 Aug  8 18:43 .ssh
-rw-r--r-- 1 ahsan ahsan   42 Aug  8 18:43 .tmux.conf
-rw-r--r-- 1 ahsan ahsan  100 Jul 12 16:04 .vimrc
ahsan@Azure:~$ cd .ssh/
ahsan@Azure:~/.ssh$ ll
total 16K
drwx------ 2 ahsan ahsan 4.0K Aug  8 18:43 ./
drwxr-xr-x 4 ahsan ahsan 4.0K Aug  8 18:43 ../
-rw------- 1 ahsan ahsan 3.2K Aug  8 18:43 id_rsa
-rw-r--r-- 1 ahsan ahsan  760 Aug  8 18:43 id_rsa.pub
ahsan@Azure:~/.ssh$ pwd
/home/ahsan/.ssh
ahsan@Azure:~/.ssh$ ll
total 16K
drwx------ 2 ahsan ahsan 4.0K Aug  8 18:43 ./
drwxr-xr-x 4 ahsan ahsan 4.0K Aug  8 18:43 ../
-rw------- 1 ahsan ahsan 3.2K Aug  8 18:43 id_rsa
-rw-r--r-- 1 ahsan ahsan  760 Aug  8 18:43 id_rsa.pub
ahsan@Azure:~/.ssh$ cd
ahsan@Azure:~$ pwd
/home/ahsan
ahsan@Azure:~$ ll
total 40K
drwxr-xr-x 4 ahsan ahsan 4.0K Aug  8 18:43 ./
drwxrwxrwx 3 root  root  4.0K Aug  8 18:42 ../
drwx------ 5 ahsan ahsan 4.0K Aug  8 18:43 .azure/
-rw------- 1 ahsan ahsan   74 Aug  8 18:45 .bash_history
-rw-r--r-- 1 ahsan ahsan  220 Apr 18  2019 .bash_logout
-rw-r--r-- 1 ahsan ahsan 3.8K Aug  8 18:43 .bashrc
lrwxrwxrwx 1 ahsan ahsan   22 Aug  8 18:43 clouddrive -> /usr/csuser/clouddrive/
-rw-r--r-- 1 ahsan ahsan  807 Apr 18  2019 .profile
drwx------ 2 ahsan ahsan 4.0K Aug  8 18:43 .ssh/
-rw-r--r-- 1 ahsan ahsan   42 Aug  8 18:43 .tmux.conf
-rw-r--r-- 1 ahsan ahsan  100 Jul 12 16:04 .vimrc
ahsan@Azure:~$ mkdir msa
ahsan@Azure:~$ vim main
ahsan@Azure:~$ cd .ssh/
ahsan@Azure:~/.ssh$ ll
total 16K
drwx------ 2 ahsan ahsan 4.0K Aug  8 18:43 ./
drwxr-xr-x 5 ahsan ahsan 4.0K Aug  8 18:47 ../
-rw------- 1 ahsan ahsan 3.2K Aug  8 18:43 id_rsa
-rw-r--r-- 1 ahsan ahsan  760 Aug  8 18:43 id_rsa.pub
ahsan@Azure:~/.ssh$ cat id_rsa.pub 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQCiV7fX1YadoFImPIRknuIW04PFbyRo+S23eFOKwkB7ZA6TCeheZUkx2+uNs3XZrOw8EJNzxetaolglA1WXdcosXRs8Nq3X+5XgWaYc6RQVYX6zO2F8XNvekxq2eAJCXZtg3tsyV8Hxr6w9b6y/EglrdECXjMMG16Le9aqG5wx79+LbxGUIHKUHhc/uO8u4vLfbBPm0r3SKvJXPAjC/IkPm+6mmVv275yAgw15BXGFSiSJ/nvaQXI9xsazT8XghChkLZsoHwv612MVjz2G7oEUsyoGopHOJozQ16VguPBbDmATxmbAgtQRZfDL/G8RwzQmq3RENviruy/LbrAJGD7a0xD2Z+FfRxwopal3Da7xmeEsr/F31HXTCtAQOnA0jSOGGZjROoFezzqyRM0XvbXEIUJmJWuIR+C/qogbGOV5FCiiK8YFjcqec++xRO36ImxuVw13JzH2i0XnPMF6Ui5NpIOpYXh2NmMmHEQyD+F4EaDDjOdKKREMUCHxaCPS5aXqiZE9AjWBHLqlkGyD1c7kiCTgGhjxY2TzotwVJWRLhxclxVadYj9OcExC9zYTuHaCpciWAVUHo1+Ojzdw7D+iwpF+4DiguiFGqGvbwOT3tqQM4XedwdzEV+Rj3M8Hem8Ik7tPPckQ4/Tln9pQ8Za72ghIOR7xyPh1fgTHD8TPe0Q== ahsan@cc-a0a686f2-5cd86d897c-bxglz
ahsan@Azure:~/.ssh$ vim main
ahsan@Azure:~/.ssh$ cd
ahsan@Azure:~$ vim main
ahsan@Azure:~$ ansible-playbook main 
[DEPRECATION WARNING]: Ansible will require Python 3.8 or newer on the controller starting with Ansible 2.12. Current version: 3.7.3 (default, Jan 22 2021, 20:04:44) [GCC 8.3.0]. This feature will be
 removed from ansible-core in version 2.12. Deprecation warnings can be disabled by setting deprecation_warnings=False in ansible.cfg.
[WARNING]: No inventory was parsed, only implicit localhost is available
[WARNING]: provided hosts list is empty, only localhost is available. Note that the implicit localhost does not match 'all'

PLAY [Create Azure VM] *********************************************************************************************************************************************************************************

TASK [Gathering Facts] *********************************************************************************************************************************************************************************
ok: [localhost]

TASK [Create resource group] ***************************************************************************************************************************************************************************
ok: [localhost]

TASK [Create virtual network] **************************************************************************************************************************************************************************
changed: [localhost]

TASK [Add subnet] **************************************************************************************************************************************************************************************
changed: [localhost]

TASK [Create public IP address] ************************************************************************************************************************************************************************
changed: [localhost]

TASK [Public IP of VM] *********************************************************************************************************************************************************************************
ok: [localhost] => {
    "msg": "The public IP is 20.118.131.68."
}

TASK [Create Network Security Group that allows SSH] ***************************************************************************************************************************************************
changed: [localhost]

TASK [Create virtual network interface card] ***********************************************************************************************************************************************************
[DEPRECATION WARNING]: Setting ip_configuration flatten is deprecated and will be removed. Using ip_configurations list to define the ip configuration. This feature will be removed in version [2, 9].
 Deprecation warnings can be disabled by setting deprecation_warnings=False in ansible.cfg.
changed: [localhost]

TASK [Create VM] ***************************************************************************************************************************************************************************************
changed: [localhost]

PLAY RECAP *********************************************************************************************************************************************************************************************
localhost                  : ok=9    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

ahsan@Azure:~$ 



***
Requesting a Cloud Shell.Succeeded. 
Connecting terminal...

ahsan@Azure:~$ az vm list -d -o table --query "[?name=='myVM']"
Name    Location    ProvisioningState    VmId                                  TimeCreated                       PowerState    PublicIps      Fqdns    PrivateIps    MacAddresses       ResourceGroup
------  ----------  -------------------  ------------------------------------  --------------------------------  ------------  -------------  -------  ------------  -----------------  ---------------
myVM    westus3     Succeeded            2c977161-5390-45c2-874a-bf53681eb744  2022-08-08T18:51:59.288636+00:00  VM running    20.118.131.68           10.0.1.4      60-45-BD-AE-3D-C8  MYRESOURCEGROUP
ahsan@Azure:~$ 

***
myVM    westus3     Succeeded            2c977161-5390-45c2-874a-bf53681eb744  2022-08-08T18:51:59.288636+00:00  VM running    20.118.131.68           10.0.1.4      60-45-BD-AE-3D-C8  MYRESOURCEGROUP
ahsan@Azure:~$ id
uid=9527(ahsan) gid=9527(ahsan) groups=9527(ahsan)
ahsan@Azure:~$ ssh azureuser@20.118.131.68 -i  /home/azureuser/.ssh/authorized_keys/id_rsa
Warning: Identity file /home/azureuser/.ssh/authorized_keys/id_rsa not accessible: No such file or directory.
The authenticity of host '20.118.131.68 (20.118.131.68)' can't be established.
ECDSA key fingerprint is SHA256:CZkJl92Vxft/AziMFghdVfwDPR6RfQgogKh3yhkpPVs.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '20.118.131.68' (ECDSA) to the list of known hosts.
[azureuser@myVM ~]$ hostname
myVM
[azureuser@myVM ~]$ 

**


</pre>

