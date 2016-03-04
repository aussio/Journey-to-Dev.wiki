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

##### Variables
When reading random Playbooks, it seems as though Ansible variables are magically used all over the place. this is largely because Ansible does slurp in variable from a variety of locations.
- **group_vars** and **host_vars**
    - **Documentation**: http://docs.ansible.com/ansible/intro_inventory.html
    - **group_vars** are automatically pulled from the `group_vars` directory. These variables are set up within filenames that are the same as your inventory groups. Each group then has access to all variables within the group_vars for its groups.
    - **host_vars** are the same idea as group_vars, except that they apply to the hostname specifically, so they are much narrower in scope. These are automatically pulled from the `host_vars` directory.
- **private_vars**
    - **private_vars** is a convention we use to gain access to secrets. We pull in these .yml files from a secure location, and then use `include_vars` to appropriately include the private_vars relevant. In general, within the group_vars, we set up where within the `private_vars` folder we should grab our necessary set of secrets.
- **Gathering Facts**
    - **Documentation**: http://docs.ansible.com/ansible/playbooks_variables.html#information-discovered-from-systems-facts
    - The last set of variables that Ansible automatically makes available are those it gains from its Gathering Facts step.
    - These variable are not set, but rather discovered. They are discovered by Ansible automatically from the system that Ansible is running its playbooks on.
    - These variables' names are all prefixed with `ansible_`.

##### Variable Debugging
To debug a what a particular variable's value is at any given time, you can add code within the playbook in question like the following:
```
- name: Austin Debug Task
  debug: var=group_names
  tags: austin_debug
```
Then on that host, run the following ansible command to run just the tags for your debug task (usually as part of the pretasks if this is added within a large playbook file):
```
ansible-playbook -i INVENTORY_FILE PLAYBOOK -t TAG -l HOST_TO_LIMIT_TO
```
