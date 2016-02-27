Welcome to the notework wiki!

## What we want to do

We want to build a new "Zettelkasten" implementation based on Laravel 5, that makes it easy to store notes (but not these sticky notes you have on your fridge, but more sophisticated ones), analyse them and write papers with them. Put simple, "Zettelkasten" helps you organize your knowledge in a way that supports the way your brain works. Famous sociologist Niklas Luhmann once "invented" this principle of dividing every single thought onto one single note, ordering them, making trails (so that thoughts can be retraced once you've had them), analyzing the similarity between them (so if you read two papers from completely different scientific subjects, you would anyway see a possible connection through a similarity in tags or linguistic analysis) and extracting them in a way you need to write your papers.

We want to bring this principle by Luhmann to the Web covering up all the recent trends on the internet:

* **It's cloud based**: You can just set up Noteworks on your hosted webspace and start typing anywhere on the world
* **It's open source**: Everyone can begin coding with us and help us doing this together *or* propose features, if you're not a coder.
* **It's expandable**: We want Noteworks to be as modular as possible to pull in any addon you might want (or drop those you wouldn't want). This feature is somewhat futuristic right now, but anyway, it's a nice idea.

## Why we want it to do

Although there is one app doing exactly what we need (and we've used that app for a long time) with [Zettelkasten by Daniel Lüdecke](http://zettelkasten.danielluedecke.de/), we decided that there was something missing. It had a somewhat bad usability, was clumsy and had strange errors, which also was partly due to only one programmer working on it and then exporting it for three different operating systems.

So we want to redo that thing, only better. We want to give much more emphasis on the look and feel of Noteworks, because that is what hinders creative people the most. We want it to look good, to be easy to handle, not having strange behaviour and also add some features that we felt were missing.

By doing this via scripts we achieve some reliefs:

1. It's completely independent from operating systems or runtime environments (as long as the webserver is not strangely configured)
2. With things like bootstrap, jQuery, Laravel and some other frameworks the actual work we have to do is minimized
3. Everyone can alter the scripts independently on his own installation in his own flavor

And by putting this stuff on Github we also hope that as soon as we reach RC status there will be people joining us and help us making it great free software!

## What we planned

Our roadmap is currently evolving as we code, because we don't do coding on a daily basis and therefore need to constantly review our own ideas. So please don't be rude when you look at our code before it's cleaned up ;)

Our current plans are as follows:

1. Creating, editing, deleting notes
2. Assigning tags and literature references to the notes, as well as creating trails and preceding links
3. Manage tags and references for maximum consistency (two similar but not identical tags won't let you analyse things correctly)
4. Create outliner *by reference* (e.g. when you excerpt a paper you'd want one chronologically ordering all thoughts chapter by chapter), *by trails* (e.g. display all trailing entries of one train of thought clearly) *and custom* (e.g. drag & drop notes to create own ideas or some parts of an actual paper that you then only have to re-write)
5. Do tag-based similarity-analysis (how many tags are identical, how many are different?) to find trains of thought you couldn't see before
6. This one is very far away, but a great idea: Do a multiple correspondence analysis on all notes at once and find near-far-relationships, clusters, and motions along the axes on the basis of a quality linguistic word analysis
7. To be continued ...