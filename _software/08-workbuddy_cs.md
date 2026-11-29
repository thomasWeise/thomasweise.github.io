---
title: "A WorkBuddy Computer Science Tool Chain in a Docker Container"
permalink: /workbuddy_cs
read_time: false
toc: true
author_profile: true
tags: ["ai", "docker", "workbuddy"]
last_modified_at: 2026-11-23
---

This is a [Docker](https://www.docker.com) image with a [WorkBuddy](https://www.workbuddy.cn) {% include taglink.liquid tag="ai" %}-agent based tool chain for computer science.
You can find the image at [`ghcr.io/thomasweise/workbuddy_cs`](https://github.com/thomasWeise/workbuddy_plain/pkgs/container/workbuddy_cs).
It is based on our image [`workbuddy_plain`](/workbuddy_plain)
This image is designed for work with computer science.
It therefore contains tools like
[Lean](https://lean-lang.org),
the [GNU Compiler Collection](https://gcc.gnu.org) and [clang](https://clang.llvm.org),
[Python&nbsp;3](https://thomasweise.github.io/programmingWithPython) with a virtual environment hosting many pre-installed packages such as [numpy](https://pypi.org/project/numpy), [numba](https://pypi.org/project/numba), [mpmath](https://pypi.org/project/mpmath), [matplotlib](https://pypi.org/project/matplotlib), [scikit-learn](https://pypi.org/project/scikit-learn), [scikit-image](https://pypi.org/project/scikit-image), [sympy](https://pypi.org/project/sympy), [tensorflow-cpu](https://pypi.org/project/tensorflow-cpu), [pandas](https://pypi.org/project/pandas), and others;
the Java [OpenJDK](https://openjdk.org) and [Maven](https://maven.apache.org),
[TeX Live](https://tug.org/texlive), [LibreOffice](https://www.libreoffice.org), [Inkscape](https://inkscape.org), [GIMP](https://www.gimp.org), [ImageMagick](https://imagemagick.org), [tesseract-ocr](https://tesseractocr.org), as well as
[git](https://git-scm.com), [curl](https://curl.se), and [wget](https://www.gnu.org/software/wget).
This should enable you to use the AI agent for quite a few useful computer science research tasks.
Read more about this [here]({%- post_url 2026/programming/2026-11-29-workbuddy-docker-containers -%}).
