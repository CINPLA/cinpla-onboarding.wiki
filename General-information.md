## Getting access

Most likely, whether you are working on experiments or computational neuroscience,
you will need access to our servers:

- To store or access data in our datastore for experiments or simulations,
  you need a NIRD-account.
  [Instructions here](https://github.com/CINPLA/expipe-plugin-cinpla/wiki/1-Setup-NIRD).
- If you're storing metadata about your experiments, you need an account for the Expipe database.
  Contact Mikkel og Svenn-Arne to get this.

## How to work on a project

We want to make sure all our projects give reproducible results.
This means that we need to keep track of the steps that ended up in these results.
Thankfully, the same tools that help us do this are the same tools that make it easier to
collaborate.

- We use [Expipe](https://github.com/CINPLA/expipe/) to keep track of data from our experiments.
- We use Git to track changes to code we use in our analysis scripts.
  We share the code using GitHub.
  Here's a great [YouTube video](https://www.youtube.com/watch?v=SWYqp7iY_Tc) illustrating how
  Git works.
  The video shows how to use Git from the command line, but you can also use the GitHub desktop
  application, which is graphical.
  We recommend you watch the video in any case, because it is much easier to work with Git when you
  know a bit about how it works and what it can do.

When starting a project involving experiments, some good things to do are:

- It is perhaps obvious, but make sure to plan the project and figure out who will do what,
  what kind of data will be collected and how to organize it.
- Create an Expipe project to track the data collection and analyses.
- Store raw data the format you get directly from the acquisition equipment.
  It is always good to keep the raw data around for later.
- When you're doing analysis, convert the data to a format that can easliy be shared and
  reused by others.
  Exdir was made for this purpose, but you should feel free to use a different format if
  there's a more established standard in your field.
  However, they can sometimes be combined.
  Exdir can for instance handle electrophysiology data in the NWB format.
- When you're doing analysis, first create a repository on GitHub.
  Clone it to your local machine and start adding the code you will use in this project.

## What goes where

We organize our code in three kinds of repositories:

- Project code. This is specific to projects and you are free to work on it as you please.
  Just make sure to commit your changes often and try to declare dependencies on packages
  in a clear and reproducible way.
  You can for instance use a requirements.txt file or an environment.yml file.
- Beta code. When project code gets used by multiple people, we typically start copying it around.
  This is okay if everyone wants a different version of that code, but over time it is good
  to share common analysis functions in the same place.
  This is what the beta projects are for.
  Code in beta projects should have tests, go through pull requests, and there should be a
  defined maintainer for the project.
- Stable code. Once beta projects reach a certain level, it might be about time to share it
  with the world.
  At this point, you should be very strict about keeping the code stable so that others
  can depend on it.
  Also, make sure to follow standards like PEP8.