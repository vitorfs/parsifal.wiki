Install lxml (python-docx dependency) on low memory server/virtual machine (<1024mb). e.g. Digital Ocean micro instance

    sudo dd if=/dev/zero of=/swapfile bs=1024 count=524288
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile
    sudo swapon /swapfile