## Setting up in Eclipse

Setup Matsim as a Dependency
* Eclipse -> New Project -> Import Projects from Git
* Clone URI: git@github.com:colinsheppard/matsim.git
* Host: github.com
* Authenticate 
* Folder: e.g. C:\Users\Admin\git\matsim
* Then import just the "matsim" and "examples" subfolders as two independent projects
* Finally add "matsim-examples" as a project dependency to "matsim"

Pulling code from github
* Eclipse -> New Project -> Import Projects from Git
* Clone URI: git@github.com:colinsheppard/beam.git 
* Host: github.com
* Authenticate 
* Folder: e.g. C:\Users\Admin\git\beam
* Import as generic project
* Add "matsim" as a project dependency to "beam"

Create gradle project
* Import -> gradle project
* Project root: C:\Users\Admin\git\beam\
