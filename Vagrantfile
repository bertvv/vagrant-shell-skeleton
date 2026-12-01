# One Vagrantfile to rule them all!
#
# This is a generic Vagrantfile that can be used without modification in
# a variety of situations. Hosts and their properties are specified in
# `vagrant-hosts.yml`. Provisioning is done by a shell script in the directory
# PROVISIONING_SCRIPT_DIR with the same name as the host name.
#
# Author: Bert Van Vreckem <https://github.com/bertvv>
#
# See https://github.com/bertvv/vagrant-shell-skeleton/ for details
#

require 'rbconfig'
require 'yaml'

VAGRANTFILE_API_VERSION = '2'

# set default LC_ALL for all BOXES
ENV["LC_ALL"] = "en_US.UTF-8"

# Directory containing VM provisioning scripts
PROVISIONING_SCRIPT_DIR = 'provisioning/'

# The directory name will be used as a group name in VBox
PROJECT_NAME = '/' + File.basename(Dir.getwd)

# Load VM definitions from the YAML file
hosts = YAML.load_file('vagrant-hosts.yml')

# {{{ Helper functions

# Are we on Windows?
def windows_host?
  Vagrant::Util::Platform.windows?
end

# Set options for the network interface configuration. All values are
# optional, but vm should have a `networks:` key and can include:
# - networks:
#   - ip (default = DHCP)
#   - netmask (default value = 255.255.255.0)
#   - mac
#   - auto_config (if false, Vagrant will not configure this network interface
#   - intnet (if true, an internal network adapter will be created instead of a host-only net)
#   - bridged (if true, vagrant will create a bridged-adapter network adapter for the interface 
#     instead of a host-only adapter). Can be used with optional bridge value.
#   - bridge (adapter that will be chosen for the bridged-adapter network (see bridged).)
#     host-only adapter)
def network_options(network)
  options = {}

  if network.key?('ip')
    options[:ip] = network['ip']
    options[:netmask] = network['netmask'] ||= '255.255.255.0'
  else
    options[:type] = 'dhcp'
  end

  options[:mac] = network['mac'].gsub(/[-:]/, '') if network.key?('mac')
  options[:auto_config] = network['auto_config'] if network.key?('auto_config')
  
  if network.key?('intnet') && network['intnet']
    options[:virtualbox__intnet] =
      network['intnet'].is_a?(String) ? network['intnet'] : true
  end

  options[:bridge] = network['bridge'] if network.key?('bridge')
  options
end

def custom_synced_folders(vm, host)
  return unless host.key?('synced_folders')
  folders = host['synced_folders']

  folders.each do |folder|
    vm.synced_folder folder['src'], folder['dest'], folder['options']
  end
end

# Adds forwarded ports to your Vagrant machine
#
# example:
#  forwarded_ports:
#    - guest: 88
#      host: 8080
def forwarded_ports(vm, host)
  if host.has_key?('forwarded_ports')
    ports = host['forwarded_ports']

    ports.each do |port|
      vm.network "forwarded_port", guest: port['guest'], host: port['host']
    end
  end
end

# }}}

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  hosts.each do |host|
    config.vm.define host['name'] do |node|

      # Raise an error if 'box' is not specified in the host definition
      raise "Missing 'box' for host #{host['name']}" unless host.key?('box')

      # Basic settings
      node.vm.hostname = host['name']
      node.vm.box = host['box']
      node.vm.box_url = host['box_url'] if host.key? 'box_url'
      node.vm.boot_timeout = host['timeout'] if host.key? 'timeout'
      
      # Configure one or more additional network interfaces.
      #
      # Each entry in `networks` becomes one extra network interface.
      # The first VirtualBox adapter remains the Vagrant NAT interface.
      if host.key?('networks') && host['networks'].is_a?(Array)
        host['networks'].each do |network|

          # - bridged (if true, vagrant will create a bridged-adapter network adapter for the interface 
          #   instead of a host-only adapter)

          if network.key?('bridged') && network['bridged']
            node.vm.network :public_network, **network_options(network)
          else
            node.vm.network :private_network, **network_options(network)
          end
        end
      end

      # Use custom login name/password if specified
      node.ssh.username = host['ssh_username'] if host.key? 'ssh_username'
      node.ssh.password = host['ssh_password'] if host.key? 'ssh_password'

      # Set synced folders and port forwarding rules
      custom_synced_folders(node.vm, host)
      forwarded_ports(node.vm, host)

      # Add additional disks to the VM
      if host.key?('disks') && host['disks'].is_a?(Array)
        host['disks'].each do |disk|
          node.vm.disk :disk, name: disk['name'], size: disk['size']
        end
      end

      # VirtualBox-specific settings
      node.vm.provider :virtualbox do |vb|
        vb.name = host['vm_name']
        vb.gui = host['show_gui'] || false
        vb.memory = host['memory'] if host.key? 'memory'
        vb.cpus = host['cpus'] if host.key? 'cpus'

        # WARNING: if the name of the current directory is the same as the
        # host name, this will fail.
        #
        # Moves the VM to a VirtualBox Group
        group = host['group'] || PROJECT_NAME 
        group = '/' + group unless group.start_with?('/')
        vb.customize ['modifyvm', :id, '--groups', group]
      end
            
      # Run provisioning script for the VM, if it exists.
      #
      # Both .ps1 scripts or .sh scripts can be used for provisioning.
      
      provisioning_script = PROVISIONING_SCRIPT_DIR + host['name'] 

      if File.exist?(provisioning_script + '.sh') 
        provisioning_script = provisioning_script + '.sh'
        node.vm.provision 'shell', path: provisioning_script

      elsif File.exist?(provisioning_script + '.ps1')
        provisioning_script = provisioning_script + '.ps1'
        node.vm.provision 'shell', path: provisioning_script
        
      else
        node.vm.post_up_message = "WARNING! No provisioning script found for #{host['name']}"
      end
    end
  end
end

# -*- mode: ruby -*-
# vi: ft=ruby
