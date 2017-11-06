
# phpIPAM Tideways/xhprof Profiling

This guide details the steps required to install and configure phpIPAM php profiling using the tideways php module and xhprof web interface. 

## Install tideways php module

Follow the tideways installation instructions https://github.com/tideways/php-profiler-extension/blob/master/README.md

    sudo apt-get update
    sudo apt-get upgrade

    sudo apt-get install php-dev
    sudo apt-get install nano git
    sudo apt-get install libcurl4-openssl-dev libpcre3-dev

    cd ~
    git clone https://github.com/tideways/php-profiler-extension.git tideways
    cd ~/tideways
    phpize
    ./configure
    make
    sudo make install
  
    sudo tee /etc/php/7.0/mods-available/tideways.ini <<EOF
    ; Enable tideways extension module
    extension=tideways.so

    tideways.auto_prepend_library=0
    EOF

    cd /etc/php/7.0/apache2/conf.d/
    sudo ln -s /etc/php/7.0/mods-available/tideways.ini 90-tideways.ini
    cd /etc/php/7.0/cli/conf.d
    sudo ln -s /etc/php/7.0/mods-available/tideways.ini 90-tideways.ini


## Configure xhprof
