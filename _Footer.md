<pre>
 [mahsan@ansible open-ssh-ansible]$ docker ps -a
CONTAINER ID   IMAGE               COMMAND               CREATED              STATUS              PORTS     NAMES
7372fd2491eb   centos-ssh          "/usr/sbin/sshd -D"   About a minute ago   Up About a minute             c03
e9d288e76769   centos-ssh          "/usr/sbin/sshd -D"   About a minute ago   Up About a minute             c02
ed336c9b34e5   centos-ssh          "/usr/sbin/sshd -D"   About a minute ago   Up About a minute             c01
3f7de62292da   nixmsa/ubuntu-ssh   "/usr/sbin/sshd -D"   About a minute ago   Up About a minute   22/tcp    u03
fa800df96ee4   nixmsa/ubuntu-ssh   "/usr/sbin/sshd -D"   About a minute ago   Up About a minute   22/tcp    u02
8b2a7526061d   nixmsa/ubuntu-ssh   "/usr/sbin/sshd -D"   2 minutes ago        Up 2 minutes        22/tcp    u01
[mahsan@ansible open-ssh-ansible]$ docker inspect ed336c9b34e5 | grep -i IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.5",
                    "IPAddress": "172.17.0.5",
[mahsan@ansible open-ssh-ansible]$ docker inspect e9d288e76769 | grep -i IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.6",
                    "IPAddress": "172.17.0.6",
[mahsan@ansible open-ssh-ansible]$ docker inspect 7372fd2491eb | grep -i IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.7",
                    "IPAddress": "172.17.0.7",
[mahsan@ansible open-ssh-ansible]$ docker inspect 8b2a7526061d | grep -i IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAddress": "172.17.0.2",
[mahsan@ansible open-ssh-ansible]$ docker inspect fa800df96ee4 | grep -i IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.3",
                    "IPAddress": "172.17.0.3",
[mahsan@ansible open-ssh-ansible]$ docker inspect 3f7de62292da | grep -i IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.4",
                    "IPAddress": "172.17.0.4",
[mahsan@ansible open-ssh-ansible]$


[mahsan@ansible roles]$ ansible-playbook stack.yml

PLAY [all] *****************************************************************************************************************************************************

TASK [Gathering Facts] *****************************************************************************************************************************************
fatal: [172.17.0.4]: UNREACHABLE! => {"changed": false, "msg": "Failed to connect to the host via ssh: Permission denied (publickey,password).", "unreachable": true}
fatal: [172.17.0.2]: UNREACHABLE! => {"changed": false, "msg": "Failed to connect to the host via ssh: Permission denied (publickey,password).", "unreachable": true}
fatal: [172.17.0.3]: UNREACHABLE! => {"changed": false, "msg": "Failed to connect to the host via ssh: Permission denied (publickey,password).", "unreachable": true}
fatal: [192.168.0.25]: UNREACHABLE! => {"changed": false, "msg": "Failed to connect to the host via ssh: ssh: connect to host 192.168.0.25 port 22: No route to host", "unreachable": true}
ok: [172.17.0.7]
ok: [172.17.0.6]
ok: [172.17.0.5]

TASK [/etc/ansible/roles/Ansible-/openssh-ansible/install-git : Install git] ***********************************************************************************
changed: [172.17.0.6]
changed: [172.17.0.5]
changed: [172.17.0.7]

PLAY RECAP *****************************************************************************************************************************************************
172.17.0.2                 : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.3                 : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.4                 : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.5                 : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.6                 : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.7                 : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
192.168.0.25               : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0

[mahsan@ansible roles]$

[mahsan@ansible roles]$ ansible all -k -m command -a "rpm -qa git" -b --ask-become-pass

SSH password:
BECOME password[defaults to SSH password]:
[WARNING]: Consider using the yum, dnf or zypper module rather than running 'rpm'.  If you need to use command because yum, dnf or zypper is insufficient you
can add 'warn: false' to this command task or set 'command_warnings=False' in ansible.cfg to get rid of this message.
172.17.0.6 | CHANGED | rc=0 >>
git-1.8.3.1-23.el7_8.x86_64
172.17.0.5 | CHANGED | rc=0 >>
git-1.8.3.1-23.el7_8.x86_64
172.17.0.7 | CHANGED | rc=0 >>
git-1.8.3.1-23.el7_8.x86_64


[root@ansible roles]# exit
logout
[mahsan@ansible roles]$ cd /etc/ansible/roles/
[mahsan@ansible roles]$ ansible-playbook stack.yml

PLAY [all] ********************************************************************************************************************************************

TASK [Gathering Facts] ********************************************************************************************************************************
ok: [172.17.0.6]
ok: [172.17.0.5]
ok: [172.17.0.7]

TASK [/etc/ansible/roles/Ansible-/openssh-ansible/install-git : Install git] **************************************************************************
ok: [172.17.0.6]
ok: [172.17.0.7]
ok: [172.17.0.5]

TASK [/etc/ansible/roles/Ansible-/openssh-ansible/apache : install Apache web server] *****************************************************************
changed: [172.17.0.5]
changed: [172.17.0.6]
changed: [172.17.0.7]

PLAY RECAP ********************************************************************************************************************************************
172.17.0.5                 : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.6                 : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
172.17.0.7                 : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

[mahsan@ansible roles]$




</pre>