## Ubuntu setup

NodeJS does not support EOL ubuntu releases. Make sure you are on the most recent LTS release or newer.

Master and all slaves:

    sudo curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
    sudo apt install -y nodejs python-dev git wget curl tar build-essential
    sudo npm install pm2 -g
    git clone https://github.com/Danielv123/factorioClusterio.git
    cd factorioClusterio
    curl -o factorio.tar.gz -L https://www.factorio.com/get-download/latest/headless/linux64
    tar -xf factorio.tar.gz
    npm install
    cp config.json.dist config.json
    node ./lib/npmPostinstall.js


downloads and installs nodejs, pm2, git and clusterio. To specify a version, change "latest" in the link to a version number like 0.14.21.

Now you need to edit the `config.json` file. If you skip this step nothing will work.
Pretty much all the blank fields should be filled in, except on the master where a few can be omitted.

* You get the `masterAuthToken` from `secret-api-token.txt` in the master install dir after running the master twice.

* You get your factorio matchmaking token from factorio.com

* The `masterAuthSecret` should never be touched unless you want to invalidate everyones authentication tokens

**Master**

    pm2 start master.js --name master

OR

    node master.js

**Server Host**

To download the mod for all its non vanilla features and items, (optional, but very recommended)

    node client.js manage shared mods add clusterio

To create a new instance (its own save, set of mods and config files)

    node client.js start [instancename]

To launch an instance with pm2

    pm2 start --name [instancename] client.js -- start [instancename]

use `nano config.json` to change settings.

**Ubuntu with Docker**

Clusterio has *very* limited support for using docker.

    sudo docker build -t clusterio --no-cache --force-rm factorioClusterio

	sudo docker run --name master -e MODE=master -p 1234:8080 -d -it --restart=unless-stopped danielvestol/clusterio

	sudo docker run --name slave -e MODE=client -e INSTANCE=world1 -v /srv/clusterio/instances:/factorioClusterio/instances -p 1235:34167 -it --restart=unless-stopped danielvestol/clusterio

The -v flag is used to specify the instance directory. Your instances (save files etc) will be stored there.
