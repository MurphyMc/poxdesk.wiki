Here's a quick getting started:

    git clone https://github.com/noxrepo/pox
    cd pox
    git checkout betta
    cd ext
    git clone https://github.com/MurphyMc/poxdesk
    cd poxdesk
    wget http://downloads.sourceforge.net/qooxdoo/qooxdoo-2.0.1-sdk.zip
    unzip qooxdoo-2.0.1-sdk.zip
    mv qooxdoo-2.0.1-sdk qx
    cd ../..
    ./pox.py samples.pretty_log web messenger messenger.log_service messenger.ajax_transport openflow.of_service openflow.webservice poxdesk

(I actually don't remember if you need to download qooxdoo if you don't want to do development on POXDesk)

You might also want to run openflow.discovery and poxdesk.tinytopo to get the topology viewer working.