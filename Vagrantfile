# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  config.vm.define :firewall do |fw|
    fw.vm.box = "bento/ubuntu-22.04"
    fw.vm.network :private_network, ip: "192.168.50.3"
    fw.vm.hostname = "firewall"
  end

  config.vm.define :ftpserver do |ftp|
    ftp.vm.box = "bento/ubuntu-22.04"
    ftp.vm.network :private_network, ip: "192.168.50.2"
    ftp.vm.hostname = "ftpserver"
  end

  config.vm.define :cliente do |cliente|
    cliente.vm.box = "bento/ubuntu-22.04"
    cliente.vm.network :private_network, ip: "192.168.50.4"
    cliente.vm.hostname = "cliente"
  end

end