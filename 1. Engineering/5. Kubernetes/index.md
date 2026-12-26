---
layout: default
title: Kubernetes
parent: Engineering
nav_order: 5
has_children: true
permalink: /engineering/kubernetes
date: 2025-03-09
categories: [Kubernetes, Container Orchestration, Borg, K8s]
state: Draft
description: "How I got into Kubernetes, what I already knew, and a reading of Google's Borg — the system that shaped it."

---

# Container Orchestration with Kubernetes
{: .no_toc }
{% include post-meta.html %}

---
<!-- ## Table of contents
{: .no_toc .text-delta }
1. TOC
{:toc} -->
<!-- ---  -->

## A little about my experience

I've been working at ServiceNow, mostly deep inside the platform's internal systems and apps. That work rarely left room to explore Kubernetes itself, so I never really got a structured chance to learn it — even though the building blocks were already familiar to me: how containers work, what the basic components of a cluster are, and how container orchestration fits together.

That changed when I got to lead a product that discovers Kubernetes clusters. Understanding Kubernetes at a much deeper level is now part of my job — not for supporting the app, where knowing the basics is enough, but for building features and designing the system. That's where depth matters: making the right decisions, and handling scenarios you wouldn't even recognize without it — like how different architectures behave. And I'm truly enjoying it. The more I peel back, the more interesting it gets.

I'll be sharing everything I learn along the way here, explained as deeply and clearly as I can. And the best place to start is the very beginning — Google's Borg, the large-scale cluster manager that shaped Kubernetes:

<iframe src="https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43438.pdf" 
    width="100%" 
    height="600px" 
    frameborder="0">
</iframe>


---

{% include featured-blogs.html %}


