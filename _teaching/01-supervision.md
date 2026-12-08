---
title: "Supervised Students"
permalink: /teaching/supervision
toc: true
tags: ["teaching"]
last_modified_at: 2026-10-25
---

I have supervised students at three different universities.
Here you can find a list of these students, together with the papers we published together.

{%- assign student = 0 %}
## Current Students at Hefei University&nbsp;(<span lang="zh-Hans">合肥大学</span>)
### Master's Students at Hefei University

#### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="zhao_yuanyuan" no_links=true %}
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Duration: 2026-2029

#### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="ding_yunfei" no_links=true %}
- Topic: Material Flow Control
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Duration: 2025-2028

#### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="zeng_jiazheng" no_links=true %}
- Topic: Frequency Fitness Assignment, Discrete Problem Domains, Low-Autocorrelation Binary Sequences
- Supervisor: {% include person.liquid person="weise_thomas" %} 
- Duration: 2024-2027
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'zeng_jiazheng'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}


## Alumni
### At Hefei University&nbsp;(<span lang="zh-Hans">合肥大学</span>)
#### Master's Students at Hefei University

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="cao_xiang" no_links=true %}
- Topic: Traveling Tournament Problem
- Supervisor: {% include person.liquid person="weise_thomas" %} 
- Duration: 2023-2026
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'cao_xiang'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="chen_jiayang" no_links=true %}
- Topic: Quadratic Assignment Problem
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Duration: 2023-2026
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'chen_jiayang'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="zhao_rui" no_links=true %}
- Topic: Two-Dimensional Bin Packing Problem
- Supervisors: {% include person.liquid person="tan_ming" %}, {% include person.liquid person="weise_thomas" %}
- Duration: 2022-2025
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'zhao_rui'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="liang_tianyu" no_links=true %}
- Topic: Traveling Salesperson Problem, Frequency Fitness Assignment
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Duration: 2021-2024
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'liang_tianyu'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="sun_pengpeng" no_links=true %}
- Topic: Deep Learning
- Supervisors: {% include person.liquid person="wu_zhize" %}, {% include person.liquid person="weise_thomas" %}
- Duration: 2021-2024
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'sun_pengpeng'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="liu_zhiyang" no_links=true %}
- Topic: Deep Learning, Detection of Personal Protective Equipment
- Supervisors: {% include person.liquid person="wu_zhize" %}, {% include person.liquid person="weise_thomas" %}
- Duration: 2020-2023
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'liu_zhiyang'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="ran_shuoyi" no_links=true %}
- Topic: Deep Learning, Detection of Chemical Safety Signs
- Supervisors: {% include person.liquid person="wu_zhize" %}, {% include person.liquid person="weise_thomas" %}
- Duration: 2020-2023
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'ran_shuoyi'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}


### External Students

#### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="cosson_raphael" no_links=true %}
- Type: Master's Student
- Topic: Algorithm Selection for Discrete Black-Box Optimization Problems.
- Origin: Laboratoire d'informatique de Paris&nbsp;6&nbsp;([LIP6](https://www.lip6.fr)), [Sorbonne University](https://www.sorbonne-universite.fr/en)&nbsp;(法国索邦大学) in Paris, France
- Main Supervisor: {% include person.liquid person="doerr_carola" %}
- Co-Supervisor: {% include person.liquid person="weise_thomas" %}
- Duration: Summer 2019


### At the University of Science and Technology of China (USTC, <span lang="zh-Hans">中国科学技术大学</span>)
#### Master's Student at USTC

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="qi_qi" no_links=true %}
- Topic: Algorithm Behavior Modeling and Prediction
- Duration: 2015-2018
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'qi_qi'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="liu_weichen" no_links=true %}
- Topic: Traveling Salesperson Problem
- Duration: 2014-2017
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'liu_weichen'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="jiang_yan" no_links=true %}
- Topic: Traveling Salesperson Problem
- Duration: 2013-2016
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'jiang_yan'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="wu_yuezhong" no_links=true %}
- Topic: Traveling Salesperson Problem
- Duration: 2013-2016
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'wu_yuezhong'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="shi_wei" no_links=true %}
- Topic: Ant Colony Systems, Vehicle Routing Problem with Time Windows
- Duration: 2013-2016
- Obtained Awards: 研究生国家奖学金
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'shi_wei'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="wan_mingxu" no_links=true %}
- Topic: Genetic Programming for Exact Integer Algorithm Synthesis
- Duration: 2009-2012
- Supervisor: {% include person.liquid person="tang_ke" %}
- Co-Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'wan_mingxu'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

#### Bachelor's Student at USTC

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="ma_lu" no_links=true %}
- Topic: Extremal-Dynamics based Local Search Algorithms for the Traveling Salesperson Problem
- Duration: 2015
- Supervisor: {% include person.liquid person="weise_thomas" %}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Ms. {% include person.liquid person="lin_shan" no_links=true %}
- Topic: Crossover for the Traveling Salesperson Problem
- Duration: 2014
- Supervisor: {% include person.liquid person="weise_thomas" %}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="chen_wenxiang" no_links=true %}
- Topic: Large-Scale Numerical Optimization using Cooperative Coevolutionary Algorithms
- Duration: 2009-2011
- Supervisor: {% include person.liquid person="tang_ke" %}
- Co-Supervisor: {% include person.liquid person="weise_thomas" %}
- Obtained Awards:
    - Excellent Bachelor Thesis Award at USTC&nbsp;(Top&nbsp;5%)
    - Price Winner at Anhui Province Challenge Cup ("Science Olympics")
    - Price Winner at 12th National Chinese Annual Challenge Cup ("Science Olympics")
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'chen_wenxiang'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

#### Research Assistants at USTC

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="xu_dan" no_links=true %}
- Topic: Traveling Salesperson Problem
- Duration: 2015-2016
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'xu_dan'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="ouyang_jin" no_links=true %}
- Topic: Traveling Salesperson Problem
- Duration: 2012-2013
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'ouyang_jin'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}


### At the University of Kassel&nbsp;(<span lang="zh-Hans">德国卡塞尔大学</span>), Germany

#### Master's Student at the University of Kassel

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="podlich_alexander" no_links=true %}
- Topic: Intelligent Control of Swap Body-based Logistics on Road and Rail
- Duration: 2008-2009
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'podlich_alexander'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="niemczyk_stefan" no_links=true %}
- Topic: A Model Problem with Tunable Hardness for the Evaluation of Evolutionary Algorithms
- Duration: 2008-2009
- Supervisor: {% include person.liquid person="weise_thomas" %}
- Joint Publications:{::nomarkdown}{%- assign papers=site.data.publications | where_exp: "item", "item.authors contains 'niemczyk_stefan'" -%}{%- include publications.liquid  papers=papers shorter=true -%}{:/}

#### Bachelor's Student at the University of Kassel

##### {% assign student = student | plus: 1 -%}{{- student -}}.&nbsp;Mr. {% include person.liquid person="voigtmann_christian" no_links=true %}
- Topic: Integration of Evolutionary (trained) Classifiers into Weka
- Duration: 2008
- Supervisor: {% include person.liquid person="weise_thomas" %}
