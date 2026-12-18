---
title: "WorkBuddy in Docker Containers"
date: 2026-11-30
last_modified_at: 2026-12-18
tags: ["linux", "bash", "docker", "ai" ]
toc: true
use_math: true
images: ["workbuddy_sign_in_1", "workbuddy_sign_in_2", "workbuddy_sign_in_3", "workbuddy_sign_in_4", "workbuddy_sign_in_5", "workbuddy_sign_in_6", "workbuddy_sign_in_7", "workbuddy_example_1", "workbuddy_example_2", "workbuddy_example_3", "workbuddy_example_4", "workbuddy_example_5", "workbuddy_cs_example_01", "workbuddy_cs_example_02", "workbuddy_cs_example_03", "workbuddy_cs_example_04", "workbuddy_cs_example_05", "workbuddy_cs_example_06", "workbuddy_cs_example_07", "workbuddy_cs_example_08", "workbuddy_cs_example_09", "workbuddy_cs_example_10", "workbuddy_cs_example_11", "workbuddy_cs_example_12", "workbuddy_cs_example_13", "workbuddy_cs_example_14", "workbuddy_cs_example_15", "workbuddy_cs_example_16", "workbuddy_cs_example_17", "workbuddy_cs_example_18", "workbuddy_cs_example_19"]
---

