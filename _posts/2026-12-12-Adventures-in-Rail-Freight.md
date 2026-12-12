---
layout: post
title: "Adventures in Rail Freight"
date: 2026-12-12
categories: [University, Programming]
tags: [React, Leaflet, APIs]
---

🏗️⚠️ Warning! This post is still under construction (apologies!) It's still pretty informative (if I do say so myself), but not everything's here just yet.

During the second year of my degree, I was a part of a group tasked with designing and developing a Rail Freight tracker to an external client's brief. We used React.js, Leaflet and TypeScript.

## Collaborators

- [Conor Sweeney-Stoppard](https://github.com/ConorSS)
- [Amaryllis Richmond](https://www.linkedin.com/in/lunapixu/)
- [George Grosvenor](https://www.linkedin.com/in/george-grosvenor-713590253/)

## Project Background

For this module, our external client was a company called [Velociti Solutions](https://www.velociti-solutions.com/). They are a software and consultancy firm who specialise in public transport, including trains and buses. For example, software for planning timetables. <br><br> We were tasked with creating a solution for tracking rail freight, including journeys and departures. [According to recent statistics, nearly a quarter of a million trains carry freight every year](https://www.railfreight.com/business/2026/07/20/uk-records-lowest-number-of-freight-trains-in-over-two-decades/), so having such a large, real-world problem excited us.

## Getting Started

Aside from our brief, we were given access to some APIs and were pointed in the direction of some datasets. One of these datasets contained all of the <dfn title="Timing Point Location. Usually either a station or a junction on the railway network.">TIPLOCs</dfn> on the railway network, which we knew would be useful for later on in the project. <br><br> However, there were nearly twenty thousand individual TIPLOCs ([link to dataset and map](https://railmap.azurewebsites.net/Downloads)) and peeking within the data suggested that some simply wouldn't be of any use to us (for instance, some were tagged as BUS and/or disconnected from a rail line). So, I quickly threw together a C#/WinForms application in order to analyse the dataset and ascertain any potential fields we may need to account for in our design and development.

![A screenshot from my analysis tool](https://raw.githubusercontent.com/reubwa/JSONist/refs/heads/master/Screenshot_2026-02-13_182355.png)
*A screenshot from my analysis tool, [view the GitHub repository](https://github.com/reubwa/JSONist)*

Besides giving us what felt like a myriad of incomprehensible codes, we learnt that each point did have some kind of descriptive tag attached (which, again, we thought would come in handy later). <br><br> As for the APIs, we began by submitting requests in Postman. Quite quickly, we learnt that one API returned a list of departures and the most recently reported station for each journey, whereas the other returned the entire journey history. So we knew that data from these two APIs would have to be stitched together in order to create something user-friendly.

## Planning and Design

Before we even started our projects as a part of this module, our module leader was keen to teach us planning techniques, such as user stories and MoSCoW. We found these helpful, particularly as we had to ensure we were meeting our client's requirements from their brief and balancing this with our time considerations.

![A portion of our first MoSCoW analysis]([https://raw.githubusercontent.com/reubwa/reubwa.github.io/refs/heads/main/static/moscow1.png)
*A portion of our first MoSCoW analysis (I insisted on using arrows to link points that I thought shared similarities)*

As you can also see, we used a 'points' system. We assigned these by consensus, and they made it easier for us to plan ahead, manage our time and figure out which features we thought that we would be able to implement easier, and those we felt would be more difficult.
