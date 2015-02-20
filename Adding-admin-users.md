    adduser exampleuser

If should be able to sudo:

    usermod -a -G sudo exampleuser

If should be able to use SSL keys

    cd /home/exampleuser/
    mkdir .ssh
    nano .ssh/authorized_keys
    chown -R example_user:example_user .ssh
    chmod 700 .ssh
    chmod 600 .ssh/authorized_keys

