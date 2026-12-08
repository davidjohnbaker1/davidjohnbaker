---
title: 'Orgflow: 2026 Makeover'
author: David John Baker
date: '2026-12-08'
slug: []
categories: []
tags:
  - GTD
  - Orgflow
  - Productivity
  - Emacs
draft: false
---

I am still waking up early from my trip to Amsterdam, but was not really in the headspace to chip away at [Bolero](https://www.hellobolero.com), so I thought I'd take a bit of time to incorporate some of the changes I've been wanting to make to my Orgflow system (see: [Orgflow: Theory](https://davidjohnbaker.rbind.io/post/2023-12-05-orgflow-theory/) and [Orgflow: System and Tools](https://davidjohnbaker.rbind.io/post/2023-12-05-orgflow-system-and-tools/)).

Talking with my academic friends last week, I'm still always interested to hear how they're using all the new tools that are available and am always particularly interested in hearing the opinions of the flat-text and/or Lisp people.

I am not a very good Lisp hacker. 
I've wanted to, but programming to me has always been much more of a means to accomplish "things" and have never put the time into properly learning what you would need from the ground up.

Of course all that has changed in the age of LLMs.
Now, more than ever someone like me can use an LLM to write however much Lisp they want to.
But LLMs are now so powerful, the new default is not even looking at any code whatsoever and treating the whole thing as a big black box.

For some things you hack together, I get that.
But I am still largely unconvinced that throwing your entire life into an AI and letting it take the wheel is a good idea.

The argument is basically that if LLMs are good at anything, they are good at information retrieval.
I'm personally very impressed with most of their ability to do things like parse HTML or XML or any other forms of structured data when you have a very clear idea of what you want.

But that's sort of the problem.
I think a lot of people see "productivity" systems as basically places to dump information and the ideal productivity machine is one in which you can stand in front of it and then just ask it "What Should I Be Doing Right Now!?".

For me, this is not the way to think about it.
Why?
Because to have that sort of system work, it needs to know what YOU value and YOU prioritize and that information is not always readily apparent in the unstructured data itself.

This is why I gravitate to GTD.
The whole idea being that after capturing all the "stuff" of your life, it's on you to clarify it, tag it, and put it where you know it will be so you can trust that when you do sit down to work, you will pick the right thing to do based on the context.

I'm always trying to move closer to this idea and recently implemented a few changes to my system that reflect this and will share them here. 
These are things I've always wanted to do, and of course an LLM can help with writing better elisp, so why not use it for that?

I hadn't updated my init/configs since coughtwentytwentythreecough and there's a lot more I know and want now out of these systems and I'm very pleased with the results.


## The Updates

Now most of the changes here are not that complicated.
Really what I am doing is just formalizing aspects of GTD in code, so that I can press one button and start a process, rather than think through what I need to do each and every day that I sit down at my desk.

{{< resize-image src="2026_look.png" alt="The 2026 Orgflow setup in Emacs: home tab and GTD focus strip on a Modus tinted theme" >}}

### Wrangle

The first thing I did was link up a bash script I wrote ages ago that allows me to do "full capture" from my terminal and now run it as a keybinding in org-mode.
Basically, I type out `C-c w` (w for wrangle! it's a full capture) and it runs a script that opens every single "in" source (multiple email inboxes, the socials I keep an eye on, a few Slacks).

Yes, in theory I could have bookmarks, checklists, group all my Teams/Slack apps together and click through them every day and the clicking if they were all in order would take a few seconds.
But that's not the point for me.

At the start, middle, and end of my day I want to press one button once.
See everything, scan for urgent messages, then go back to what I was doing (something that moves the needle forward).

I use the same functionality when I am doing a regular capture.
What this does is help me trust that I've got eyes on everything I need to have eyes on.

This also means when I'm in deep work, I can actually believe I'm not missing something.


### Tags (Again)

I also spent some time updating my tags based on the idea of GTD contexts.
[I wrote about this before in 2022](https://davidjohnbaker.rbind.io/post/2022-07-08-personal-gtd-categories-for-navigating-the-day-to-day/).
I've kept Fast, Pomo and DeepWork, but pretty much gutted the rest.
I tried to make this all simpler and rebuilt them around the four things GTD says you use to pick what to do next: context, time, energy, and priority.

| What | Tags |
|---|---|
| Context | `@home` `@internet` `@out` |
| Time | `fast` (~5 min) · `pomo` (~20 min) · `DeepWork` (~2 hr) |
| Energy | `@auto` (autopilot) · `@pony` (one-trick pony) · `@monk` (total concentration) |
| Priority | org's built-in A / B / C |

The names are a bit silly, but I'll remember them, which is the point.
Now when "Clarifying" there's only three context choices to make plus the priority tag (maximum 10 seconds to tag all this in with the keybindings.)


### NEXT

I also added a `NEXT` state to my TODO state-cycle.
Next is hopefully going to be a tag I use to make more explicit that every project does need that specific next-action-step that you can take right now to move it forward.
I've gotten into a bad habit of dumping tons of TODOs under a project, but never actually picking the next physical action under each project.
Hopefully having NEXT sitting there makes it obvious when a project doesn't have one. Will I always do it? Probably not.

### Glow Up Makeover

I also moved away from the default Emacs coloring to the Modus "tinted" themes and keybindings that make it easier to move between dark and light mode.

### Tabs

I added three tabs at the top of my screen: home, today (main file on the left, today's agenda on the right), and an index of every open task sorted by priority (very mutt).
I can use Cmd-1/2/3 to jump between them, and they refresh themselves when I switch.
That said, I do have to get better at refreshing the agenda view...


### The Focus Strip

I've also added a strip at the top with the GTD stages: Capture / Clarify / Organize / Reflect / Engage.
These do absolutely nothing functionally. 
They just allow me to set what "mode" I want to be in so I don't get lost in the sauce of task switching.
Having the default option be OFF also reminds me that I need to sort of choose to start working and should have some sort of ritual to shut down for the day.


## The Part No LLM Can Fix

Then finally, reflecting on it all (plus my big end-of-year reflection I do in December), I noticed a few other things I want to note.

First, I noticed I've done a lot of **Wishful scheduling.** 
This is filling my agenda and Google Calendar with things I *wish* I'd do at that time, and then ignoring them when the time comes.

Second, I've given myself a lot of **Fake deadlines.** 
This is putting arbitrary DEADLINE and SCHEDULED dates in org just so things show up in my agenda.

This has resulted in an agenda full of noise that I've trained myself to ignore.

According to GTD, the calendar is ONLY the hard landscape of the day.
I've done the classic blunder and turned it into a bad "In" tray.

So hopefully these modifications allow me to be better at separating the idea of capture and clarify.
And doing this keeps me more honest about what is time-sensitive.
A fake deadline is me pretending something is urgent so I'll notice it. 
I really need to be more honest and ask myself if it actually has to happen then?

Aspirationally, I also hope that these new changes will make it easier for me to find and surface tasks that are context appropriate. 
Just writing that down later so when I review this in a few months' time, I can think about why or why not this worked/didn't.


## Wrapping Up

So lots of little changes, but they all add up.
Also cleaning up my `init.el` with an LLM cleaned something up and both Emacs and my agenda load WAY faster. 

None of this is super groundbreaking, just slowly and continually trying to remove friction from what I experience every day when I'm sat here working.
