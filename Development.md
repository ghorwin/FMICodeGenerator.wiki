# PyQt5 setup 

## Ubuntu 18.04 

Step 1: **To get UI to load**

        $ sudo apt-get install python-pyqt5

Step 2: **For development**

        $ sudo apt-get install qttools5-dev-tools
        $ sudo apt-get install qttools5.dev  


Step 3: **To get the plugin loader** (have to build PyQt from source)
        
        Select Versions
       
         $ export QT_SELECT=qt5
         $ qmake --version
         $ QMake version 3.1
         $ Using Qt version 5.9.5 in /usr/lib/x86_64-linux-gnu  


Step 4: **Build SIP**

        $ wget https://sourceforge.net/projects/pyqt/files/sip/sip-4.19.8/sip-4.19.8.tar.gz
        $ tar xzvf sip-4.19.8.tar.gz
        $ cd sip-4.19.8
        $ python configure.py
        $ make
        $ sudo make install  


Step 5: **Build PyQt5**

        $ wget https://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.10.1/PyQt5_gpl-5.10.1.tar.gz
        $ tar xzvf PyQt5_gpl-5.10.1.tar.gz
        $ cd PyQt5_gpl-5.10.1
        $ python configure.py
        $ make
        $ sudo make install

