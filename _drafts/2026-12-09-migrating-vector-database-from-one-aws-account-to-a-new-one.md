---
layout: single
title: "Migrating a vector database from one AWS account to a new one"
date: 2026-12-09
categories: development
comments: true
lang: en
tags: pgvector, postgres, aws
image: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&h=600&fit=crop
---

{:refdef: style="text-align: center;"}
![Data streaming and pipelines](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&h=600&fit=crop)
{: refdef}

In the last project that I have worked we needed to migrate a vector database from a old AWS account to a new one.

The challenge was that the size of this vector database was 89 GB of data and I didn't want to use my laptop to move this data from the origin database to the destination database. So, the strategy in this case was to create a S3 bucket with all the data there to make the copy from one database to the other.

This migration was for the staging database not the production one so, it was possible to have the service unavailable for some time as we didn't have users using it.
