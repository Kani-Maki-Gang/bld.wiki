Bld is a CI/CD tool that targets to build pipelines both in a local environment and in a server. 

A couple of years back when setting up a home lab, I had the problem where all the CI/CD projects where either cloud only or a local deployment required to run a server. So the inception for the tool was to have be able to run pipelines locally the same way they would run on a server. Once that was done, a server mode was added in order to dispatch builds on other machines.

If you have followed the Building page of the wiki and have a Bld binary available, you can execute the below commands to initialize a Bld directory.
```bash
$ bld init
```
This will create a .bld directory with 2 files
- `config.yaml` Which contains the configuration for the current directory
- `default.yaml` The default pipeline which simply echos a 'hello world'

To test out the default pipeline simply execute
```bash
$ bld run -p default.yaml
```
The pipeline will execute on your machine, but it can be changed to target a docker container. Below is the same default pipeline but having the `runs-on` section changed to target an `ubuntu` docker image, just make sure it is installed.

```yaml
name: Default Pipeline
runs-on: ubuntu
steps: 
- name: echo 
  exec:
  - echo 'hello world'
```
