Vagrant.configure("2") do |config|

  # pfSense box (community box pro VirtualBox)
  config.vm.box = "generic/freebsd14"

  config.vm.hostname = "pfsense-box"

  # WAN – NAT (internet)
  config.vm.network "public_network",
    bridge: nil,
    auto_config: false

  # LAN – Internal Network (pro Zabbix)
  config.vm.network "private_network",
    ip: "192.168.1.1",
    virtualbox__intnet: "intnet",
    auto_config: false

  config.vm.provider "virtualbox" do |vb|
    vb.name = "pfsense-box"
    vb.memory = 2048
    vb.cpus = 2

    # pfSense potřebuje promiskuitní mód
    vb.customize ["modifyvm", :id, "--nicpromisc2", "allow-all"]

    # Doporučený typ síťové karty
    vb.customize ["modifyvm", :id, "--nictype1", "82540EM"]
    vb.customize ["modifyvm", :id, "--nictype2", "82540EM"]
  end

end