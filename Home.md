Welcome to my dspace-tools wiki!  These are tools that I've developed to help me develop, test, and operate DSpace.

Running this is kind of a puzzle at the moment, because it isn't packaged properly for use.  You need com.markhwood:commons and commons-cli:commons-cli on the classpath along with this.  In development I've been running it this way:

    mvn exec:java -Dexec.mainClass=com.markhwood.launcher.Launcher -Dexec.args="generate-items structure-out.xml"

'exec.args' is the command line arguments for the tool.  So the above runs the 'generate-items' tool with 'structure-out.xml' as input.

No arguments at all yields a list of the known tools.  Each tool responds to '-h' by giving help, as you might expect.

There will be real documentation someday, I promise.