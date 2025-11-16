+++
title = "Concurrency In Go"
description = "Introduction to Concurrency in Go"
date = 2025-10-11
# updated = 2025-01-01
draft = false

[taxonomies]
categories = ["programming", "golang"]
tags = ["notes"]

[extra]
lang = "en"
toc = true
comment = false
copy = true
outdate_alert = false
outdate_alert_days = 120
math = false
mermaid = false
featured = false
reaction = false
+++
# Introduction
In this post we are going to go over the following topics in relation to concurrency in Go:

1. **concurrency and parallelism**

2. **shared momory vs message passing**

3. **atomicity, race deadlocks and starvation**

# Concurrency vs Parallelism
- Concurrency is in relation to how programs are written and parallelism referes to how they run. 

