Azure devops pipelines lets us run PUMA automatically. This is configured with the azure.yml file in the root directory. The workflow is along the lines of:

- Spin up a vanillla ubuntu VM in Azure.
- Check out the code.
- Check out the configs from a private repo (these have API keys in them).
- Check out the cache from a private repo (these are not allowed to be public due to licencing rules).
- Install some dependencies.
- Run the pipeline.
- Commit the newly downloaded file to the cache repo.
- Commit the newly generated web files to the web branch.