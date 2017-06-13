# Introduction

If you don't know anything at all about Linux, it's not hard. Get yourself a copy of Ubuntu Server (the LTS version, since it's supported for longer), then run the commands that this wiki tells you to run. I will take the time to explain each of them too.

## What You Need

What you're going to need is a Server (on a Hyper-V should be absolutely fine), with 2 cores, as little HDD as you can get away with (40 gigs should be plenty), with `ssh` (preinstalled with most linux distributions), `git` and `python3` installed.

To install python3, run `sudo apt install python3`, to install ssh run `sudo apt install ssh`, to install git `sudo apt install git`.

If you want, you could use a Raspberry Pi as a server too, although I don't recommend it in this situation because of the SD Cards. If you have newer Pi (like a Pi 3) you could set up the boot from USB thing, but if you have access to other hardware (or Hyper V's) I would call that a safer bet.

## Check ssh, git and python3 is installed

Once your server is setup, ensure `openssh` and `python3` are installed. You can check by running `ssh` as a command. If text comes up saying:

``` 
dan@Jormangandr:~$ ssh
usage: ssh [-1246AaCfGgKkMNnqsTtVvXxYy] [-b bind_address] [-c cipher_spec]
           [-D [bind_address:]port] [-E log_file] [-e escape_char]
           [-F configfile] [-I pkcs11] [-i identity_file] [-L address]
           [-l login_name] [-m mac_spec] [-O ctl_cmd] [-o option] [-p port]
           [-Q query_option] [-R address] [-S ctl_path] [-W host:port]
           [-w local_tun[:remote_tun]] [user@]hostname [command]
```
then `ssh` is installed. If it says something along the lines of `ssh is not installed` or `openssh` is not installed, then you need to run `sudo apt install openssh -y` and put in your password. Dots won't come up when you type the password like you'd expect anywhere else. Hit enter and it will install.

With `python3` you can check if that's installed with the command `python3 -V` (capital V), it should say: 

```
dan@Jormangandr:~$ python3 -V
Python 3.5.2
```

You can check if `git` installed by downloading Thorium. If it fails, you know it isn't installed. To download Thorium, run the command `git clone https://github.com/danielpullan/thorium`, if the repository has been moved to the Poole High one by that point, then run `git clone https://github.com/poole-high-school/thorium` instead. It will be obvious whether it worked or not.

With that done, now it's time to set up your pi's and then the keys to login to the pi's.

