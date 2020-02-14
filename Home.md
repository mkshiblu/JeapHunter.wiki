Welcome to the ExceptionPattternDetector wiki!


Resources

1. Hands-on Tutorial on Eclipse plugin (Slides)

https://drive.google.com/open?id=1-F5Slk-3BSEc_nKOnxeLyFfsYT018m95


- Needed dependencies
````
org.eclipse.jdt.core
org.eclipse.core.resources
org.eclipse.core.runtime
org.eclipse.ui.console
org.eclipse.jdt.launching
````


- How to add workspace projects

````java
IWorkspace workspace = ResourcesPlugin.getWorkspace();
IWorkspaceRoot root = workspace.getRoot();
IProject[] projects = root.getProjects();
IPackageFragment[] packages = JavaCore.create(project).getPackageFragments();
ICompilationUnit iunit[] = packageFragment.getCompilationUnits()
CompilationUnit parsedCompilationUnit = parse(iunit);
````