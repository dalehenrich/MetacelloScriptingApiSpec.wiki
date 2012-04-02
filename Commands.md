The general form of the scripting API allows for the specification of the **project**, **version**, and **repository** to be used in a specific command:
```
  Metacello new
    project: 'Sample';
    version: '1.0';
    repository: 'http://example.com/sample';
    <api command>.
```
###project:
###version:
###repository:

##<a name="commit"></a>Commit
###Returns
The **commit** command returns a list of [package specs](Metacellopackagespec).
###Example
```
  Metacello new
    project: 'Sample';
    commit: 'commit comment'.
```
##<a name="dirty"></a>Dirty
###Returns
The **commit** command returns a list of modified [package specs](Metacellopackagespec).
###Example
```
  Metacello new
    project: 'Sample';
    dirty.
```
##<a name="fetch"></a>Fetch
```
  Metacello new
    project: 'Sample';
    version: '1.0';
    repository: 'http://example.com/sample';
    fetch.
```
##<a name="find"></a>Find
###Returns
The **find** command returns a [project spec](Metacelloprojectspec).
###Example
```
  Metacello new
    project: 'Sample';
    find.
```
##<a name="get"></a>Get
###Returns
The **get** command returns a [project](Metacelloproject).
###Example
```
  Metacello new
    project: 'Sample';
    version: '1.0';
    repository: 'http://example.com/sample';
    get.
```
##<a name="load"></a>Load
The **load** command loads the specified version of a project into your image.

For an **.mcz-based** repository, the [**configuration**](Glossaryofterms*wiki-configuration) of the given 
[project](Glossaryofterms#wiki-aproject) 
is loaded from the given repository:
```
  Metacello new
    project: 'Sample';
    version: '1.0';
    repository: 'http://example.com/sample';
    load.
```
The specification for the given 
[version](Glossaryofterms#wiki-metacelloversion)
is resolved from the **configuration** and then the version is loaded.

For a **github-based** repository, the load order and dependency information is obtained from the metacello.json file in the given repository:
```
  Metacello new
    project: 'Sample';
    version: 'master'
    repository: 'github://dalehenrich/sample/core';
    load.
```
The **version** may be the *name of a branch*, *name of a tag*, or *SHA of a commit*. The repository description is parsed according these 
[rules](RepositorySpecDescription#wiki-github).

If no arguments are specified to the **load** command, the **default** [group](Metacellogroupspec) is loaded.
If no **default** group is defined, all of the packages and projects defined in the project are loaded.

If arguments are specified to the **load** command:
```
  Metacello new
    project: 'Sample';
    version: '1.0';
    repository: 'http://example.com/sample';
    load: #( 'Sample-Tests' ).
```
The specified projects/packages/groups are loaded into your image along with any dependent projects and packages.

The **load** command returns a [Metacello **loader**](Metacellospecloader). When printed the the **loader** display the contents
of the [load directive](Metacelloloaddirective) and provides a complete list of the projects and packages loaded into your image:
```
a MetacelloFetchingMCSpecLoader(linear load : 
	atomic load : baseline [MetacelloGitHubProject]
		atomic load : baseline [MetacelloGitHubProject]
			load : External-Core-dkh.2
		load : Sample-Core-dkh.3
		load : Sample-Platform.pharo-dkh.2
		load : Sample-Tests-dkh.2)
```
##<a name="record"></a>Record
###Returns
The **record** command returns a [load directive](Metacellodirective).
###Example
```
  Metacello new
    project: 'Sample';
    repository: 'github://dalehenrich/sample:master/core';
    record.
```
##<a name="regsiter"></a>Register
###Returns
The **register** command returns a [project spec](Metacelloprojectspec).
###Example
```
  Metacello new
    project: 'Sample';
    repository: 'github://dalehenrich/sample:master/core';
    register.
```
##<a name="updates"></a>Updates
###Returns
The **updates** command returns a list of [project spec](Metacelloprojectspec).
###Example
```
  Metacello new
    project: 'Sample';
    updates.
```
##<a name="upgrade"></a>Upgrade
###Returns
The **upgrade** command returns a [load directive](Metacellodirective).
###Example
```
  Metacello new
    project: 'Sample';
    version: 'master';
    repository: 'github://dalehenrich/sample/core';
    upgrade.
```
