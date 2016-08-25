# Overview

This is an experimental JavaScript implementation of git revision graph renderer.

![](https://github.com/msakuta/gitgraph/blob/master/img/gitgraph.png?raw=true)


## Motivation

I have never satisfied by the revision graphs out there, such as Git Extensions, TortoiseGit, SmartGit, gitk, SourceTree and GitKraken.
I think revision graph is very important because human perception works best with visual representation, but
none of the existing softwares didn't scratch my itches.
So I decided to write my own version of Yet Another Implementation.

Note that this project is not aiming at production quality and all.
We need many more experimental implementations to show what is effective or not, because
the best way to polish functional design is to try and fail.
This is just one of them.

As such, I have chosen JavaScript because it's the most productive language at this time.


## Concepts

### Row background coloring

The background of each row is colored with alternating tone in order to clarify corresponding commit message title on the right.


### Connection lines

Connection lines between commit symbols are not much different from traditional renderers such as gitk.

* Avoid overlapping lines
* Change colors of the lines to make them easily distinguishable

### Diff stats visualization in commit symbol

The commit symbol has visualization of diff stats as arc chart.
Red and green charts indicate number of added lines and deleted lines, respectively.
The chart is converted by logarithm so that even a single line of change is visible,
whereas hundreds of thousands of lines of change won't saturate.
The point is to indicate relative amount (impact) of any commit by a glance, so it doesn't
need to be linear.

If a commit has no difference in text files or is a merge commit, this chart will not be shown.

The problem is that the number of commits and impact of changes are not proportional, since
you can divide modifications into any tiny pieces of commits.
This visualization will hopefully help to recognize which commits have the biggest impact.

Another idea was to change the size of the commit symbol, but actually it's a little difficult
to compare size of blobs in remote positions.
Also, changing the size of the symbol won't allow us to differentiate additions and deletions.
On the other hand, human vision is good at measuring angles, which is why arc chart is preferable.
