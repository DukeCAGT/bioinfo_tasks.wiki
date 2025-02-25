[Apptainer](https://apptainer.org/index.html) (formerly known as *Singularity*) is a container technology, like Docker, but designed for HPC environments. It allows someone to bundle a program and all of its dependencies into a single file (an "image") that can be run similar to running the program directly. The organization changed names, but the command-line program is still `singularity`.

RCC supports running singularity images by default -- work nodes have the `singularity` command in the path. 

## Running Singularity

(Given appropriate permissions) a singularity image can be run just like regular program. If you don't need to use any singularity options you can simply run `./image.sif [program options]` where `image.sif` is the _s_ingularity _i_mage _f_ile.

If you do need to use some singularity options, you can run the image with `singularity run [singularity options] image.sif [program options]`.

Here is [Full documentation](https://apptainer.org/docs/user/latest/) of `singularity run`.

## Building a Singularity Image

While RCC can run singularity images it cannot be easily used to create images. Creating a singularity image requires root access so the best way to build your own images is on a local machine. If you run Linux you can [install singularity](https://apptainer.org/docs/user/latest/quick_start.html#installation) and do this directly. If you don't run Linux you can do this in a VM . Singularity has [vagrant VMs](https://singularity.hpcng.org/admin-docs/3.7/installation.html#singularity-vagrant-box) you can install to build your container images in.

To build a singularity image you first need a [definition file](https://apptainer.org/user-docs/master/definition_files.html) Staring with a base image this describes the steps to get all the software your program needs to run installed. [CRADLE](https://github.com/ReddyLab/CRADLE/blob/main/cradle_singularity.def) has a file that uses Alpine Linux (a bare-bones distribution) as a base. The `%post` section contains a shell script that downloads CRADLE and all its dependencies. The `%runscript` contains a small shell script that defines what happens when a compiled images is run.

This is singularity's [Build documentation](https://apptainer.org/user-docs/master/build_a_container.html). If you installed a vagrant VM you'll run the instructions in that document from inside that VM.

