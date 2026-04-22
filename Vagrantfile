Vagrant.configure("2") do |config|                      #Specify the version of the object “config”;​

    os = "generic/rocky9"
    host_net = "192.168.56"
    
    config.vm.synced_folder '.', '/vagrant', disabled: true
	
	#Configurare FiiPractic-App
	
	config.vm.define :app do |app_config|               #Define the VM object;​
        app_config.vm.provider "virtualbox" do |vb|     #Specify which provider should be used;​
            vb.memory = "2048"
            vb.cpus = 2                                 #Specify the properties of the VM;​
            vb.name = "FiiPractic-App"
        end
        app_config.vm.host_name = 'app.fiipractic.lan'
        app_config.vm.box = "#{os}"
        app_config.vm.network "private_network", ip: "#{host_net}.10"
	app_config.vm.provision "file", source: "~/.ssh/id_rsa.pub", destination: "/tmp/id_rsa.pub"
        app_config.vm.provision "shell", inline: <<-SHELL             #Optionally, we can add a provisioning step.​
            echo "root:fiipractic" | chpasswd
            echo "PasswordAuthentication yes" > /etc/ssh/sshd_config.d/99-vagrant.conf
            echo "PermitRootLogin yes" >> /etc/ssh/sshd_config.d/99-vagrant.conf
	    echo "192.168.56.20 gitlab.fiipractic.lan" >> /etc/hosts
	    mkdir -p /root/.ssh
	    chmod 700 /root/.ssh
            cat /tmp/id_rsa.pub >> /root/.ssh/authorized_keys
            chmod 600 /root/.ssh/authorized_keys
            chown -R root:root /root/.ssh
            systemctl restart sshd
            yum install -y git
            yum install -y wget
            yum install -y vim
        SHELL
    end
	
	#Configurare FiiPractic-GitLab
	
    config.vm.define :gitlab do |gitlab_config|
        gitlab_config.vm.provider "virtualbox" do |gvb|
            gvb.memory = "4096"
            gvb.cpus = 4
            gvb.name = "FiiPractic-GitLab"
        end
        gitlab_config.vm.host_name = "gitlab.fiipractic.lan"
        gitlab_config.vm.box = "#{os}"
        gitlab_config.vm.network "private_network", ip: "#{host_net}.20"
        gitlab_config.vm.disk :disk, size: "30GB", primary: true
	gitlab_config.vm.provision "file", source: "~/.ssh/id_rsa.pub", destination: "/tmp/id_rsa.pub"
        gitlab_config.vm.provision "shell", inline: <<-SHELL             #Optionally, we can add a provisioning step.​
            echo "root:fiipractic" | chpasswd
            echo "PasswordAuthentication yes" > /etc/ssh/sshd_config.d/99-vagrant.conf
            echo "PermitRootLogin yes" >> /etc/ssh/sshd_config.d/99-vagrant.conf
	    echo "192.168.56.10 app.fiipractic.lan" >> /etc/hosts
            mkdir -p /root/.ssh
	    chmod 700 /root/.ssh
            cat /tmp/id_rsa.pub >> /root/.ssh/authorized_keys
            chmod 600 /root/.ssh/authorized_keys
            chown -R root:root /root/.ssh
            systemctl restart sshd
            yum install -y git
            yum install -y wget
            yum install -y vim
        SHELL
	end
end


