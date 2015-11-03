Model structure brainstorm
---

This is just a brainstorm on a possible Django class structure.  This will change.


* page
    * name
    * description
    * content
    * created
    * modified
    * tag(s)

* erfcore
    * domain (model)
        * span
            * boundaried coverage: defined from without
        * set
            * quantitative set: defined from within
        * item
            * name
            * description
            * scale
            * distance from reference point
            * sentience (!)
            * entropy
            * purpose(s)
            * subject(s)
            * kind(s)
            * time(s)
            * location(s)
            * attribute(s)
            * image(s)
            * plan(s)
            * relation(s), (ranked)
                * is caused by
                * is type of
                * is part of
                * is child of
                * is attracted to
                * is controlled by
                * is subject of
    * time (domain)
        * period (span)
          * duration
        * moment (item)
            • timestamp
            • relation
    * space (domain)
        * region (span)
        * place (item)
            * latitude
            * longitude
            * altitude
    * matter (domain)
        * collection (set)
        * body (item)
            * approximation
            * height
            * width
            * length
            * weight
            * direction
            * velocity
            * acceleration
            * relation(s)
                * is owned by
    * life (matter)
        * habitat (span)
        * group (set)
        * lifeform
            * species
            * ki
    * flora (life)
        * garden (set)
        * plant (item)
    * fauna (life)
        * animal
            * gender
            * relation(s)
                * is kin to
                * is friend to
                * is mate of
    * humanity (fauna)
        * organization (group)
        * tribe (group)    
        * person
            * memory(s)
            * relation(s)
