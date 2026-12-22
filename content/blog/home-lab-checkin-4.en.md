---
title: "Home Lab Check-in 4: The Losing Battle of Cybersecurity"
author: Juliette Regimbal
date: 2026-12-21
tags:
    - "Web"
---
This is yet another update in my series on my home lab. The previous post can be found [here]({{% ref "home-lab-checkin-3" %}}).

This short entry is an admission of defeat. Despite hosting my own personal cloud on the public internet since before the pandemic, I am calling it quits.

[PHP2Shell](https://en.wikipedia.org/wiki/PHP2Shell)?

[NGINX2Root](https://en.wikipedia.org/wiki/Nginx#NGINX2Root)?

That's Enough4Me.

I have already been using [Tailscale](https://tailscale.com/) for my personal VPN (see the [first post in this series]({{% ref "home-lab-checkin-1" %}})), so I just moved my cloud container into an isolated subnet, closed external ports, and added it to the network. I am definitely feeling the loss of convenience that comes with my cloud not being publicly accessible for when I need it, but I appreciate having to worry a little less about returning home to find my Thinkcentre mining some memecoin. Until the hopeful day where cybersecurity is not such a fast moving target, I do not intend to host anything sensitive on the public internet.

Thankfully, this page is on a dead-simple static site so it will be sticking around for the foreseeable future.
