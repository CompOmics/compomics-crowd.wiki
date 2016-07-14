## Operations


# Pushing jobs to be executed behind the screen saver

This can be done by running a command line and executing the following command : 

```
java -cp compomics-crowd-x.y.z.jar com.compomics.compomicscrowd.DeNovoTaskLauncher -spectrum_file [your mgf file] -id_param [your id parameter file]
```

**Note** the id_param parameter is optional. A default settings file will be applied when absent.

# Retrieving results

This can be done by running a command line and executing the following command : 

```
java -cp compomics-crowd-x.y.z.jar com.compomics.compomicscrowd.DeNovoResultProcessor -output_folder [the desired output folder] 
```

**Note** the id_param parameter is optional. By default the results will be downloaded to '[USER_HOME]/pladipus/screensaver/denovo'