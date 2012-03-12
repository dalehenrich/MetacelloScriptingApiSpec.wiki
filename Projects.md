##<a name="aproject"></a>A Project
**A Project** is a collection of [Monticello packages](Monticellopackage) and [required projects](#requiredprojects). **A Project** has a name and is managed with a [Metacello configuration](#configuration).

##<a name="configuration"></a>Metacello Configuration
A **Metacello Configuration** is a [Monticello package](Monticellopackage) whose name follows the convention of prefixing the project name with 'ConfigurationOf'. The **ConfigurationOf** package contains a single class of the same name.

The methods in the **ConfigurationOf** class define a collection of [project versions](#projectversion). When executed the methods produce an instance of the class [MetacelloProject](Metacelloproject).

##<a name="projectversion"></a>Project Version
A **Project Version** is a declarative definition of the exact versions of [Monticello packages](Monticellopackage) and versions of [required projects](#requiredprojects) that make up a particular **Project Version**.

Typically, a project version is made up of two components: a [baseline version](#baselineversion) and a [literal version](#literalversion).

##<a name="baselineversion"></a>Baseline Version
A **Baseline Version** defines project structure:

 * [project repository](#projectrepository)
 * package and [required project](#requiredprojects) dependencies
 * [package groups](packagegroups)

##<a name="literalversion"></a>Literal Version

##<a name="yourproject"></a>Your Project
**Your Project** is the project that you are working on. You are intimate with the details of the project and you use the [project configuration](Configuration) to record your knowledge of the relationships between the  [Monticello packages](Monticellopackage) and [required projects](#requiredprojects) that make up **Your Project**, so that others may load and use your project effectively.

##<a name="loadedprojects"></a>Loaded Projects
**Loaded Projects** is the list of [projects](#aproject) that are currently loaded in your image. The list may or may not be directly related to what you are doing. Some projects provide development environment features, some projects are there for fun, some projects are there to support [**Your Project**](#yourproject). 

##<a name="requiredprojects"></a>Required Projects

##<a name="projectrepository"></a>Project Repository

##<a name="packagegroups"></a>Package Groups