[WorkBuddy](https://www.workbuddy.cn) is a versatile {% include taglink.liquid tag="ai" %} agent.
From its name it sounds as if it might be intended mainly for work and office stuff, but it can be used for almost arbitrary tasks, including programming and computer science research!
Here I present two dockerized images, one containing the [plain agent](/workbuddy_plain) and one with a [computer science toolchain](/workbuddy_cs).
Putting WorkBuddy into a Docker container has two advantages:
*(1)*&nbsp;You can use a pre-defined setup with different pre-configured tool chains installed and ready-to-use in one container, without the need to do complex setup and installation processes on your own system.
*(2)*&nbsp;You can run it in isolation from your system, while still having full access to its features and GUI.
As proof of concept, below will [show how](#33-using-the-workbuddy-cs-image) we can use the container with the computer science tool chain to do a mathematical proof, write a Python programm showing a corresponding plot, then include the proof and the plot into a LaTeX document and compile it to PDF.
It is surprising how much one can achieve with just a few instructions written in plain English.
The only software you need to have installed in order to run this is an installation of [Docker]({%- post_url 2026/programming/2026-11-17-installing-rootless-docker-on-ubuntu-in-china -%}) on an [Ubuntu](https://ubuntu.com) or Ubuntu-compatible {% include taglink.liquid tag="linux" %}&nbsp;(other [Debian](https://www.debian.org) derivatives should work, too, but I am not sure).
You can then download and execute the container via the runner script, e.g., [`workbuddy_cs_run.sh`](/workbuddy_cs/workbuddy_cs_run.sh) for the computer science tool chain, and you are ready to go.

**This project is not affiliated with or supported by Tencent or WorkBuddy.
It is an unofficial Docker image.
It is not endorsed or supported by Tencent or WorkBuddy.**


**Quick start:**

```bash
curl -fsSLO https://thomasweise.github.io/workbuddy_cs/workbuddy_cs_run.sh
chmod +x workbuddy_cs_run.sh
./workbuddy_cs_run.sh /path/to/shared/folder
```

The script downloads the image, enables X11 access, creates the shared folder if needed, and starts WorkBuddy.
Replace `/path/to/shared/folder` with the host folder that you want to share with WorkBuddy.
This [host folder is mounted](/workbuddy_cs/#33-sharing-files-with-workbuddy) at `/workspace` inside the container.
The shortcut `/w` points to the same place.


## 1. Background
With [WorkBuddy](https://www.workbuddy.cn), [Tencent](https://www.tencent.com) offers a strong and versatile {% include taglink.liquid tag="ai" %} agent that can be used for many different tasks.
I think it is quite cool that they also offer a [Debian `.deb`](https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html) package.
With it, you can install WorkBuddy under different {% include taglink.liquid tag="linux" %} variants, including [Ubuntu](https://ubuntu.com).
It is a bit tricky to download and installation requires some prerequisites, but it works.


### 1.1. WorkBuddy under Linux
WorkBuddy can execute commands and perform tasks by launching sandboxed processes.
Depending on what tasks you want it to do, you would have to install additional standard software packages.
For example, if you want to compile [LaTeX](https://www.latex-project.org) documents, you could install [TeX Live](https://tug.org/texlive).
If you want it to run [Java](https://www.java.com) programs, you would install an [OpenJDK](https://openjdk.org) and maybe [Maven](https://maven.apache.org) for package management. 


### 1.2. WorkBuddy in a Docker Image: The Two Advantages
Here we choose a different way:
We put WorkBuddy into a [Docker](https://www.docker.com) container.
This container is intended **only** for being run by [rootless Docker]({%- post_url 2026/programming/2026-11-17-installing-rootless-docker-on-ubuntu-in-china -%}).
This setup has two advantages:

First, we can provide a containerized installation with many tools in a consistent setup.
This setup is separate from our original system.
So if we need to install many things and link systems together in a complex way, this all is part of the image.
Imagine that you need to set up maybe six or seven tools and then install packages for these tools via dedicated package managers, maybe configure mirrors, maybe set environment variables, maybe run activation scripts etc.
Our [computer science pipeline container](/workbuddy_cs), for example has over 30 additional scripts for setting things up besides the actual Dockerfile.
If you do all of this on your productive system, e.g., office PC, then it would clutter your normal setup with lots of intertwined stuff.
However, if we put all of this into an image, then you do not need to do any of that.
The image is created via a [GitHub action](https://docs.github.com/en/actions) every time when I update it.
All the software is inside and it is consistent.
Many Python packages are installed in a shared virtual environment in our [`workbuddy_cs` image](/workbuddy_cs) a version-consistent way, for example, and WorkBuddy will automatically find and use them.
Thus, by using the Docker-container method, even complex setups cannot soup over into your actual systems' configuration.

Second, the only data that the {% include taglink.liquid tag="ai" %} agent can see and change directly are what is on the screen&nbsp;(to which it needs access in order to show its own window) and what is in a single directory that we mount into the container.
The agent's actions run in a sandbox executed by a non-root user inside a Docker container which runs in a (ideally non-root) Docker daemon.
This offers multiple layers of protection against errors.
That being said, we had to apply [several concessions](/workbuddy_plain) to things make it work in the Docker/graphics environment, so the additional protection is not really strong.
But at least there should be a clearer isolation from your system and a division of which files can be seen and modified by the agent and which not.

Also, such a Docker image only needs to be downloaded once.
This happens automatically when you run it for the first time.
After that, you have a complete WorkBuddy installation ready, isolated from your system and with many useful tools pre-installed.

This is even more useful if you are inside of Mainland China:
Both images can be compiled in China without problems as well, because I am using official domestic mirrors wherever possible.
&hellip;which may save more complex setup fiddling work.
The launcher scripts also may use official Chinese mirrors if reaching the package repository is unstable.
In other words, I already have pre-configured official domestic mirrors for the tools inside the image, at least as far as I 
noticed issues.


### 1.3. Our Two Images
Here, I want to introduce two such WorkBuddy images:

- [`workbuddy_plain`](/workbuddy_plain)
- [`workbuddy_cs`](/workbuddy_cs)

The first one, [`workbuddy_plain`](/workbuddy_plain), is just a plain WorkBuddy installation.
It does not have additional tools, but it works.
I mainly want to offer this as a base image.
On top of this image, we can build images that offer extended setups and tools.

With [`workbuddy_cs`](/workbuddy_cs), for example, I plugged together a setup or computer science work.
It can write code in [different programming languages](/workbuddy_cs/#22-programming-languages-and-software-engineering) ranging from [Python](/programmingWithPython) over `C`, `Rust`, `Julia`, and `MATLAB` (via Octave) to `Java`.
It can also [create and prove theorems](/workbuddy_cs/#211-lean-and-mathlib) using [Lean](https://lean-lang.org) with a cached [mathlib4](https://github.com/leanprover-community/mathlib4).
Actually, it has a wide array of tools for [formal proofs and verification](/workbuddy_cs/#21-formal-methods-proofs-and-verification), also including tools of [probibilistic and quantitative model checking](/workbuddy_cs/#212-probabilistic-and-quantitative-model-checking-prism-storm), [computer algebra](/workbuddy_cs/#214-computer-algebra-quantifier-elimination-and-rigorous-bounds), [SMT checking](/workbuddy_cs/#213-smt-solving), as well as [optimization and mathematical programming](/workbuddy_cs/#215-optimization-and-mathematical-programming).
It also can write LaTeX documents and compile them to PDFs using its internal [TeX Live](https://tug.org/texlive).
Finally, it has some additional tools just for good measures, such as some graphics programs and [LibreOffice](https://www.libreoffice.org).

At least this is the current state, maybe some of these tools will actually be useless while others may be needed &mdash; in which case, I will simply adapt the image.
The point is:
With a single Docker pull, you get a self-contained setup of WorkBuddy with a wide range of tools for computer science.
You do not need to work your way through setting them up by yourself.


## 2. Running the Containers
To run the containers, you need a [Docker](https://www.docker.com) installation.
The containers are **only intended** for use with [rootless Docker]({%- post_url 2026/programming/2026-11-17-installing-rootless-docker-on-ubuntu-in-china -%}).
In the linked [post]({%- post_url 2026/programming/2026-11-17-installing-rootless-docker-on-ubuntu-in-china -%}), I describe how rootless Docker can be installed &mdash; in a China-compliant way, using domestic mirrors for repositories etc.
In such a setup, the Docker daemon and hence the containers run directly under your (or even a dedicated, isolated) user account.
They have no `sudo` privileges, i.e., errors at least should not affect the internal host system configuration.


### 2.1. Running via Scripts
After you have installed Docker, the easiest way to run the containers is via the provided scripts.
For the plain WorkBuddy, you can download [`workbuddy_plain_run.sh`](/workbuddy_plain/workbuddy_plain_run.sh).
For the tool chain for computer science, you would use [`workbuddy_cs_run.sh`](/workbuddy_cs/workbuddy_cs_run.sh) instead.
These two scripts download and run the containers in such a way that WorkBuddy's persistent/session data is stored in auto-created Docker volumes.

Both scripts take three optional parameters:
This script will take three optional parameters:

- The [directory to mount](/workbuddy_cs/#33-sharing-files-with-workbuddy) into WorkBuddy, by default `"/tmp/workbuddy"`.
  This folder will be created if it does not exist.
  You can point this to some folder with data in it that you want to share.
- The version of the image to run, by default `"latest"`
- The mode of the image to use.
  By default, this uses the corresponding image from the GitHub package registry.
  If you set this to `"local"`, then you can also run a Docker image that you built locally.

This launcher also automatically creates Docker volumes for storing WorkBuddy's internal history and settings.


### 2.2. Running by Hand
Alternatively, you can also run the containers by hand.
**Unlike using the [script](#21-running-via-scripts), this may not offer persistent storage of workspace/configuration data.**
In their core, both scripts of them have the following commands:

```bash
xhost +local:docker

docker run -it --rm \
  --name XXXIMAGEXXXX \
  --network host \
  --shm-size=1g \
  -e DISPLAY="$DISPLAY" \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v /path/to/folder/you/want/to/mount/into/image:/workspace \
  -v /etc/localtime:/etc/localtime:ro \
  -v /etc/timezone:/etc/timezone:ro \
  "ghcr.io/thomasweise/XXXIMAGEXXXX:latest"
```

Here, `XXXIMAGEXXXX` has to be replaced (twice) with either [`workbuddy_plain`](/workbuddy_plain)  or [`workbuddy_cs`](/workbuddy_cs) .
`/path/to/folder/you/want/to/mount/into/image` is a path to a directory that you want to mount into the image.
This way, you can share data directly with the container.

The command provides the Docker container with access to your screen, which is necessary because otherwise it cannot show its window.
It also gives it your current system time.


## 3. Using the Containers
After you have started the container as described above, a WorkBuddy window will pop up.
After a login, you can use it to execute tasks.
It will automatically choose a suitable model running in the cloud for the language processing, while the actual tools used to execute the tasks are running on your computer, inside the container.


### 3.1. Logging In
When you start the container, you first need to log in.
This works the same for both images.
For this, you should ideally have a [WeChat](https://www.wechat.com/en) account.
You would then follow the steps listed below.

{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_1.png" caption="The log in window appears. You click 'Sign in' in the login screen." id="workbuddy_sign_in_1" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_2.png" caption="After the click, it may take a second until the container-internal browser pops up." id="workbuddy_sign_in_2" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_3.png" caption="It shows you a WeChat confirmation QR-code&nbsp;(here blotted out by the gray rectangle)." id="workbuddy_sign_in_3" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_4.png" caption="Using WeChat on your phone, you scan this QR code&hellip;" id="workbuddy_sign_in_4" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_5.png" caption="&hellip;and allow it to use your information." id="workbuddy_sign_in_5" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_6.png" caption="The browser will change to a confirmation. After the browser content has changed, you can close it." id="workbuddy_sign_in_6" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_sign_in_7.png" caption="You are now logged into WorkBuddy." id="workbuddy_sign_in_7" border="yes" %}

If, for some reason, the login via the container-internal browser does not work, you can copy the login URL via the button in the WorkBuddy startup window.
You can paste it into your system's own web browser and complete the procedure.
Either way, you may need to wait a few seconds to let the login complete.


### 3.2. Using WorkBuddy
After the login has been succeeded, you can now use WorkBuddy.
This example works the same for both images.

{% include image.liquid src="/workbuddy_plain/images/workbuddy_example_1.png" caption="Here I instruct WorkBuddy to create a simple Python file, run it, store its output in the mounted folder, and set all permissions to the generated files so that I can edit them." id="workbuddy_example_1" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_example_2.png" caption="WorkBuddy begins to work." id="workbuddy_example_2" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_example_3.png" caption="It shows me the contents of the file it created." id="workbuddy_example_3" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_example_4.png" caption="And it explains what it did." id="workbuddy_example_4" border="yes" %}
{% include image.liquid src="/workbuddy_plain/images/workbuddy_example_5.png" caption="And the files appear indeed in the mounted folder." id="workbuddy_example_5" border="yes" %}


### 3.3. Using the WorkBuddy CS Image
Now let's do a more advanced example, for which you need the (bigger) [`workbuddy_cs`](/workbuddy_cs) image.
Only this image has the full computer science toolchain installed.
We will ask WorkBuddy to prove that $1+x \leq \exp{x}$ for all&nbsp;$x\in\mathbb{R}$.
We will ask it to draw the two functions into a diagram next to each other.
We will ask it to put all the proof, description, maths, artifacts, and plots into one LaTeX document and compile it to PDF.

{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_01.png" caption="We tell WorkBuddy to store all the artifacts into the folder that we mounted into its container. Then we give it the task to do the proof. For this, we advise it to use <a href='https://lean-lang.org'>Lean</a>, which is pre-installed in the image." id="workbuddy_cs_example_01" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_02.png" caption="WorkBuddy does this quickly. The text on the right-hand side is the Lean output, telling us that everything is OK. The Lean proof is in file <a href='/workbuddy_cs/images/proof.lean'>proof.lean</a>." id="workbuddy_cs_example_02" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_03.png" caption="It has created both files." id="workbuddy_cs_example_03" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_04.png" caption="I can see both files in the mounted folder." id="workbuddy_cs_example_04" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_05.png" caption="This is the content of the Lean file The Lean proof is in file <a href='/workbuddy_cs/images/proof.lean'>proof.lean</a>.." id="workbuddy_cs_example_05" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_06.png" caption="And here we have the output of the proof checker in file <a href='/workbuddy_cs/images/proof_results.txt'>proof_results.txt</a>." id="workbuddy_cs_example_06" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_07.png" caption="Now I instruct WorkBuddy to create a Python program plotting the two functions into one diagram. The diagram is to be stored as PDF file." id="workbuddy_cs_example_07" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_08.png" caption="It completes the task and also presents me with the <a href='/workbuddy_cs/images/plot.pdf'>diagram</a>." id="workbuddy_cs_example_08" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_09.png" caption="Both the <a href='/workbuddy_cs/images/plot.py'>Python script</a> and the <a href='/workbuddy_cs/images/plot.pdf'>PDF</a> it generates appear inside the mounted folder." id="workbuddy_cs_example_09" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_10.png" caption="The <a href='/workbuddy_cs/images/plot.py'>Python script</a> looks quite reasonable." id="workbuddy_cs_example_10" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_11.png" caption="Now I ask WorkBuddy to write a summary document in LaTeX. I instruct it to include and explain everything that was done and to compile the LaTeX to PDF." id="workbuddy_cs_example_11" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_12.png" caption="It even realizes the limitations of some LaTeX packages&hellip;" id="workbuddy_cs_example_12" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_13.png" caption="It creates the <a href='/workbuddy_cs/images/summary.tex'>LaTeX document</a> and presents me with the <a href='/workbuddy_cs/images/summary.pdf'>compiled result</a>." id="workbuddy_cs_example_13" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_14.png" caption="Here are all the files that were generated during this session." id="workbuddy_cs_example_14" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_15.png" caption="This is the front page of the <a href='/workbuddy_cs/images/summary.pdf'>generated document</a>." id="workbuddy_cs_example_15" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_16.png" caption="A part of page 2 of the <a href='/workbuddy_cs/images/summary.pdf'>generated document</a>." id="workbuddy_cs_example_16" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_17.png" caption="A part of page 2 and 3 of the <a href='/workbuddy_cs/images/summary.pdf'>generated document</a>." id="workbuddy_cs_example_17" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_18.png" caption="A part of page 3 of the <a href='/workbuddy_cs/images/summary.pdf'>generated document</a>." id="workbuddy_cs_example_18" border="yes" %}
{% include image.liquid src="/workbuddy_cs/images/workbuddy_cs_example_19.png" caption="The last page of the <a href='/workbuddy_cs/images/summary.pdf'>generated document</a>." id="workbuddy_cs_example_19" border="yes" %}


During the course of the example, WorkBuddy created the following files:

- [proof.lean](/workbuddy_cs/images/proof.lean)
- [proof_results.txt](/workbuddy_cs/images/proof_results.txt)
- [plot.py](/workbuddy_cs/images/plot.py)
- [plot.pdf](/workbuddy_cs/images/plot.pdf)
- [summary.tex](/workbuddy_cs/images/summary.tex)
- [summary.pdf](/workbuddy_cs/images/summary.pdf)

If you read [summary.pdf](/workbuddy_cs/images/summary.pdf), you will find that the proof that it created does make sense.
All the files are of surprisingly high quality.

During creating these files, no additional tools needed to be installed.
WorkBuddy found all the necessities on its system.


## 4. Summary
With [`workbuddy_plain`](/workbuddy_plain), I created a Docker container with a plain WorkBuddy setup.
With [`workbuddy_cs`](/workbuddy_cs), I built a computer science pipeline on top of that.
In our [proof of concept example](#33-using-the-workbuddy-cs-image), we can see that quite a few things are already possible with this setup.  

Both of these projects are still in an early stage.
I have not really done anything with {% include taglink.liquid tag="ai" %} yet.
In the future, tools may be added to or removed from [`workbuddy_cs`](/workbuddy_cs).
I will probably have to modify and improve the containers in many ways in the future.

Either way, we now have two working setups for WorkBuddy.
And both of these projects are freely and openly available on GitHub.
They can serve as blueprint for other projects.
Nice.

**This project is not affiliated with or supported by Tencent or WorkBuddy.
It is an unofficial Docker image.
It is not endorsed or supported by Tencent or WorkBuddy.**
