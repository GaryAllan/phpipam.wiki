
# phpIPAM Tideways/xhprof Profiling

This guide details the steps required to install and configure phpIPAM php profiling using the tideways php module and xhprof web interface. 

   
## Install tideways

Follow the tideways installation instructions https://github.com/tideways/php-profiler-extension/blob/master/README.md

    sudo apt-get install php
    sudo apt-get install nano git
    sudo apt-get install install libcurl4-openssl-dev libpcre3-dev

    cd ~
    git clone https://github.com/tideways/php-profiler-extension.git tideways
    cd ~/tideways
    phpize
    ./configure
    make
    sudo make install

## tideways php module installation




## Configuration
