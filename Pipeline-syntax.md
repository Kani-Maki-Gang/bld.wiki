This page is dedicated in explaining the syntax of the pipeline files with examples.

## Top level statements
The list of top level sections for a pipeline are:
- __name__: A name that will be printed on the execution log.
- __runs-on__: The target run platform that can either be `machine` or the name of a docker image.
- __dispose__: A boolean value that when set to true will not clean up after a run. 
   - For machine runs a temporary directory is created under the `.bld/tmp/` path with a uuid directory for the run.
   - For container runs the container itself will not be stopped and removed.
- __working-dir__: The working directory for each executing step, unless it's override by a step.
- __variables__: An array of variables that can be used to dynamically replace sections of a step command.
- __environment__: An array of environment variables that will be set when executing a step command.
- __artifacts__: An array that can configure operations for sending or fetching artifacts from a `container`.
- __steps__: An array of command to execute, pipelines to call or invoke in a server.

Let's take for example the below pipeline, with the file name example.yaml, that needs to run on the current `machine` and list all files in a directory
```yaml
name: Example pipeline 1
runs-on: machine
working-dir: /home/user/target_directory

steps:
- name: List all content of target_directory
  exec:
  - ls
```

## Variables
The previous example is rather specific, we could enhance our pipeline with a variable to either list the content of the target_directory or another one specified when using the `run` subcommand. Below is a configured pipeline with a variable

```yaml
name: Example pipeline with variables 1
runs-on: machine
working-dir: bld:var:directory

variables:
- directory: /home/user/target_directory

steps:
- name: List all content of target_directory
  exec:
  - ls
```

Here we see the syntax for using a Bld variable, configuring its name and default value. It can be used with the `bld:var:` prefix and using the name `directory` for the variable name. You can run the pipeline normally and leave the value as is or you can use the `-v` or `--variable` option of the `run` subcommand 

```bash
$ bld run -p example.yaml -v directory=/home/kvl/another_directory
```

We can define multiple variables
```yaml
name: Example pipeline with variables 2
runs-on: machine

variables:
- first_directory: /home/user/target_directory
- second_directory: /home/user/another_directory
- third_directory: /home/user/yet_another_directory

steps:
- name: List content of all directories
  exec:
  - ls bld:var:first_directory
  - ls bld:var:second_directory
  - ls bld:var:third_directory
```

And set new values using the cli

```bash
$ bld run -p example.yaml -v first_directory=some_path -v second_directory=some_other_path -v third_directory=some_yet_another_path
```

## Environment variables
Just like with variables, environment variables are defined as an array of name and default value, but they can used with the `bld:env:` prefix or use the syntax $ syntax. 

```yaml
name: Example pipeline with environment variables 1
runs-on: machine

variables:
- first_directory: /home/user/target_directory
- second_directory: /home/user/another_directory

steps:
- name: List content of all directories
  exec:
  - ls bld:env:first_directory
  - ls $second_directory
```

And specify a different value using the `-e` or `--environment` of the `run` subcommand

```bash
$ bld run -p example.yaml -e first_directory=some_path -e second_directory=some_other_path
```

## Artifacts
This section can be used to send or fetch files to or from a container created by a run. For example let say we create a pipeline that will create a file in an `ubuntu` container and then fetch it on the current machine.

```yaml
name: Example pipeline for artifacts
runs-on: ubuntu

steps:
- name: Create a sample file
  exec:
  - echo 'hello world' > sample_file

artifacts:
- method: get
  from: /sample_file
  to: /home/user/some_directory
  after: Create a sample file
```

The artifacts section supports methods `get` to retrieve files and `push` to send files to the container. Additionally the `after` section can be omitted in order for the operation to execute before any step.

## Steps
The `steps` section describes a set of commands to be executed, pipelines to be called or invoked. Lets look at an example where there are multiple steps in a pipeline for listing contents of a directory, creating a sample file and using curl to see the IP address of the machine.

```yaml
name: Example pipeline for multiple steps
runs-on: machine

steps:

- name: List the content of directories
  exec:
  - ls ./some_directory
  - ls ./some_other_directory
  - ls ./yet_another_directory

- name: Create a sample file
  exec:
  - echo 'hello world' > sample_file

- name: Curl IP address
  exec:
  - curl ifconfig.me
```

Let's consider now that the above pipeline was called `example-1.yaml` and we wanted all of its steps to be part of another pipeline called `example-2.yaml`, we could call the pipeline as shown below.

```yaml
name: Example pipeline for calling another pipeline
runs-on: machine

steps:
- name: Call another pipeline and list a directory
  call:
  - example-1.yaml
  exec:
  - ls ./some_directory
```
When calling another pipeline internally Bld will execute each step as part of the same runner instance, so context will be passed from parent to child, meaning that variables and environment variables need to be defined for both the parent pipeline and child pipeline in order to their value to be passed on to the child.

Another way to call a pipeline is to define an invoke operation, this means that you specify a bld server that the pipeline will run on. For example, as with the previous 2 pipelines, below is how we would replace a call with an invoke.

``` yaml
name: Example pipeline for invoking another pipeline
runs-on: machine

invoke:
- name: Invoking a server
  server: some_bld_server_name
  pipeline: example-1.yaml

steps:
- name: Call another pipeline and list a directory
  invoke:
  - Invoking a server
  exec:
  - ls ./some_directory
```

Since invoking a pipeline, means that it will execute on another runner, then you have to pass variables and environment variables explicitly.

``` yaml
name: Example pipeline for calling another pipeline
runs-on: machine

variables:
- first_parent_variable: goodevening world
- second_parent_variable: goodnight world

invoke:
- name: Invoking a server
  server: some_bld_server_name
  pipeline: example-1.yaml
  variables:
  - first_variable: hello world
  - second_variable: bld:var:first_parent_variable
  environment:
  - first_env_variable: bld:var:second_parent_variable

steps:
- name: Call another pipeline and list a directory
  invoke:
  - Invoking a server
  exec:
  - ls ./some_directory
```

Remember that the order of execution for a step is always
1. __invoke__
2. __call__
3. __exec__