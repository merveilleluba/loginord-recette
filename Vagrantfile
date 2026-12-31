# -------------------------------------------
# LogiNord - Environnement de recette
# -------------------------------------------

# ------- Parametres -------
BOX = "bento/debian-12" # l'image du systeme
RESEAU = "192.168.56"   # reseau prive (host-only) du labo
NB_WEB = 2  # nombre de serveur web

# Dimensionnement par rôle
RAM = {"lb" => 512, "web" => 758, "db" => 1024, "mon" => 1536}  # en Mo
CPU = {"lb" => 1, "web" => 1, "db" => 1, "mon" => 1}    # vCPU

# ------- Garde-fou : au-dela de 9 serveurs web, les IP deborderaient sur db01 (.20) -------
raise "NB_WEB compri entre 1 et 9" unless(1..9).include?(NB_WEB)

# ------- Inventaire calcule : nom => {ip, ram} --------
MACHINES = {}
MACHINES["lb01"] = {ip: "#{RESEAU}.10", ram: RAM["lb"], cpu: CPU["lb"] }
(1..NB_WEB).each do |i|
    MACHINES[format("web%02d", i)] = { ip: "#{RESEAU}.#{10 + i}", ram: RAM["web"], cpu: CPU["web"] }
end
MACHINES["db01"]  = { ip: "#{RESEAU}.20", ram: RAM["db"], cpu: CPU["db"] }
MACHINES["mon01"] = { ip: "#{RESEAU}.30", ram: RAM["mon"], cpu: CPU["mon"] }

# --------- Configuration Vagrant ------------
Vagrant.configure("2") do |config|
    config.vm.box = BOX
    config.vm.box_check_update = false
    
    # Reglages communs a tous les VM
    config.vm.provider "virtualbox" do |vb|
        vb.linked_clone = true
    end

    # Une VM par entree de l'inventaire
    MACHINES.each do |nom, params|
        config.vm.define nom do |m|
            m.vm.hostname = nom
            m.vm.network "private_network", ip: params[:ip]
            m.vm.provider "virtualbox" do |vb|
                vb.name = "loginord-#{nom}"
                vb.memory = params[:ram]
            end
        end
    end
end