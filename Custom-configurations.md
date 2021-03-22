If you have the need to run *nf-LO* in a custom cluster or computing environment, then you need to generate a custom nextflow configuration file.
The preparation of such files is explained in detail in the [nextflow documentation](https://www.nextflow.io/docs/latest/config.html), but it can be complicated. Though we are happy to help adding custom configurations and pre-sets, if you want to test the different configurations locally, we recommend to clone the repository and run it locally, making the changes to the configurations on the go.
To do so, git clone the repository:
```
git clone https://github.com/evotools/nf-LO.git
```

After you edited the `nextflow.config` file to make it suited to your computation environment, you can test it locally by pointing to the `main.nf` file in the nf-LO folder:
```
nextflow run ./nf-LO/main.nf -profile test,docker
```

In case you need help in preparing the configuration files for you system, let us know in the issues and we will try to help!