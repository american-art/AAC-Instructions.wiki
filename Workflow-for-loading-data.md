Now you can use your Karma models to model data automatically in a large dataset.
All the workflow files are under https://github.com/american-art/aac-alignment/tree/master/auto_workflow.

In our server, we have all of the dependencies installed like [this](https://github.com/american-art/aac-alignment/wiki/Workflow-setup-and-usage), though you don't need to do all of those (`Prerequisites` & `Workflow execution` are must). But at least, you need to install `Apache Hadoop`, `Apache Spark` and `Apache Jena Fuseki`, you also need to compile `karma-spark`.

Then, modify [config.py](https://github.com/american-art/aac-alignment/blob/master/auto_workflow/config.py) and [path.sh](https://github.com/american-art/aac-alignment/blob/master/auto_workflow/paths.sh) to your own settings. For each museum, you need to update corresponding `workflow_config_xxx.py` file.

Finally, follow the steps in `Applying models on development triple store` of `Workflow execution` to apply Karma models to data and import them into development version of triple store which can be used to check if the Karma outputs (of format and content) are correct. 
You can use `remote_auto_update_dev_build_only.sh` instead of `remote_auto_update_dev_build_only.sh`, the only difference between these two scripts is that the former one will NOT upload data to triple store. But I strongly suggest you to set up the environment of triple store and import data into it, because you can verify whether the data content and format are correct.
There's NO need to invoke `remote_auto_update_pro.sh` which used for Github synchronization and production version data uploading.