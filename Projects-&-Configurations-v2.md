**Short Summary**

Projects and configurations are getting a revamp:
* The pref.yaml is going away. When creating a new project, a UI will appear for setting project parameters. The information in this UI is the same information as in the pref.yaml. It doesn't hurt and may be a good idea to keep your pref.yaml around for a little while.
  * Multiview users: The "Number of Points" to be specified is the number of **physical, 3D** points. For now it is assumed that every physical point appears in every view. So if you have 3 views and 4 points, you have a total of 12 two-dimensional points to label. Also: you can add names for views and points in the Advanced pane of the project creation UI (more point-naming enhancements to come).
* Project files contain all configuration/settings for a given project. You should be able to load any project (new or legacy, multiview or single-view, etc) and everything should work. 
* Internally, project files now have a slightly altered format. Your old projects should work and will be upgraded seamlessly. If you hit a snafu please let Allen know, thanks for your patience.

**Problem**

Projects and configurations are getting a revamp. The current behavior has been evolving organically and is clunky for a couple reasons:

* When you load a project, it's not clear what information/settings come from the project and which come from the pref.yaml. Most of the important stuff is stored with a project, but there is no way to know this and it is impossible to know the exceptions.
* Projects are intended to be fully self-contained, ie loadable without any particular user knowledge or action. However, in some edgier situations (eg multiview projects) you currently have to edit your pref.yaml first so that it "matches" a project in order to load that project. This is less of an issue if you always do the same thing, eg if you always label/track the same number of points. However, if you switch between various types of projects, or if your projects evolve over time, this becomes really painful.
* A persistent configuration file makes sense for application-wide preferences, but not project-specific information that changes from project to project.

**Solution**

The pref.yaml file will be removed. Projects will become fully self-contained and .lbl files will contain all settable/rememberable configuration parameters. Even hotkey specifications will be saved to the projects. (If APT keeps growing, it may make sense at some point to have true application-wide preferences. It seems that this functionality can be added later without harm.)

When you create a project, you will be presented with a UI to specify the project configuration. This is JAABA-like, with explicit controls for primary information (number of views, number of points, etc) and an 'Advanced' table for everything else. This UI is populated with i) the-most-recent-configuration-you-used, or if those don't exist ii) factory defaults. The defaults come from what is now the pref.default.yaml, which may be renamed to config.default.yaml or similar.

After a project is created, most of the project configuration will be mutable. For instance, you will be able to rename points, change labelModes, change trackers, change plot cosmetics, etc. A very select few parameters will be immutable for now: the number of views and number of labelpoints, etc. When a project is saved, the saved configuration is generated from the project state **at that time**, which may differ from the project's initial configuration. 
