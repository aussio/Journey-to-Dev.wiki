## DSL Methods
A definition for a Jenkins Job using the JobDSL plugin starts with defining either a `job`, `view`, or `folder`. These methods are all at the root of Jenkins. Each of these creates a closure that you can add other methods inside of to define the specifics of your job.

In the closure provided to the job methods there are a few top level methods, like `label` and `description`. Others are nested deeper in blocks which represent their role in Jenkins, e.g. the `publishers` block contains all the publisher actions.

DSL methods can be cumulative or overriding, meaning that some methods will add nodes (e.g. `publishers` and `steps`) and some will replace nodes (e.g. `disabled` will replace any existing disabled nodes). Some methods like `scm` and `multiscm` are mutually exclusive. Likewise, when using the `scm` block, only one SCM can be specified.

> **NOTE:** when using these methods, remember that you need to use them in context. I.e. to use the `downstream` method, it needs to be enclosed in a `publishers` context.

> **Note:** The full XML can be found for any job, view or folder by taking the Jenkins URL and appending `/config.xml` to it. We find that creating a job the way you like it, then viewing the XML is the best way to learn what fields you need.)

## freeStyleJob
`freeStyleJob` (or the alias `job`) is the top-level method for creating a new job. The API documentation for this method and its sub-methods can be found here: https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob .

While the full list of sub-methods can be seen at the link above, below are some of the most commonly-used ones (by us at least):

### concurrentBuild
Allows Jenkins to schedule and execute multiple builds concurrently. For any of our Pull Request jobs, this makes perfect sense to use. In no way are these jobs needing to be blocked by prior jobs. In the case of builds to master, it may make sense to *not* have this so that master is built in the same sequence that it was merged into GitHub, allowing GitHub to have covered any potential merge conflicts and such.

### description
Just sets the description for a job.

### environmentVariables
Adds environment variables into the environment for a particular build.

You can either pass in a handful of environment variables directly like so:
```
job('example-1') {
    environmentVariables(FOO: 'bar', TEST: '123')
}
```
Or you can load them from a Java-style .properties file like so:
```
job('example') {
    environmentVariables {
        propertiesFile('build.properties')
    }
}
```
With the .properties file looking something like this:
```
user=Crunchify
company1=Google
company2=eBay
```

Of note, you can also [execute arbitrary Groovy code](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-environmentVariables-groovy) to generate the value of the environment variable.

### label
Label which specifies which nodes this job can run on. If null is passed in, the label is cleared out and the job can roam. Labels of note for us would be:
 - **docker**: The nodes we run our docker-contained jobs on
 - **vagrant**: The mac-mini we run the Vagrant build/test jobs on
 - **precise**: Where the php-5.3/Ubuntu-12.04 tests are run
 - **trusty**: Where the php-5.5/Ubuntu-14.04 tests are run

### properties
Adds other custom properties to the job (random stuff). The most-used one that I really see is the sidebar links, which really is nothing more than a link to related stuff for that job. Not super useful.

### publishers
Adds post-build actions to the job. This can be anything, and the name "publishers" is quite misleading, heh. This includes:
 - [archiving jUnit results](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-publishers-archiveJunit)
 - [archiving other artifacts](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-publishers-archiveArtifacts)
 - [downstream jobs](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-publishers-downstreamParameterized) - this is obviously extremely useful for making custom pipelines.
 - [post-build scripts](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-publishers-postBuildScripts) - running arbitrary scripts after the build is completed. For example, maybe ensuring that you clean up after docker.
 - [retryBuild](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-publishers-retryBuild) - retry build with limited number of retries and exponential backoff. :D
 - Tons of other things!

### scm
Allows a script to checkout source code from a SCM source. scm>git is all we use.
 - [git](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-scm-git) - requires at least the `remote>github` and `remote>credentials` methods to connect properly.
   - [remote](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-scm-git-remote) - add the remote (GitHub for us) to use.
     - **credentials** - Since we hold our creds within Jenkin's secrets store, we simply need to reference that here with something like: `credentials('ssh-github')`
     - [github](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-scm-git-remote-github) - Sets a remote URL for a GitHub repository. Example: `github('wpengine/JourneytoDev', 'ssh')`
     - [refspec](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-scm-git-remote-refspec) - needed if you are wanting to run the job on a particular commit and not the HEAD of the branch. So this is needed for running properly on PR builds. The following gets it working when triggered from a PR: `refspec('+refs/pull/*:refs/remotes/origin/pr/*')`
   - [branch](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-scm-git-branch) - Specify the branches to examine for changes and to build. Should be `branch('${sha1}')` for PR builds.

### steps
Add build steps to the job. This is the method that adds most of the typical work that you think of Jenkins doing for you. Stuff like running commands on the command line or injecting environment variables into the build's environment. Mostly, shell commands. ;)
 - [shell](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-steps-shell) Runs a shell script. Can run from a file in the repo as well.

### triggers
When the job should be run automatically. All jobs can be run manually by clicking the "Build" button within Jenkins, but this method defines when Jenkins should automatically run the job.
 - [upstream](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-triggers-upstream) - Run the job when another job finishes. Possible thresholds are 'SUCCESS', 'UNSTABLE' or 'FAILURE'.
 - [cron](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-triggers-cron) - run the job on a regular interval
 - [githubPush](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-triggers-githubPush) - runs jobs on push notifications from GitHub. This one is obviously used a lot.
 - [pullRequest](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-triggers-pullRequest) - Builds pull requests from GitHub and will report the results back to the pull request. The pull request builder plugin requires a special Git SCM configuration
   - [permitAll](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-triggers-pullRequest-permitAll) - Build every pull request automatically without asking.
   - [useGitHubHooks](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-triggers-pullRequest-useGitHubHooks) - Checking this option will disable regular polling for changes in GitHub and will try to create a GitHub hook.

### wrappers
Add pre/post actions to the job. This does tons of random stuff. Some examples I'm seeing used by us are:
 - [colorizeOutput](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-wrappers-colorizeOutput) - allow ANSI colors in the Console Output within Jenkins
 - [preBuildCleanup](https://jenkinsci.github.io/job-dsl-plugin/#path/freeStyleJob-wrappers-preBuildCleanup) - cleans up the Workspace for the jenkins job prior to running the next job. This ensures that your Workspaces are always pristine with each new run.
