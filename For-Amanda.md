Things to update and when:

new CASA version (mostly affects manual calibration assignments):
    * Change default version in project_info.query_version(). Or just delete default version option and have the user enter it regardless.

Things to look out for:

* template generation may still have some bugs in it

Suggested improvements:

* move the smaller commands and comments (eg at the top of script_data_prep() ) to static_commands.py and comments.py
* organize static_commands.py and comments.py to be more exact chronologically for ease of editing
* automatically include flux re-scaling section in manual calibration assignments with >1 asdm. 
* Going towards a model of complete customization is now possible - ex. use exact uid names and parameters in CASA commands, much like the manual reduction scripts.
* Is it possible to use just the imaging pipeline flagchannels method to return a list of continuum channels to be flagged? That would be nice ...