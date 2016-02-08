### Symfony Dependency Injection
http://symfony.com/doc/current/components/dependency_injection/introduction.html

### Vagrant
 - Vagrantfiles and How Vagrants are Built
 - Relationship between the Host Machine and the Vagrants
 - Scripting your Vagrants

#### Vagrantfile
The "Vagrantfile" file contains the instructions for Vagrant about how to build your new virtual machine. Vagrantfiles are programmed in Ruby, but you generally will use a very large amount of Vagrant-specific functions, keeping the Ruby minimal. All the Ruby I needed was within this very quick [quickstart guide](https://www.ruby-lang.org/en/documentation/quickstart/) that Ruby-lang provides.

There are a number of common configuration variables and functions that you will use.

##### Multiple Machines with a single Vagrantfile
Vagrant allows for you to create multiple different machines from a single Vagrantfile using `config.vm.define`. More information on that can be found here: https://www.vagrantup.com/docs/multi-machine/

##### Shell Provisioner (Running shell scripts)
For some simple setup of your boxes, you can directly write shell scripts that Vagrant will use. It will SSH into your VM and then run the shell script on your behalf - nice and easy! The documÂentation link on this can be found here: https://www.vagrantup.com/docs/provisioning/shell.html

Example (doesn't have to be within a function):
```
def put_vagrant_keypair_in_place(private_key, public_key)
    $script = <<-SHELL
      if [ $HOSTNAME = "tool1" ]; then
        echo "#{private_key}" > /root/.ssh/id_rsa
      else
        echo "#{public_key}" >> /root/.ssh/vagrant_authorized_keys
      fi
    SHELL
    config.vm.provision "shell", inline: $script
end
```

### Jenkins

### Debian Packages

### Ansible
**Ansible Best Practices:** http://docs.ansible.com/ansible/playbooks_best_practices.html
Largely the above link talks all about the "Roles" setup, but since that is also what we are largely using at WPE, that article is very useful.

Some quick, useful commands:
```
# confirm what task names would be run if I ran this command and said "just ntp tasks"
ansible-playbook -i production webservers.yml --tags ntp --list-tasks

# confirm what hostnames might be communicated with if I said "limit to boston"
ansible-playbook -i production webservers.yml --limit boston --list-hosts
```
