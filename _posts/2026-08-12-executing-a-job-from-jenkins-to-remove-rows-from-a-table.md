---
layout: single
title: "Executing a job from jenkins to clear a cache"
date: 2026-08-12
categories: development
comments: true
lang: en
tags: jenkins, database, encapsulation, antipattern
image: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&h=600&fit=crop
---

{:refdef: style="text-align: center;"}
![Jenkins](https://www.jenkins.io/images/logos/jenkins/jenkins.svg)
{: refdef}

{:refdef: style="text-align: center;font-size:9px"}
<a href="https://www.jenkins.io/images/logos/jenkins/jenkins.svg">Jenkins logo website picture</a><a href="https://unsplash.com/s/photos/code?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText"></a>
{: refdef}

Some time ago I was working on a project with a team of people, and It was my during my first few months there — a new team, new people, everything fresh. In that team once a week there was a meeting where anyone could share some technical improvement of any kind.

## The situation

One of the members of the team shared the following improvement. The proposed solution was that from Jenkins it was possible to execute a job that cleaned the cache from an application accessing directly to the database tables.

> When I listened to this technical improvement it triggered my concerns because it was violating different technical points.

This improvement was a `hack` but the person proposing this was a technical authority inside the team so challenging this in the first weeks in a new project was not the best decision as I didn't wanted to challenge this person in front of all the team.

If you are the person that proposed this change, and now you are reading this post, don't take it personal and take it as a constructive feedback to grow and improve.

## This improvement it's an antipattern

- Encapsulation and domain violation. Database belongs to the application. No system (even a Jenkins job using a SQL script or a direct command) should go straight to the database bypassing the service logic.

- Zero visibility and traceability: If a Jenkins job removes rows from a table nobody will know who triggered this change, no logs, no api calls in the monitoring system, nothing.

- The app is not aware that the cache has been invalidated in a controlled way.

- If the app has a first level cache (RAM/Redis local) the database removal will create a data inconsistency.

- Audit logs are lost (who, when and why has invalidated the cache)

- Maintenance and coupling: The day that the team changes this table structure, renames a field or migrates the database, the jenkins job will break silently, or will destroy data without warning.

## What should be implemented

A managed and protected endpoint (POST `/v1/internal/cache/invalidate` or DELETE `/v1/cache`), that uses a management authentication token:

- Receives the request.

- Applies the business logic and the necessary validations.

- Invalidates the cache (Redis, memory or the database table) in a clean way.

- Sents metrics and observability logs.

If we want to automate something using Jenkins,

> Jenkins should just do an HTTP call (curl) to this endpoint, not executing database scripts against the engine.

The team in general was applying quick fixes to what should be a clean design and applying extreme burocracy instead of agility and security. All this mean that there was room for technical improvement inside the team.
