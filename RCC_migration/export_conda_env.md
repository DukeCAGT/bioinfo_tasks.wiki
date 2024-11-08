If after the data migration you find unsolvable issues, or simply want to move your old environment to a new location (under a different distribution), read below.

Whether you primarily use `python` or `R`, chances are you have an old `conda` environment that you might want to migrate to a newer Miniforge3 distribution. Here are the steps we recommend:
    
1. **Export the list of packages installed in the target conda environment**. Let's assume we want to migrate Keith's *encode* environment. We will use the following commands (commented):
    - First, export the list of installed packages. The `--from-history` argument ensures we only pin specific package versions when we originally specified them. 
        ```sh
        $ source /data/reddylab/Keith/software/miniconda3/bin/activate encode 
        (encode) $ conda env export --from-history --name encode > keith_encode.yml
        ``` 
    - Let's take a look inside of the YAML file:
        ```sh
        $ cat <(head keith_encode.yml) <(echo "[...]") <(tail keith_encode.yml)
            name: encode
            channels:
            - bioconda
            - defaults
            dependencies:
            - _libgcc_mutex=0.1
            - _openmp_mutex=4.5
            - _r-mutex=1.0.1
            - anyio=4.2.0
            - argcomplete=3.2.2
            [...]
            - bioconda::bioconductor-csaw
            - bioconda::bioconductor-plyranges
            - bioconda::bioconductor-plotgardener
            - bioconductor-rmspc
            - conda-forge::dotnet
            - bioconda::bioconductor-deseq2
            - conda-forge::r-ggally
            - bioconda::bioconductor-enrichedheatmap
            - r-dendextend
            prefix: /data/reddylab/Keith/software/miniconda3/envs/encode
        ```
        A few things to notice. 
        - This `miniconda3` environment used the default`s` channel. This has been common practice until recently, but its usage is now discouraged and instead we should use `conda-forge` (for more info see [this article identifying the issue](https://www.theregister.com/2024/08/08/anaconda_puts_the_squeeze_on/) and [this discussion on Reddit](https://www.reddit.com/r/bioinformatics/comments/1emekxo/anaconda_licensing_terms_and_reproducible_science/). If you don't see the `- defaults` entry under the `channels` you are good to go. But if you do, please remove it.
        - The `prefix` in the last line will be ignored when you try to restore the environment, but it is good to have it as record of the exported environment

2. **Recreate the environment under another distribution**. Finally, one can restore the packages included in the exported environment. In RCC, there are system-wide `conda` and `mamba` executables that can be used to create user-controlled environments, like:
```sh
$ mamba env create \
    --prefix=/data/reddylab/Alex/software/miniforge3/envs/keith_encode  \
    -f keith_encode.yml
```
