Hi there, welcome to all people interested in learning more about Storybook.

## What is Storybook?

Storybook is an UNOFFICIAL web tool for the TTJRPG [Fabula Ultima](https://www.needgames.it/fabula-ultima-en/), based on the great work of [Fultimator](https://github.com/codeclysm/fultimator) made by Triex.
As a Fabula Ultima tool, Fultimator provides a TON of useful resources, like a battle tracker, an NPC creation tool, and so on.

## Why Storybook?

There are a couple of reason why I started working on Storybook instead of just forking Fultimator and adding more features there:
* I wanted for the app to be up to date with modern web development standards (using the last version available of React, which is the library Fultimator is made, or Typescript which is the de facto standard for all web applications), without having to pay too much attention with the possibility of breaking existing code
* As for the previous reason, I wanted also the codebase to be more readable, understandable and maintainable
* I wanted Storybook to be usable from all devices (desktop, mobile web, app)
* I wanted Storybook to be offline-first also, and being PWA-compatible
* I wanted Storybook to be also localization agnostic

I am sure that with enough patience all these objectives are feasible to get into Fultimator, but I'm taking an opportunity while I'm learning new technologies to work on a complete overhaul and see where it gets me. 
Fultimator is a great project, and is also very active at the moment I'm writing this post. So the first kudo is for Triex and all the passionate people that loves Fabula Ultima and are working on this project. You should totally go see it if you, like me, are an avid Fabula Ultima enjoyer. If you're also interesting in see how Storybook will evolve, this is the perfect place.

## How it's made
As I'm writing this first post, as I said earlier I wanted to try new technologies, so I'm starting Storybook from scratch using Ionic + React.
While using React only for building a functional app is totally viable, I was intrigued by the tool offered by Ionic (especially for the application and the PWA side), so for now these are the only tools I'm using for building Storybook.

Fultimator is linked to Firebase and, while it can be a functionality that can be ported in Storybook too, for now it's not on the roadmap (maybe in the future).