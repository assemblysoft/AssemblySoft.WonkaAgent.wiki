Welcome to the AssemblySoft.WonkaAgent wiki!

website: AssemblySoft.WonkaBuild
 - contains api for getting hold of the initial set of tasks
 - uses application settings (azure) for the storageConnectionString

-AssemblySoft.Agent runs and calls 'GetDefinition', using the name of the project configured under: 'task' config setting
 - uses configuration settings for the various api endpoints
 - calls into /api/tasks/definition to obtain a TaskModel, passing in whether to load that from file storage or blob storage
[use blob storage parameter] - looks for root 'task-definitions' container, iterates through virtual blob directories until it finds a named .tasks (blockblob). Expects at least 3 levels deep as sets the project name as parts

[-3]. 

blob container: task-definitions
Virtual directories: <Your project Area>\<Your Project>\<Your Version>\

Blobs:
e.g 'Developer-Setup.tasks' (these are the initial set of tasks that will be run)
Developer-Setup.zip (this contains the binaries and scripts, if required, to fulfill above)
 - Naming convention used here for the zip archive that matches the name name of the .tasks file


Directories:
agent - the local agent, configured with the project name - this will be copied to the local target machine i.e dev
blob - contains the files, along with the directories they were built in. For the cloud, only the 2 files above are required
bootstrap - contains .reg files which configure the directory to pull in the local tasks and dependencies
local:
 - tasks:  the suite of tasks .local.tasks and dlls built specifically by the custom build project
 - scripts: 
 - assets: all the directories, which may also contain scripts that are required
 - agent: the agent to be run by the dev / end user
config - the essential files for both the website and agent. **NOTE - after getting code from source control, add these over the top with all the necessary settings
 - website: web.config
 - agent: app.config



blob (core tasks) - for building the blob
--------------------------
1) the .tasks definition
2) zipped archive of the assets, scripts and tasks directories.

bootstrap
------------------
needs manually running before firing off the agent to setup the network path for the local files (see below)
also contains key settings, such as the developers working directory for a developer setup


local  - this gets copied for network consumption (local network tasks) - local set of tasks, assets, scripts and the agent that will run both sets of tasks
-------------------------------
the .tasks definition that will run locally
this gets deployed to a share on the network. the location of the share is in the bootstrap .reg

i.e \\<Your Share root>\Your share path\



## Getting started
--------------------
1)
configure and run bootstrap .reg
i.e agent-Developer-Setup.reg
 - This will contain a path to obtain further dependencies (tasks and binaries etc.)

2)
The first thing the blob tasks will need is the Source-Dependencies directory, where to get hold of more tasks and dependencies
i.e
"Source-Dependencies"="\\\\<Your share path>\\<your share directories>"
This can also be a local path during development to keep things snappy

3)
"Development-Working-Directory"="C:\\dev-test"

4)
Will then need to have configured the local tasks and ensure the build project has been built and the correct dlls are in the tasks directory
The blob tasks will take care of copying the core wonka dlls in