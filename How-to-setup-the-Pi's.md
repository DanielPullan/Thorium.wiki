# Introduction

You will need a Windows Computer to setup the Pi's, the only reason being PiBakery. If recipe.xml is missing from /scripts/ in Thorium, then this changed.

The Pi's that I developed Thorium using were Raspberry Pi Model B's with 512Mb of RAM. They have Ethernet ports, full size SD card slot (not MicroSD) and MicroUSB ports for power. They are incredibly slow and basically most Pi's will be better for Thorium (Model A's and Zeros excluded). I also developed Thorium on 4Gb SD Cards, so if you follow my steps you should be able to set things up on the same hardware.

## Set Up The SD Cards

So to setup the SD cards, mount them on your Windows Computer, delete all the partitions, then reformat it as NTFS. I found that I couldn't reformat using NTFS with Disk Management on Windows, so what I did was format them as FAT32 instead, took the SD card out and back in again then reformatted it as NTFS. There is probably a better way of doing that and if there is, I heartily recommend it.

## Install PiBakery to your Windows Computer

You can install PiBakery from [their website](http://www.pibakery.org/). It doesn't look dodgy, if it starts looking dodgy then they may have shutdown. In that case, if you're a technician at PHS, there will be a copy on the server that all the software is stored on that should be fine. 

If you're not a technician at PHS, you can either try hunting down a copy of PiBakery or install Raspbian yourself. I used Raspbian Lite because of the 4GB SD Cards, if you have 8GB or bigger, just use Raspbian Full. Make sure you change the default Pi password and that you enable SSH. 

## Import the Recipe to PiBakery

In the scripts folder in Thorium, there is a file called recipe.xml, in PiBakery, click "Import" then select that recipe. Then click "Write", select your SD card and use Raspbian Lite. If you have larger SD cards, use Raspbian Full instead.

## Time For Pi

Once the SD card has been written to, in File Explorer you'll see "boot". Make a file here called "hostname.txt", inside that file, write the name you want the Pi to have. It's case sensitive, I only recommend using names that have letters and numbers, no special characters.

Once you've done that, put it into your Pi, make sure the Pi has power, internet, a monitor and a keyboard.

On the first boot, the SD card will fill out to take up the entire SD card. On the second, PiBakery will install python3 for you. After PiBakery is finished, run the command `sudo python3 install.py' and let it do it's thing. When the command has finished, do it again. When that finishes, do it again. After that, it should be ready for deployment.

The Pi will restart a couple of times, just login and carry on when that happens.