# Adding a new language
There are three different repositories involved in adding a new language.
To make it easier to add new languages it is not required to compile and test your changes to the below repositories, you could potentially add a new language using only the github editor. Don't worry if you make a mistake in the pull request, new languages will be tested and any mistakes will be corrected before deployment.  Good luck.

### [glot-containers](https://github.com/prasmussen/glot-containers)
A docker image which has the compiler / interpreter for the new language has to be added. Using an official or a well maintained image as the baseimage is recommended. For languages that don't have a good baseimage, a distro of your choice can be used, but try to keep the image size small. A glot user and the code-runner binary has to be added to the image, see example below how to do this.

### [glot-code-runner](https://github.com/prasmussen/glot-code-runner)
The code-runner runs inside the docker image and compiles and runs code for the given language. A run function has to be added. The function receives a list of filepaths to all the files that is to be run, and returns stdout, stderr and any errors. Most compilers / interpreters only need to know about the first file. See simple example below or more advanced examples in the repository.

### [glot-www](https://github.com/prasmussen/glot-www)
To add the language to the glot.io website a handful of function clauses has to be added to `Model/Language.hs`. If a svg logo is available it can be put into the `static/img/` folder. A png with 380px width can also be added, this is used for open graph meta tags, etc. The png can be created from the svg using this command: `rsvg-convert -w 380 language.svg -o language.svg.png`. See example below.

##### Examples
- [glot-containers](https://github.com/prasmussen/glot-containers/commit/162a7d9a2909f555192029176192f0dbeff32c9f)
- [glot-code-runner](https://github.com/prasmussen/glot-code-runner/commit/fbbc597dacd84282baa5ad05dbb526707267d86d)
- [glot-www](https://github.com/prasmussen/glot-www/commit/8b41119c822bc841b8a0a0b09176806fff2b05ba)