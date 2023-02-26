Servers for our Dynaroars group

# Servers
Our group has /two/ servers. They will /always/ run
GNU/Linux [[https://www.debian.org/][Debian]] /stable/.

> *DO NOT* install any thing other than Debian stable packages to these computers (e.g., do not mix unstable or new repositories to =apt=
sources list). You can download and install anything in your local/home directory. If in doubt, contact me.


- *ALIENWARE* (LINUX-N02774) (lli-debu.me port 7022)
   - Alienware Aurora, 16 cores, 24 threads, 5.20GHz (12th Gen Intel(R) Core(TM) i9-12900KF), 64GB of RAM.
- *DYNAROARS* (lli-debu.me port 5022)
   - Lenovo ThinkStation, 64 cores, 128 threads, 4.3GHz (AMD Ryzen Threadripper PRO 3995WX), 128GB of RAM, Nvidia RTX 3080 Ti.

#  Getting an account
- To get an account on the server, send us a request and your SSH public key (allows for password-less log in)
- After your account is created, we will send you information to log in.
  This includes your username USERNAME and instructions to log in

# Log in

- Do the following on your machine that has the SSH public key you sent
  me:
  - You can simply type =ssh USERNAME@HOSTNAME -p PORTNUMBER= and you
    should automatically log in
  - Or, you can add the following to your =~/.ssh/config= file

```
Host SomeName
    Hostname HOSTNAME
    Port PORTNUMBER
    User USERNAME
```

After this, you can type `ssh SomeName` from the command line to automatically log in (you should not get asked to enter password).

Here's a concrete example

```
Host DYNAROARS
     HostName lli-debu.me
     Port 5022
     User guestz
     IdentityFile ~/.ssh/NAMEKEY
```

Now you can type `ssh ALIENWARE` to log in. Note in this example we use `IdentifyFile` to specify a specific ssh public key.  This is useful if you have lots of public keys.

# Miscs
- You can use an IDE such as `VSCode` to do remote development on these
  servers (just connect to the server via the builtin remote login
  method in VSCode). You can also use other editors that support remote
  development (e.g., `Emac` + `TRAMP`).
- Do take advantage of the multicores these machine have. Most
  programming languages support multiprocessing (e.g., `Python`) and can
  significantly reduce program runtime.

