---
layout: essay
type: essay
title: "Design Patterns: This Seems Familiar"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Design Patterns
---
*Design Patterns: This Seems Familiar*

## It's All Design Patterns

When the word design patterns are mentioned, what's the first thing that comes to mind. Perhaps it's something to do with UI design or graphic design. Graphic design falls upon many repeating and uniform properties. The Bauhaus style of graphic design follows a rigid geometric system that heavily relies on grids. You could call this a design pattern, not a one to one copy that can be pasted anywhere, but a reusable template that can manipulated to create different designs within the same style.

Design patterns in the context of software engineering follows this same principal. They are not snippets or code or functions that can be copied and used where ever the same problem appears. Instead, similar problems may appear over the course of your (hopefully long) software engineering life, they might not be the exactly the same, but it'll be enough for you say "hey I've done this before." This is where you large collection of functions, structures, interfaces, or so on comes in. Slightly altering and changing to fit with the current issue at hand is the core essence of design patterns. Need a simpler example? Try to think of a literal pattern, just a shape that stacks repeatedly to create whatever you design you want. You use it once for a background of a drawing and you're satisfied with it. However, now you want another background for another drawing. But, it shouldn't be the same as your last drawing. So, maybe you change the shape by adding one more corner, or you change the color, or maybe you make the shapes smaller. This is how to implement design patterns.

## I Can't Stop Seeing Design Patterns

During my Fall 2026 semester, I got to learn about these design patterns and implement them in a project. For context. the project was a web application designed to allow students to freely share notes with others no matter the class. A feature included was a simple voting system in which other students could up vote posted notes to show gratitude for helping out. These up votes would be tracked and displayed in an accounts page along with a leaderboard of all other user's votes. This is an example of design patterns I wish to discuss. The task I was assigned was to create the leaderboard, a section that displayed all user's votes in descending order. So, how did I go about fetching all of these user's votes? Starting from scratch might feel a bit daunting, however in a previous task I had created a way for the leader to just display a user's email. Using the skeleton of these functions, all I did was tweak it to display the user's votes instead of their email which were in the same table of the database. Of course, I did have to then figure out how to order them properly, but this remains as a small example of reusing structures to solve similar problems.
