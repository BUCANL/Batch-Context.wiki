**Tutorial Navigation**:
[[1]](tutorial-requirements)
[[2]](tutorial-design)
[[3]](tutorial-creating-htb-files)
[[4]](tutorial-creating-config-files)
[5]
[[6]](tutorial-running-locally)
[[7]](tutorial-running-remotely)
[[8]](tutorial-completed-pipeline)

**Tables of Contents**

[[_TOC_]]

# Local Context Config Files

For local jobs we only need to set one field for our pipeline

* log path(log) - set to `logs`

You can set this field from `File > Batch > Context configuration`.

You should then save it as `config/contextconfig_local.cfg`

[More details on Context Configuration are available]
(https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/wikis/configuration-files#context-configuration-files-cfg)

# Remote Context Config Files
Most of Context Config is related around creating remote profiles so to speak. Each remote context configuration specifies the remote environment profile. 

From `File > Batch > Context configuration` you can edit the Local Context Config File into the remote context config. Ensure that log path is set to `logs`.

The important fields to set are 
* remote_user_name = `<remote username login>`
* remote_exec_host = `<remote_user_name>@<remote_host_name>`
* remote_project_work = `<remote_user_name>@<remote_host_name>:<remote path>`

See [configuration files](configuration-files) for more details

For the authors case using Compute Canada clusters we have:

* remote_user_name = `bk12fy`
* remote_exec_host = `bk12fy@graham.computecanada.ca`
* remote_project_work = `bk12fy@graham.computecanada.ca:~/project/bk12fy/pipeline`

In this case your project root should be in `~/project/bk12fy/pipeline`

You should then save it as `config/contextconfig_local.cfg`

*Updated/Verified by Brad Kennedy on 2017-08-15*

[ :arrow_up: Top of Page](#)  
[ :house: Home](home)