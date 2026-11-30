---
title: "Installing Rootless Docker on Ubuntu in China"
date: 2026-11-17
last_modified_at: 2026-11-19
tags: ["linux", "bash", "docker"]
toc: false
---

Recently, I wanted to install [Docker](https://www.docker.com) to run some processes isolated from my [Ubuntu](https://ubuntu.com) 26.04.1&nbsp;LTS {% include taglink.liquid tag="linux" %} system.
(I wanted this because I tried to make some [Docker images]({%- post_url 2026/programming/2026-11-30-workbuddy-docker-containers -%}) for the {% include taglink.liquid tag="ai" %} agent [WorkBuddy]({%- post_url 2026/programming/2026-11-30-workbuddy-docker-containers -%}).)
Here you can find the necessary commands that I used to do this in [*rootless mode*](https://docs.docker.com/engine/security/rootless) along with instructions how to use the domestic Chinese package repository and registry mirrors.

The first reason for making this setup is that I want to run Docker without `sudo` rights.
I have no background in security, but [*rootless mode*](https://docs.docker.com/engine/security/rootless) seems to be a good idea.
This means that the Docker daemon and containers run as non-root users.
If some process inside goes haywire and captures the container or even the daemon, then at least it won't have `sudo` privileges.
It could then see and do what the normal user can see or do on my system, which is bad enough.
But it cannot really install packages or modify other protected parts of the system configuration.
So this is a good idea.

The second reason for this setup is that I am located in China mainland.
Therefore, I want to use China-domestic package repository and registry mirrors.
This leads to much better performance.
Also, the setup should be compliant with domestic requirements regarding system security.
At least I hope that it is.
This should make my other projects, such as the [WorkBuddy Docker Images]({%- post_url 2026/programming/2026-11-30-workbuddy-docker-containers -%})) I built compatible with Chinese systems security policies.
At least I hope that it does.

Here are the steps that I took in order to make this work.
I put them into two {% include taglink.liquid tag="bash" %} scripts, which can easily be step-by-step into the shell.
You can download them from [`rootlessDockerCN1.sh`](https://thomasweise.github.io/scripts/linuxSetup/rootlessDockerCN1.sh) and [`rootlessDockerCN2.sh`](https://thomasweise.github.io/scripts/linuxSetup/rootlessDockerCN2.sh).
You would first execute [`rootlessDockerCN1.sh`](https://thomasweise.github.io/scripts/linuxSetup/rootlessDockerCN1.sh) step-by-step, then reboot, then execute [`rootlessDockerCN2.sh`](https://thomasweise.github.io/scripts/linuxSetup/rootlessDockerCN2.sh) step-by-step.
You will need to reboot twice during this process.

{% highlight bash %}
{{download https://thomasweise.github.io/scripts/linuxSetup/rootlessDockerCN1.sh}}
{% endhighlight %}

After completing the first set of steps, you **need to reboot** your system.

{% highlight bash %}
{{download https://thomasweise.github.io/scripts/linuxSetup/rootlessDockerCN2.sh}}
{% endhighlight %}

Reading the scripts, you will notice some inconsistencies.
For example, the registry mirrors stored for the rootfull daemon and for the rootless one are different.
Well, this is the order of the commands I executed.
It worked.
And the rootfull daemon won't be used anymore after we switched to rootless anymore, so who cares. 
So I will not uninstall everything to try again with different commands&hellip;

Anyway.
You now need to **reboot again**.
After rebooting, you can execute commands like this:

{% highlight bash %}
docker run hello-world:latest
{% endhighlight %}

Notice that you do *not* need `sudo` to run this, it will run as a normal process under your current user.
Nice.
