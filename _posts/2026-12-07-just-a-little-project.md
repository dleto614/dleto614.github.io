---
layout: post
title: "Bridges and USB Gadget Black Magic (not really, I'm just an idiot)"
date: 2026-12-07
---

### Introduction:

Ah the holidays. The time a lot of people believe the propaganda that it is a jolly old time, when in reality it is one of the most depressing times of the year with many, many committing suicides. Please try to reach out to your depressed, emo looking nerd who probably hasn't showered in weeks and wearing same plain black hoodie. Oh and the time of getting sick.

This isn't a reflection of myself. I showered a day ago or two and have at least like three black hoodies that I rotate between, but I did get sick again. I love the holidays. :D

Anyways, now some nerdy computer foo. I decided one day that I wanted to experiment with a bunch of projects on my Raspberry Pi 4 that focused more on packet sniffing and whatnot.

I do own a Packet Squirrel and plan on buying a Plunder Bug eventually, but there is a lot of stupid things you could do on a RPi. For one thing, the RPi4 only has a single RJ45 port which makes it useless for something like a Network Tap. Since I didn't feel like adding a USB Ethernet adapter, I decided to see if I could use something that I've only experimented with on my RPi0w, which is USB Ethernet Gadgets.

After looking around online to see how to do this myself and if it was even possible on the RPi4, I learned that the Raspberry Pi official dev team actually did something good for once and provided an [official package](https://github.com/raspberrypi/rpi-usb-gadget) to get this enabled in the kernel and other fancy jazz like setup NetworkManager profiles to be managed and several services that run in the background. (More on the services later because for this setup, they caused problems.)

Since I run a Kali image on my RPi4, I just followed the manual steps in the README of the github project and got up and running in no time... which is surprising since there are always issues.

Out of the box, the gadget is setup with an ICS watcher service thing which interferes when we later have to lease an ip to our bridge interface and the ICS service has to be disabled on boot so this way we don't have two competitors trying to set two different ips to the usb0 interface, but more on that later when I actually talk about how I setup the bridge and interfaces.

Overall, I'm pretty happy with the end results, but it was annoyingly finnicky to figure out everything since when I fixed one thing, something else broke or it did work, but only mDNS, ARP, broadcast, etc were being seen via the tcpdump script... debugging was interesting and I gotta say, I learned a lot which is probably why I did this excersise and hopefully this blog post gets the general idea down especially my vision of why doing x. I also wrote scripts that can be applied to different scenarios and not just bound to this specific setup, but more on those later.

Now time to explain my thought process in a more coherent way.

**NOTE: For the sake of keeping this simple and easy to follow, I am going to just refer to the two interfaces bridged as usb0 and eth0. The bridge interface will be referred to as br0.**

-----

After setting up everything properly, the general steps are basically:

1. Plug in RPi4 into the PC via USB.
2. Wait for the Pi to boot up before plugging in the ethernet cable.
3. Connect to WiFi Hotspot to run the script to create the bridge and bridge the interfaces to said bridge. (this is optional, but my setup has a wifi hotspot and I wrote a script to set any up mostly because it is the least hassle to access the pi when headless.)
4. Confirm bridge is functional with an ip leased to the bridge interface.
5. Run tcpdump.
6. ???

These are the general steps. Some are optional and this can be done differently somewhat, but I set out to do what I wanted to do, which was to build a diy network tap that was simple on paper and worked for what I wanted. Also, a quick sanity check if you're doing this: make sure you're actually using a data-capable USB cable and not a charge-only cable, otherwise your PC won't even see the gadget interface show up. There are downsides to a usb ethernet gadget which is primarily lack of support on hardware since it requires a driver to be installed and loaded in the kernel. Linux and Windows both have them so for PCs, this should work. I'm not sure about other hardware like IoT and haven't been able to test on a wide range of hardware, but there is a [Linux API](https://docs.kernel.org/6.12/driver-api/usb/gadget.html) for usb gadgets and knowing nerds, who knows?

---

### Thought Process:

Usually when I do projects like these, I try to think of future projects that probably would use either do similar task(s), but different sort of hardware involved or use the same scripts. Like for example for another project like this, I am planning on building a deck like thing that uses dual ethernet ports, but that one wouldn't use a RPi and instead probably one of the [NanoPi boards](https://www.friendlyelec.com/) since they fit better for a project like this and many of the boards have DietPi official support.

A project that uses dual ethernet over an usb ethernet gadget wouldn't be using interfaces like usbX, but instead most likely being using interfaces like ethX. This is unironically not the first reason for how I scripted [my bridging script](https://github.com/dleto614/rpi-scripts/blob/main/generic-scripts/create-bridge.sh), but is probably the second reason... if that makes sense? I'm not very good at explaining stuff like this because in my brain, it kind of naturally does it without me really thinking too much about it, but I try to make a lot of my scripts as flexible as possible since I'm lazy and this is also why I ended up with bridging the interfaces together into one single interface since [my tcpdump script](https://github.com/dleto614/rpi-scripts/blob/main/tcpdump-scripts/run-tcpdump.sh) was scripted to take one interface, not multiple. I also found it really ugly to run more than one instance of tcpdump on each interface and it was just more elegant to somehow connect all interfaces to one and run tcpdump on there.

This sort of idea is how I decided to design my diy network tap which was the original plan for this project and it works pretty well. Basically, the usb is plugged into the pc and the pi sits between the usb and the rj45 ethernet port and anything flowing from the pc, has to go through the pi. The bridge interface is what stands between the usb and eth interface, handling all the packets which is what tcpdump sniffs on. This reduces clutter both physically and digitally.

A little diagram explaining this better is sort of like this:

PC -----> usb0 -----> br0 <----- eth0 <----- LAN

It is pretty simple on paper, but unfortunately, I'm a little stupid when it comes to networking things... T_T

For one thing, you need to lease an ip to br0 so this way tcpdump captures all packets flowing from the pc to the ethernet port instead of just the L2 packets, but remember when I said that the ICS watcher interfers? Yeah so after you give an ip lease to the bridge interface, since the default of the rpi-usb-gadget uses a service that checks for a reachable ICS gateway on the usb0 interface... if both the ip lease and this service is running, usb0 interface basically stops working. I don't know the full technical reason behind this, but when the service is disabled and turned off, the bridge correctly handles all interfaces and everything operates correctly.

To disable the service, it is something like this:

```bash
sudo systemctl disable --now rpi-usb-gadget-ics.service
```

And this should be done before running anything else to setup the bridge.

-----

Overall, everything is pretty simple on paper, but I'm happy how clean and elegant everything turned out to be. I did have to use some interesting solutions in my shell scripts, but it was a fun learning process where I learned quite a bit.

### Final Thoughts: Future Plans

Despite how simple this project looks, it really begs me to talk about something more down to earth. In a world where everyone is constantly hyping up sexy, world-ending vulnerabilities and fancy hardware, at the end of the day, the most boring and mundane stuff is usually the most devastating while also being the most overlooked. Nothing beats a simple, elegant solution because extra complexity just introduces more problems where something trivial to fix turns into an over-engineered mess.

I do have some future plans, mostly hoping to eventually get my hands on other alternative boards that fit more specific roles, like a DIY WiFi Pineapple using one of those NanoPis, or building some of my own Flipper Zero addon boards. Unfortunately, life hasn't been going well for a while now and I've been down on my luck, which prevents me from funding many of my hardware projects. For now, I can only dream and plan ideas, which is how I came up with this one. I still haven't been able to test it properly across different scenarios or against a Windows box (I honestly don't know where my Windows laptop went), so I expect to mess around with it more at some point.

Also, as of this writing, the Flipper One crowdfund just started and I'm looking forward to ordering the base model once it is officially released. Given the form factor and the fact that it's an arm64 board with Linux support, I might be able to have a full-fledged hardware tool like my Pi and NetHunter device, just in a much cleaner package. Once I finally get my hands on one after it releases and goes through its early growing pains, I'm probably going to be a bit annoying about it because I'm rarely hyped about projects like these since they usually can't deliver on all their promises. So I'm excited, just cautious.

At the end of the day, even with a sick brain and a bunch of half-baked future plans, getting a janky Pi 4 tap to actually pass traffic and spit out clean captures felt way better than letting the idea sit in my head. Now I just need to find my missing Windows laptop, get over this holiday crud, and see what else I can break next or what else I build.