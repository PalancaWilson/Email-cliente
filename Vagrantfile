# -*- mode: ruby -*-
# vi: set ft=ruby :

# RCI, 2025. Docente: joaojdacosta@gmail.com
# RCI, 2025. Aluno: 20211185@isptec.co.ao

Vagrant.configure("2") do |config|

  # Configurações comuns
  config.vm.box = "ubuntu/focal64"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

  # --- SERVER ---
  config.vm.define "server3" do |server|
    server.vm.hostname = "server3"
    server.vm.network "private_network", ip: "192.168.56.10"
  end

  # --- CLIENT ---
  config.vm.define "cliente3" do |client|
    client.vm.hostname = "cliente3"
    client.vm.network "private_network", ip: "192.168.56.11"

    # Provisionamento via shell usando caminho relativo
  
    client.vm.provision "shell", path: "lab/bootstrap-client.sh"
  end

end
