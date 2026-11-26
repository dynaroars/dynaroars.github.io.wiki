# 🖥️ Servers for Dynaroars Lab

## Server Specs

Our ROARS [lab](https://roars.dev) has **four** servers ([pictures](#pictures)).

1. :bubble_tea: **Boba**: ideal for AI-based projects, e.g., generative LLMs
   - [NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/)
   - CPU: NVidia GB10 Chip, 20 core Arm (10 Cortex-X925 + 10 Cortex-A725 Arm)
   - Unified Memory/Graphic: 128GB RAM
   - OS: NVIDIA DGX OS (based on Ubuntu LTS)

1. :pizza: **Pizza**: ideal for projects that can leverage many cores and specialized GPU
   - Custom built
   - CPU: 32 cores, 64 threads, 3.6GHz (AMD Ryzen Threadripper PRO 5975WX)
   - GPU: 2x Nvidia RTX 4090 24GB RAM
   - Memory: 128GB RAM
   - OS: Debian Stable

1. :sushi: **Sushi**: high-performance workstation
   - Lenovo ThinkStation P620
   - CPU: 64 cores, 128 threads, 4.3GHz (AMD Ryzen Threadripper PRO 3995WX)
   - GPU: Nvidia RTX 5090 24GB RAM
   - Memory: 128GB RAM
   - OS: Debian Stable

1. :taco: **Taco**: ideal for experiments that need fast CPU (but not lots of cores) and fast GPU
   - Alienware Aurora
   - CPU: 16 cores, 24 threads, 5.20GHz (Intel 12th Gen Core i9-12900KF)
   - GPU: Nvidia RTX 3080 Ti 12GB RAM
   - Memory: 64GB RAM
   - OS: Debian Stable

> ⚠️ **Warning:** For Debian machines, **DO NOT** install anything other than Debian stable packages to these computers (e.g., **do not mix unstable or new repositories** to `apt` sources list). You can download and install anything in your home (local) directory. If in doubt, contact us.

## Getting an Account

To get an account on the server, send a request and your **SSH public key** (for _password-less_ log in).

## Miscellaneous

1. You can use an IDE such as `VSCode` to do remote development on these servers (just connect to the server via the builtin remote login method in VSCode). You can also use other editors that support remote development (e.g., `Emacs` + `TRAMP`).
1. Do take advantage of the multicores these machines have. Most programming languages support multiprocessing (e.g., `Python`) and can significantly reduce program runtime.
1. Periodically check `top` and `htop` to make sure **you** are not taking too much CPU or memory.
1. Periodically check `/var/tmp` or `/tmp/` to make sure **you** are not taking too much space there.

## Pictures

![SUSHIBOX](files/sushi.jpg)
:sushi: **Sushi**

![SUSHI-FAN](files/sushi-fan.jpg)
:sushi: **Sushi Cooling System**

![PIZZABOX](files/pizzabox.jpg)
:pizza: **Pizza**

![BOBA](files/boba.jpg)
:bubble_tea: **Boba**
