# Servers

Our group has _two_ servers. They will _always_ run [Debian](https://www.debian.org/) _stable_.

> **DO NOT** install any thing other than Debian stable packages to these computers (e.g., do not mix unstable or new repositories to `apt` sources list). Of course, you can download and install anything in your local/home directory. If in doubt, contact me.


* **UNSAT** (LINUX-N02774)
  * Alienware Aurora, 16 cores, 32 threads, 5.20GHz (12th Gen Intel(R) Core(TM) i9-12900KF), 64GB of RAM.
UNSAT
* **DYNAROARS**
  * Lenovo ThinkStation, 64 cores, 128 threads, 4.3GHz (AMD Ryzen Threadripper PRO 3995WX), 64GB of RAM.

In short, `UNSAT` is faster and has a better `GPU`,  but `DYNAROARS` has more cores. 

# Getting an account



* To get an account on the server, send me a request and your SSH public key
* After your account is created, I will send you information to log in. This includes your username USERNAME and instructions to log in


# Log in ORIGIN

* Do the following on your machine that has the SSH public key you sent me:
  * You can simply type `ssh USERNAME@HOSTNAME -p PORTNUMBER` and you should automatically log in
  * Or, you can add the following to your ~/.ssh/config file

```
Host SomeName
    Hostname HOSTNAME
    Port PORTNUMBER
    User USERNAME
```
After this, you can type `ssh SomeName` from the command line to automatically log in


# Miscs

* You can use an IDE such as `VSCode` to do remote development on these servers (just connect to the server via the builtin remote login method in VSCode). You can also use other editors that support remote development (e.g., `Emacs` + `TRAMP`).
* Do take advantage of the multicores these machine have. Most programming languages support multiprocessing (e.g., `Python`) and can significantly reduce program runtime.