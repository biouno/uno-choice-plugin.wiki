###Uno-Choice code-base changes in v0.22 break backward compatibility
Nothing new here. We decided to make a fresh start with the code base as we are preparing to release Uno-Choice v1.0 to the Jenkins community. It was time for some serious refactoring of the code to bring along common threads and introduce a more robust testing framework.

###My project migration challenge
As an early adopter and experimenter of Uno-Choice for almost a year now, I had accumulated more than a dozen Jenkins projects with heavy use of Uno-Choice parameters (up to 7 sometimes!). Not only that, but many of these projects are in 'production' with many people accessing them on a daily basis. The main application of Jenkins, in my case, is life-sciences applications with a heavy dose of R-analytics. These applications require a dynamic and complex user-interface, something that only Uno-Choice has been able to deliver in a single plugin! My challenge now is to migrate all of these projects to the new code-base as we move the Uno-Choice plugin forwards.

###Considering migration strategies
The recommendation was to not import previous Uno-Choice version projects into a Jenkins instance with the new  v0.22 Uno-Choice plugin installed. Any attempt to do that is destined to be met with problems due to the class differences between the old and new version. 

So, the only option is to start creating new 'parallel' Jenkins projects and copy as much as possible from the one to the other. But even that is difficult, as a version of Jenkins hosting the new plugin would not be able to import the old projects even for inspection. You would need another instance of Jenkins still running the old version plugin to even just open and inspect them. 

So two instances of Jenkins, two versions of the Uno-Choice plugin and a few strong cups of coffee to take you through the inspect and copy-paste process! Unless there is a better way?

###Refactoring Uno-Choice xml
How about if we decide to directly refactor the project config.xml files without involving Jenkins?

Well, I would not recommend doing this working with xml directly, but I would be willing to attempt it with a tool like [XMLNotepad](https://xmlnotepad.codeplex.com/).

The advantage of [XMLNotepad](https://xmlnotepad.codeplex.com/) is that it displays a coherent xml tree and allows you to edit the xml as nodes, elements and attributes easily moving and copying them from one file to another. This is a big advantage when you try to work with complicated xml files such as the config.xml from Jenkins that could potentially contain bits of code etc.

The structure of a rather complicated config.xml file looks a lot less intimidating in XMLNotepad!

[[images/configInXmlNotepad.jpg]]

And expanding one of the nodes you can easily navigate, review and edit each element and attribute value shown in the right panel.

[[images/xpandedCascadeNode.jpg]]

But what makes XMLNotepad even more useful for this refactoring job is its ability to copy, paste, move and delete nodes, elements and attributes at any level of granularity you desire. Furthermore **you can work simultaneously with more than one open files** and perform operations between files with 'drug and drop' ease.

To be continued....