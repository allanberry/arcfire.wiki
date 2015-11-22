Sort Me
===

* model temperature and pressure for items/locations?
  * what would it matter?
  * for weather maps?

Awesome Washinton Post Valar Morgulis feature
https://www.washingtonpost.com/graphics/entertainment/game-of-thrones/

Nice portfolio of maps for board games
http://www.west2productions.com/Mapology/_NEW/Maps.html

Characters / Character Interface
---
* 2nd person POV
  * He did this, he did that
* Character network graph
  * Characters as connections, and not nodes?
  * Noted in text itself
  * Noted in text conversation
  * Tolkien character graph?
  * Encounters as nodes?
    * shows how much action happens


Dieties
---
* Inherit equal to person, but without mass/height/etc.?


Tunnels
---
* Because of the inhospitality of the Environment, much action could happen in tunnels, especially when the air is searing.
* This might be the answer for how visitors finally manage to reach the other pole; they find ways to:
  * Travel when cool
  * Dig and stay put when not
  * long-range food
* Caverns!

Events/Scenes
---
* Choose your own adventure?
  * Limited: one outcome happens with certain choices; another with other choices.
  * How to model?
    * 1:1 equivalent to CYOA pages?
  * Non-linear narrative
  * Boxes like Quest games
* Scenes: each has:
  * characters/subjects/animals
  * plot development
  * setting
  * props
  * concepts
    * list of keywords, hash of explanations
  * state (time sensitive qualities)
  * ownership
  * local time
* Could be modeled on Git: meaning, event tree, with some events existing in multiple branches
  * Some branches would essentially be incompatible.
  * The system would need to detect which branches are incompatible, and provide the writer with the means to merge these branches:
    * User: merge branch A and B
    * System: In Branch B, "Zed" does not exist.  Please kill Zed before you continue.
    * User makes Zed get hit by a bus
    * User: merge branch A and B
    * System: OK, done. Merge complete.


Emotional Distance
---
* modeled as plot lines?

Plot lines
---
* V.Propp rendered linearly
* Modular narrative


Reading List
---
* Edward Packard
* Vermont Crossroads Press

Color scheme
---
* Primarily black and white, or lots of grays?
* How about subdued light grays; cool grays, warm grays, ochre grays, pale yellows.  Washed out; save saturated color for emblems and battles, etc.
* color reserved for informational aspects, or for occasional contrast impact

Standards, units
---
* Useful in design and construction, but not in absorption, digestion, comprehension.
  * The interface should least possible numbers, labels, jargon.
  * Do not use standard units in narrative; supply replacements.  Readers will fill in the gaps.
    * 'mm' becomes 'bits'
    * 'millennium' becomes 'era'
    * 'century' becomes 'lifetime'
    * 'feet' becomes 'footsteps'
    * 'kg' becomes 'lump'
  * Aim for the universal.


Purpose
---
* Recreate this
* This is a direct mind-dump of what *the author* wants, regarding the context.
  * Basically, this is documentation of intent for various characters or items.  Example:
    * Jane: exists to search for the Gizmo.
    * Gizmo: an object representing peace of mind.
    * Jeff: the foil making Jane's quest more difficult, and therefore more heroic.


Plot
---
* Les Miserables
  * Part I: lots of characters
    * stage set
  * Part II: narrow in on Jean Valjean
    * smaller character development
  * Part III: opens up
    * conflict, especially book 8
  * Part IV:
    * Largest number of encounters, but fewer characters than part I
  * Part V:
* Analysis of Once Upon a Time in the Midwest
* Vladimir Propp


Calendar
---
* decimal calendar?


DB Structure
---
* syntax vs semantics: how to model semantics in a DB?
  * directionality of action?
* Comparisons between datasets require context: locative or temporal.  Otherwise, datavis tools tend to wick away sense or understanding.


Narrative Structure/visualization (synonymous)
---
* Start with the graph first, and write the story around it?
  * Not a posteriori, but a priori
  * Not description, but prescription
* 4d graph: recenter the graph along different axes
  * characters pop in and out
  * main character
  * [Network graphs for character relations](https://www.google.com/search?safe=off&es_sm=119&biw=1047&bih=669&tbm=isch&sa=1&q=network+graph&oq=network+graph)
  * Or [chord graphs?](https://www.google.com/search?q=chord+graph&num=100&safe=off&es_sm=119&source=lnms&tbm=isch&)  [Here's how the guy doing the Mormons did it](http://ford.cs.virginia.edu/nauvoo/).