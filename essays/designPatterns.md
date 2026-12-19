---
layout: essay
type: essay
title: "Arts and Crafts?"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Design Patterns
  - Software Engineering
---

# I know design patterns!

If you ask anyone what design patterns are, I'm sure the first thing that comes to mind is artwork. Whether it be designing an appealing layout or finding patterns in a drawing/painting, most people associate the words "design" and "patterns" with visual design. Unfortunately, that is not what I'm referring to. In the world of software engineering, design patterns ring a not-so-relaxing bell. To developers, design patterns are reusable blueprints that help them structure their code and solve similar problems.

I myself have unknowingly been using them all this time.

## What do they look like?

Well, if not visual art designs, then what are they? Design patterns usually fall into three categories, creational, structural, and behavioral. Simply put, creation patterns are how objects are created, structural patterns focus on how different pieces are connected, and behavioral patterns focus on how those pieces communicate with each other.

## How do I keep doing that?

Throughout the final project of this semester, I have had to be very consistent and thoughtful when writing code. As my group's application, Rate My Accessibility (RMA) grew, I eventually fell into a repetitive pattern. A component needs info from the database? I know, just copy what I did for another component! Just like that, I was already using two common design patterns, the Observer and Composition patterns.

The observer pattern is a behavioral design pattern where a 'subject' has a list of dependent objects called 'observers'. And whenever the subject's state changes, it notifies the observers so they can respond accordingly. In RMA, React uses state changes to allow the interface to reflect updates, like a new review.

The composition pattern involves creating and combining smaller components to build something more complex. In RMA, I used this approach to implement our map page. I created CampusMap, which is made up of MapItem and MapSidebar, each made up of its own components.

<img width="75%" height="auto" class="rounded" style="display:block; margin-left: auto; margin-right: auto;" src="../img/CampusMap.png">

### Getting serious

This just makes things harder, you say? Well, you may be right at first, but as applications grow and team collaboration becomes more important, the use of design patterns becomes clear. They provide a common ground for developers to understand and approach problems. How useful would it be if you could solve a problem the same way many others have time and time again?

#### AI Acknowledgment 

I used ChatGPT to check if the patterns I saw in my code were accurate.
