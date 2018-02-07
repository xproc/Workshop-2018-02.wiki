* #238 Erik will try Norm's proposed solution

* #237 Parameters cannot be passed to Schematron processing. Must be agnostic about machine. 
    * You have to pass parameters to the construction - building the Schematron
    * And you must pass parameters to the Schematron itself
    * Consensus: Pass parameters as 2 different maps... no...
    * Well, consensus not yet. Gerrit proposes that all parameters are passed to all phases. We keep that for now.
    * But we use maps. Maybe we can add a parameter with a special name (e.g. 'p:configuration' or 'c:configuration') 
      to the map that points to another map with build parameters
    * We'll wait with a decision on comments from the Schematron maintainer
    
* But do we (also) need a standard way of providing config files?  
    * Is there a use case for dynamically switching config files for, for instance, Saxon?
 