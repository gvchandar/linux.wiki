**Make Linux Ready**

**Install basic tools**

yum install -y yum-utils net-tools sysstat nmap

systemctl start sysstat.service

systemctl enable sysstat.service


**Install Terraform**

yum-config-manager     --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo

yum -y install terraform

**Install Docker**

yum-config-manager  --add-repo     https://download.docker.com/linux/centos/docker-ce.repo

yum-config-manager  --enable docker-ce-nightly

yum install docker-ce docker-ce-cli containerd.io





