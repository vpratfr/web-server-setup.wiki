    adduser exampleuser

If should be able to sudo:

    usermod -a -G sudo exampleuser

If should be able to use SSL keys

    su exampleuser
    mkdir .ssh
    nano .ssh/authorized_keys
    chmod 700 .ssh
    chmod 600 .ssh/authorized_keys
    exit

