*Problem*

Projects and configurations are getting a revamp. The current behavior has been evolving organically and is clunky for a couple reasons:

* When you load up a project, it's not clear what information/settings come from the project and which come from the pref.yaml. Most of the important stuff is stored with a project, but this is not evident and it is impossible to know the exceptions.
* Projects are intended to be fully self-contained, ie loadable without any particular user knowledge or action. However, in some situations (eg multiview projects) you currently have to edit your pref.yaml first so that it "matches" a project in order to load that project. This is less of an issue if you always do the same thing, eg if you always label/track the same number of points. However, if you switch between various types of projects, or if your projects evolve over time, this becomes really painful.
* A persistent configuration file makes sense for application-wide preferences, but not project-specific information that changes from project to project.

*Solution*
The pref.yaml file will be removed. Projects will become fully self-contained and .lbl files will contain all settable/rememberable configuration parameters. Even hotkey specifications will be saved to the projects. (If APT keeps growing, it may make sense at some point to have true application-wide preferences. It seems that this functionality can be added later without harm.)

When you create a project, you will be presented with a UI to specify the project configuration. This is JAABA-like, with explicit components for primary information (number of views, number of points, etc) and an 'Advanced' table for everything else. This UI is populated with i) the-most-recent-configuration-you-used, or if those don't exist ii) factory defaults. The defaults will come from what is now the pref.default.yaml, which may be renamed to config.default.yaml or similar.







