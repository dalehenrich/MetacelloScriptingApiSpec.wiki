##<a name="aproject"></a>A Project
**A Project** is a collection of [Monticello packages](#monticellopackage) and 
[external projects](#externalprojects). **A Project** has a name and is managed with a [Metacello ConfigurationOf](#configuration).

**@@ I understand that a collection of Monticello packages and external projects is called a baseline. Shouldn't a project be a name + versions + baselines?**

##<a name="yourproject"></a>Your Project
**Your Project** is the project that you are working on. You are intimate with the details of the project and you use the [**ConfigurationOfYourProject**](Configuration) to record your knowledge of the relationships between the  [Monticello packages](#monticellopackage) and 
[external projects](#externalprojects) that make up **Your Project**, so that others (less familiar with the intimate details) may load and use your project efficiently.
**@@So, a project is closely tied to a configuration? Does it need to be so? I have the impression that we are trying to get away from configuration, don't we?**

##<a name="configuration"></a>ConfigurationOf
A **Metacello ConfigurationOf** is a [Monticello package](#monticellopackage) whose name follows the convention of prefixing the project name with 'ConfigurationOf'. The **ConfigurationOf** package contains a single class of the same name.
**@@What about the baselines?**

The methods in the **ConfigurationOf** class define a collection of [Metacello versions](#metacelloversion). When executed the methods produce an instance of the class [MetacelloProject](#metacelloproject).

##<a name="metacelloproject"></a>Metacello Project
A **Metacello Project** is produced by sending the **#project** message to a [configuration class](#configuration), as follows:
```
ConfigurationOfSample project.
```
##<a name="metacelloversion"></a>Metacello Version
A [**Metacello Version**](#metacelloversion) is produced by sending the **version:** message to a [Metacello Project](#metacelloproject) as follows:
```
ConfigurationOfSample project version: '1.0'.
```
A **Metacello Version** is a declaration of the [Monticello package](#monticellopackage) versions and 
[external project](#externalprojects) versions that comprise the **Metacello Version**.

A **Metacello Version** is defined by two components in a [**Metacello ConfigurationOf**](configuration): a [baseline version](#baselineversion) and a [literal version](#literalversion).

A **Metacello Version** may be:
**@@Not clear to me what are the differences between load, fetch and record. Load install it in the image? Fetch simply download the mcz files? Record is just the info about what has to be downloaded? I think this should be clear**
  * [loaded](Commands#wiki-load)
```
(ConfigurationOfSample project version: '1.0') load.
```
  * [fetched](Commands#wiki-fetch)
```
(ConfigurationOfSample project version: '1.0') fetch.
```
  * [recorded](Commands#wiki-record)
```
(ConfigurationOfSample project version: '1.0') record.
```

##<a name="baselineversion"></a>Baseline Version

A **Baseline Version** defines project structure:

 * [project repository](#projectrepository)
 * [package](#monticellopackage) and [external project](#externalprojects) dependencies
 * [package groups](packagegroups)

Here is a sample specification for a **Baseline Version**:
```
<version: '1.0-baseline'>
spec
      for: #'common'
      do: [ 
          spec blessing: #baseline.
          spec
              project: 'External'
              with: [ 
                  spec 
                      version: '1.0-baseline';
                      repository: 'http://example.com/external' ].
          spec
              package: 'Sample-Core' with: [ spec requires: 'External']; 
              package: 'Sample-Tests' with: [ spec requires: 'Sample-Core' ].
          spec
              group: 'default' with: #('Sample-Core') ].
```
##<a name="literalversion"></a>Literal Version

A **Literal Version** defines the explicit version for each [Monticello package](#monticellopackage) and 
[external project](#externalprojects).

Here is a sample specification for a **Literal Version**:
```
<version: '1.0' imports: #('1.0-baseline')>
spec
      for: #'common'
      do: [ 
          spec blessing: #release.
          spec project: 'External' with: '1.0'.
          spec
              package: 'Sample-Core' with: 'Sample-Core-dkh.398'; 
              package: 'Sample-Tests' with: 'Sample-Tests-dkh.15' ].

```
##<a name="monticellopackage"></a>Monticello Package
A **Monticello Package** is a [snapshot](#monticellosnapshot) of Smalltalk classes and method definitions.

A **Monticello Package** has a name and a specification for the [snapshot](#monticellosnapshot) contents. 
By default, the following rules are applied against all classes and methods in an image:

  * include the class in the snapshot, if the category begins with the name of the **Monticello Package**
  * if a class is included in the snapshot, include all methods defined in the class except those belonging to a protocol whose name begins with '\*'
  * include a method in the snapshot if the method protocol begins with a '\*', followed by the name of the **Monticello Package** (ignoring case)

##<a name="monticellosnapshot"></a>Monticello Snapshot

A **Monticello Snapshot** may be saved to disk as:

 * a [**mcz file**](#mczfile) in a [**Monticello mcz repository**](#mczrepository) 
 * a [**package directory**](#packagedirectory) in a [**FileTree repository**](#filetreerepository).

##<a name="mczfile"></a>Mcz File
An **Mcz File** contains a serialization of the Smalltalk objects that make up the [**Monticello Snapshot**](#monticellosnapshot). The serialized data stream is stored as a member in a zip file.

An **Mcz File** represents a particular version of a [**Monticello Snapshot**](#monticellosnapshot).

The name of an **Mcz File** includes the **package name** (*ConfigurationOfFileTree*), **author** (*dkh*), and **version number** (*14*):
```
ConfigurationOfFileTree-dkh.14.mcz
```
##<a name="mczrepository"></a>Mcz Repository
An **Mcz Repository** is a repository for a collection of [**Mcz Files**](#mczfile). [Versions](#mczfile) for multiple [**Monticello packages**](#monticellopackage) may be stored in a single repository:
```
+-repository
  +-ConfigurationOfFileTree-dkh.14.mcz
  +-ConfigurationOfFileTree-dkh.13.mcz
  +-ConfigurationOfFileTree-dkh.12.mcz
  +-MonticelloFileTree-Core-dkh.36.mcz
  +-MonticelloFileTree-Core-dkh.35.mcz
  +-MonticelloFileTree-Core-dkh.34.mcz
  +-MonticelloFileTree-Core-dkh.25.mcz
  +-MonticelloFileTree-Core-dkh.21.mcz
  +-MonticelloFileTree-Core-dkh.20.mcz
  +-MonticelloFileTree-GemStone-Extensions-revelations.11.mcz
  +-MonticelloFileTree-Core-dkh.35.mcz
  +-MonticelloFileTree-Core-dkh.34.mcz
```

##<a name="packagedirectory"></a>Package Directory
A **Package Directory** maps the [**Monticello Snapshot**](#monticellosnapshot) content to files and directories:
```
+-Sample-Core.pkg\
  +-snapshot\
  | +-classes\
  | | +-SampleCore.class\
  | |   +-SampleCore.st
  | |   +-instance\
  | |     +-author.st
  | +-extensions\
  |   +-Object.class\
  |     +-instance\
  |       +-isSample.st
  +-.filetree
  +-categories.st
  +-initializers.st
  +-package
  +-version
```
The **Package Directory** records the same information as an [**mcz file**](#mczfile). Packages that are stored in a **Package Directory** can be copied to an [**mcz file**](#mczfile) (and back) with no loss of information.

Storing a [**snapshot**](#monticellosnapshot) on disk opens the way for using traditional [Source Code Management](http://en.wikipedia.org/wiki/Source_code_management)(SCM) systems like [Apache Subversion](http://subversion.apache.org/), [Git](http://git-scm.com/), and [Mercurial](http://mercurial.selenic.com/) for managing Smalltalk source code.

##<a name="filetreerepository"></a>FileTree Repository

A **FileTree Repository** is a repository for a collection of [**package directories**](#packagedirectory):
```
+-FileTree
  +-repository/
  | +-metacello.json
  | +-ConfigurationOfFileTree.st
  | +-MonticelloFileTree-Core.pkg\
  | +-MonticelloFileTree-GemStone-Extensions.pkg\
  | +-VersionOfFileTree.st
```
The **FileTree Repository** differs from the [**Monticello mcz repository**](#mczrepository) in that a  **FileTree Repository** only stores one version of each [Monticello package](#monticellopackage).

This approach is consistent with the the way that a **version** in a traditional SCM includes all of the files and directories within a particular directory structure. 

With a traditional SCM, all of the packages in the **FileTree Repository** are versioned together, so it becomes unnecessary for Metacello to specify a [literal version](#literalversion). Consequently, managing a full [configuration](#configuration) for projects stored in a **FileTree Repository** is overkill.

On the other hand, the [baseline version](#baselineversion), which specifies the dependencies between [packages](#monticellopackage) and 
[external projects](#externalprojects) is still necessary and important.

The [packages](#monticellopackage) and 
[external projects](#externalprojects) are managed with a [Metacello VersionOf](#versionof).

##<a name="versionof"></a>VersionOf

A **Metacello VersionOf** is a [Monticello package](#monticellopackage) whose name follows the convention of prefixing the project name with 'VersionOf'. The **VersionOf** package contains a single class of the same name.

The methods in the **VersionOf** class define a single [baseline version](#baselineversion) for the project.
When executed the methods produce an instance of the class [MetacelloProject](#metacelloproject).

Unlike the [**Metacello ConfigurationOf**](#configuration), the **VersionOf** class is not loaded as part of the package load process.

The  **Metacello VersionOf** is used to produce the [**Metacell JSON**](#metacellojson) file.

##<a name="metacellojson"></a>Metacello JSON

The following JSON specification:
```
{"baseline" : [ 
      {"common" : 
          [ 
          {"githubs" : [ 
              { "External" : { 
                  "repositories" : [ "github://dalehenrich/external/core"]}}]},
          {"packages" : [ 
              { "Sample-Core" : { 
                  "requires" : ["External"],
                  "includes" : ["Sample-Platform"]}},
              { "Sample-Platform" : { 
                  "requires" : ["Sample-Core"]}},
              { "Sample-Tests" : { 
                  "requires" : ["Sample-Core"]}}
              ]}
           ]}
       ]}
]}
```
is equivalent to the following [baseline version specification](#baselineversion):
```
<version: '1.0-baseline'>
spec
      for: #'common'
      do: [ 
          spec blessing: #baseline.
          spec
              project: 'External'
              with: [ 
                  spec 
                      version: '1.0-baseline';
                      repository: 'http://example.com/external' ].
          spec
              package: 'Sample-Core' with: [ spec requires: 'External']; 
              package: 'Sample-Tests' with: [ spec requires: 'Sample-Core' ].
          spec
              group: 'default' with: #('Sample-Core') ].
```

The JSON file is produced by executing the following against the
**VersionOf**:
```
(FileDirectory on: '/opt/git/filetree/repository')
    newFileNamed: 'metacello.json' 
    do: [:fileStream |
        MetacelloFileTreeConstructor 
            convert: VersionOfSample project 
            version: 'baseline' 
            toJsonOn: fileStream ].
```


##<a name="loadedprojects"></a>Loaded Projects
**Loaded Projects** is the list of [projects](#aproject) that are currently loaded in your image. Once a project has been loaded into
your image, the **Metacello Scripting API** will neither upgrade nor downgrade the version of the project, even if a project that is being loaded 
*requires* a later version of the **Loaded Project**. 

This is a departure from what Metacello does when loading a version using:

```Smalltalk
(ConfigurationOfXXX project version: '1.0') load.
```

When loading a version a version *the old way*, Metacello will upgrade the version of an already loaded project.

You can explicitly upgrade a project by using the [upgrade](Commands#wiki-upgrade) command.

##<a name="registeredprojects"></a>Registered Projects
**Registered Projects** is a list of [**external project**](#externalprojects) specifications for [projects](#aproject) that are not 
yet loaded into your image. When an attempt is made to load a **registered project**, the *registered specification** is used instead
of the specification from the [configuration](#configuration).


##<a name="externalprojects"></a>External Projects
**External Projects** refer to projects that [your project](yourproject) depends upon.

##<a name="projectrepository"></a>Project Repository
The **Project Repository** is the repository where your configuration and packages are stored/

##<a name="packagegroups"></a>Package Groups
A **Package Group** is a named list of package, projects or other groups. The *group name* may be used anywhere that a name is used within a specification.

