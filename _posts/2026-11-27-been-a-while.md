---
layout: post
title: "My Latest Projects and Stuff... Part 1 (maybe???)"
date: 2026-11-27
---

### Introduction:

Life has been complicated lately... my dogs were put down last January and I've been struggling with a lot lately, but despite drowning in clinical depression and lack of sleep, I have been trying on and off to work on my projects even when I just feel like crawling into bed and staying under the covers like Patrick from Spongebob...

I was close to my dog and the grief has been something, but that isn't the point of this blog post.

I've been trying to perfect mass scanning and scanning is the easy part, the hard part is how do I filter and automate the processing of the data so I can get rid garbage that I don't want?

This is a layered approach and I am slowly realizing good uses for clankers that are actually useful for the question above (more on that later once I get to actually scripting the scripts), but I got to say, I am finally starting to figure it out and it is just a matter of perfecting it.

Unfortunately for now, I've been focusing heavily on domains and that has been going quite well. :D

Probably one of the most commonly used protocol by users, both tech savvy and regular everyday person, is http/https or websites. So naturally, I gravitated towards this more and perfecting this process has been fun.

-----

The steps I've been using are basically:

1. Get a list of domains somehow. (This has other steps before depending on what I'm doing. More on that later.)
2. Run subfinder on domains.
3. Run httpx on the final list of domains. Save as json.
4. Run tlsx on the httpx json results. Save as json.
5. Run other scripts to analyze and parse the data so I can use other tools.
6. ???

Those steps are usually the general idea and it is interesting since there are several ways we can find and get domains. For example, with tools like hakrevdns, we can reverse dns lookup the domain from an ip. We can also scrape webpages that have a plethora of domains on their webpages or for things like gov domains, there are open source projects that have that information in csv files which we can use to extract what we need with a few scripts... there is also even Maxmind's mmdb which can be used to extract ips, asn, etc based on location.

There are also ways to do this via the certs like crt.sh and a few other sites. Unfortunately, as of this writing, I wasn't able to yet find a good API to use to look up domains associated with just the cert hash obtained via my tlsx script and crt.sh isn't always up so been trying to find alternatives...

---

### Thought Process:

Since there are many different ways to accomplish the first part, which is to gather as many of the domains as I can, I figured out a repetitive, but a very consistent way of gathering domains.

For example, for ips to domains, usually what I'll do is I will find and gather as many ASN as I can find via bgp.he.net and I would first lookup each ASN to get all the CIDR (ip ranges), feed the final ip list to [my hakrevdns script](https://github.com/dleto614/amurtiger/blob/main/website-scanning/run-hakrevdn.sh) which uses [myprips](https://github.com/dleto614/myprips) Go cli program to take the current ip range and feed every ip in that ip range into hakrevdns to check if there is a domain it can reverse dns lookup. This gives the raw list of domains which is then fed into other scripts to produce the final output.

It looks something like this:

Gather ASN -> Lookup every CIDR for each ASN -> Feed each IP Range into the hakrevdns script -> Save the final result to a file for later processing.

Easy right? Before I figured out these tools and scripts, not that easy because there was the issue of figuring out how to do all this automatically since manually grabbing a few hundred ASN and handling all those ips, well, that isn't realistic and I'm lazy so even if it was realistic, I still wouldn't do it by hand.

-----

After getting the domains via hakrevdns, there was one small issue... I needed to get all the subdomains via subfinder and the list of domains I did get via hakrevdns, the number can range from a few hundred to several million. I realized eventually that feeding large lists of domains directly into [my subfinder script](https://github.com/dleto614/amurtiger/blob/main/website-scanning/run-subfinder.sh) was inefficient and probably was better to first extract all the root domains and feeding that into my subfinder script. This is where Go really shines and I ended up with a [lovely small Go program](https://github.com/dleto614/amurtiger/blob/main/website-scanning/generic-scripts/extract-root-domains/main.go) that spits out all the root domains from an inputted list of domains, which I then fed into subfinder.

Once subfinder gets done, I try to `sort -u` all three domain lists into one, big, final list which I feed into one of [my httpx scripts](https://github.com/dleto614/amurtiger/blob/main/osint-scanning/run-httpx-info.sh) and the rest is history... I guess. I don't know. I just thought it was cool to end on that sentence. Can you tell that I'm not a serious writer?

-----

I do like to shoutout to Project Discovery for such wonderful tools which I have been using heavily and I would like to thank for the many flags I mess around with till I find the best optimized set of flags to avoid getting blocked, flagged, or even a complaint filed to my isp (I'm still salty over that one... like disrespectfully, you're a tin can whoever did that from Georgia even though scanning is perfectly legal and you're a twat who almost got me kicked out of my house.)

---

### Project: Amur and Conclusion

Now, why would I share all of this? Well, I noticed that on [my lovely project amurtiger](https://github.com/dleto614/amurtiger), things were getting a bit chaotic and messy. Mostly because, just like my living space, I don't always have the energy to keep things organized, and writing documentation is also a very dry activity. However, I wanted to give a rough explanation of how my scripts work, the order in which I use them, and why I do things a certain way. I'm not perfect, and I'm not really an engineer, but I've been enjoying the process of learning and building things in my own way and according to my own vision.

I'm also considering automating things further with webhooks and additional scripts that can handle starting everything without me having to manually intervene. The idea is to have webhooks send me updates about what's happening so I don't have to check everything manually every day. Instead, I can just get notifications on my smartphone and know what's going on. But that's something for another day...

As for the name, I named this project after these lovely Amur tigers! They're a subspecies of tiger native to the Russian Far East, and they have these beautiful orange coats. Unfortunately, they're also endangered, which is a shame because they're absolutely gorgeous animals.

I do plan on eventually getting around to fixing the READMEs and cleaning things up, but that might take a while... lol.

On the other hand, I'm hoping to eventually start working on some IoT scanning projects. I've been brainstorming a potential tool for a while now, and I think it could be an interesting project. However, I need to figure out how to approach this without handing someone a potential loaded gun that they can just run without understanding what they're doing.

My current idea is to use something similar to the template-based approach I implemented in my nuclei analyze script. For example, I withheld the devices YAML file rather than providing a ready-made configuration that anyone could immediately use. I think this is a reasonable middle ground: making my tools and scripts accessible without necessarily providing everything needed to run potentially problematic scans out of the box.

Anyway, that's pretty much what I've been working on lately. There are still plenty of things I want to improve, and I'm sure I'll end up changing half of this stuff again at some point. But that's part of the fun, right?

Maybe there will be a Part 2. Maybe not. We'll see. lol.

