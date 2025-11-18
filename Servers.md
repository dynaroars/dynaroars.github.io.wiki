# 🖥️ Servers for Dynaroars Lab

## Server Specs

Our ROARS [lab](https://roars.dev) has **four** servers ([pictures](#pictures)). They run Linux (typically 
GNU/Linux [Debian](https://www.debian.org) **Stable**).

1. :bubble_tea: **Boba**
   - [NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/)
   - CPU: NVidia GB10 Chip, 20 core Arm (10 Cortex-X925 + 10 Cortex-A725 Arm)
   - Unified Memory/Graphic: 128GB RAM
   > This system is ideal for AI-based projects, e.g., generative LLMs

1. :sushi: **Sushi**

   - Lenovo ThinkStation P620
     - CPU: 64 cores, 128 threads, 4.3GHz (AMD Ryzen Threadripper PRO 3995WX)
     - Graphic: Nvidia RTX 5090 RTX 24GB RAM
     - Memory: 128GB RAM
   > This system is ideal for projects that can leverage many cores and specialized GPU.   
   
1. :pizza: **Pizza**

   - Custom built
     - CPU: 32 cores, 64 threads, 3.6GHz (AMD Ryzen Threadripper PRO 5975WX)
     - Graphic: 2x Nvidia RTX 4090 24GB RAM
     - Memory: 128GB RAM
   > This system is ideal for projects that can leverage many cores and specialized GPU.   

1. :taco: **Taco**

   - Alienware Aurora
     - CPU: 16 cores, 24 threads, 5.20GHz (Intel 12th Gen Core i9-12900KF)
     - Graphic: Nvidia RTX 3080 Ti 12GB RAM
     - Memory: 64GB RAM
   > This system is ideal for experiments that need very fast CPU (but not lots of core) and fast GPU.

## ⚠️ IMPORTANT

>  🛑 **DO NOT** install any thing other than Debian stable packages to these computers (e.g., **do not mix unstable or new repositories** to `apt`
sources list). You can download and install anything in your home (local) directory. If in doubt, contact us.

## Getting an account

- To get an account on the server, send a request and your **SSH public key** (for _password-less_ log in)


## Log in

- Do the following on your machine that has the SSH public key you sent:
  - You can simply type `ssh USERNAME@HOSTNAME -p PORTNUMBER` and you
    should automatically log in
  - Or, you can add the following to your `~/.ssh/config` file

    ``` txt
    Host SomeName
        Hostname HOSTNAME
        Port PORTNUMBER
        User USERNAME
    ```

    - After this, you can type `ssh SomeName` from the command line to automatically log in (you should not get asked to enter password).

    - Here's an example

        ``` txt
        Host SUSHI
            HostName HOSTNAME
            Port PORTNUMBER
            User USERNAME
            # IdentityFile ~/.ssh/NAMEKEY   # Optional, use a specific private key (if you sent us a non-default public key)
        ```

        Now you can type `ssh SUSHI` to log in. Note in this example we use `IdentifyFile` to specify a specific `ssh` public key.  This is useful if you have lots of public keys.

## Useful stuff

### Copying files to the server

If you have added the server to your ssh config as above, then you can simply use the following command to copy stuff to your home directory:

``` sh
scp <local_file> SUSHI:~
```

If you do not wish to add the server to your ssh config, use the command below (the ```-P``` flag is **case-sensitive**!):

``` sh
scp -P <port_number>  <local_file> <you_username>@lli-debu.me
```

### Others

1. Once you have an account and password, you can add a new SSH public key to your account by running:
    ```
    cat ~/.ssh/id_rsa.pub | ssh username@host 'cat >> ~/.ssh/authorized_keys' 
    ```
1. You can use an IDE such as `VSCode` to do remote development on these servers (just connect to the server via the builtin remote login method in VSCode). You can also use other editors that support remote development (e.g., `Emac` + `TRAMP`).
1. Do take advantage of the multicores these machine have. Most programming languages support multiprocessing (e.g., `Python`) and can significantly reduce program runtime.
1. Periodically check `top` and `htop` to make sure **you** are not taking too much CPU or memory.
1. Periodically check `/var/tmp` or `/tmp/` to make sure **you** are not taking too much space there.


## Pictures

|![DYNAROARS](files/dynaroars.jpeg)|
|:--:|
|:sushi: **Sushi**|
|![DYNAROARS](files/sushi-fan.jpg)|
|:sushi: **Sushi Cooling System**|
|![PIZZABOX](files/pizzabox.jpg)|
|:pizza: **Pizza**|
