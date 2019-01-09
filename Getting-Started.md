Here's a quick getting started:

    git clone https://github.com/noxrepo/pox
    cd pox
    git checkout betta
    cd ext
    git clone https://github.com/MurphyMc/poxdesk
    cd poxdesk
    wget http://downloads.sourceforge.net/qooxdoo/qooxdoo-2.0.2-sdk.zip
    unzip qooxdoo-2.0.2-sdk.zip
    mv qooxdoo-2.0.2-sdk qx
    cd poxdesk
    ./generate.py
    cd ../../..
    ./pox.py samples.pretty_log web messenger messenger.log_service messenger.ajax_transport openflow.of_service poxdesk

(A quick test in May 2014 shows that the above works with the current POX dart and Qooxdoo 3.5 as well.)

Those instructions should work for Windows too if you change some of the forward slashes to backslashes and run the Python programs like `python generate.py` instead of `./generate.py`.

Now you should be able to open a connection to POX's webserver to run POXDesk.  Assuming you're running POX on your local machine, this should be http://127.0.0.1:8000/poxdesk/source/ .

Note: I actually don't remember if you need to download qooxdoo unless you're planning to do development on POXDesk.  I think maybe you don't?  You also may not need to run generate.py.

Note: You might also want to run `openflow.discovery` and `poxdesk.tinytopo` to get the topology viewer working.  You might want to run `poxdesk.terminal` to get the terminal working (won't work in Windows).

Note: If you want to use POXDesk's learning switches (L2LS), you should *not* run a controller-side forwarding component (e.g., `forwarding.l2_learning`).