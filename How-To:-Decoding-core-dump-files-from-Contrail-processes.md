A core dump file can be generated when an unrecoverable failure happens that results in a process crash (fatal exception), or when we use gcore utility to generate a core dump file for a particular process in runtime.


A core dump file holds a copy of all the process in-memory data structures in the moment it was produced.

It is therefore a relevant data source to investigate what caused the process to fail (if that was the case).


### 1. Preparing the environment 

Starting from a newly provisioned Ubuntu VM 18.04 or 20.04, run ansible playbook `install-ubuntu-packages.yaml` to install all the packages required, including docker. We will refer to this VM as `gdb-box` and its IP is `10.85.60.28`.


Ensure the VM is accessible using ssh passwordless login, which can be achieved by copying user's key using `ssh-copy-id` as shown below.

```
cleocadio@cleocadio-mbp ~ % ssh-copy-id -i ~/.ssh/id_rsa root@10.85.60.28
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/Users/cleocadio/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
root@10.85.60.28's password:

Number of key(s) added:        1

Now try logging into the machine, with:   "ssh 'root@10.85.60.28'"
and check to make sure that only the key(s) you wanted were added.
```

[install-packages-ubuntu.yaml](https://github.com/carlosleocadio/contrail-tools/blob/main/gdb-box/install-packages-ubuntu.yaml) playbook is present in the repository, and will automatically install all the required packages in the target environment.

```
cleocadio@cleocadio-mbp gdb-box % ansible-playbook -i hosts.ini install-packages-ubuntu.yaml 

PLAY [Prepare Ubuntu Linux server with debug tools]
*******************************************************************************************************************************

TASK [Install required packages]
*******************************************************************************************************************************
changed: [gdb-box]

TASK [Remove any previous docker related package]
*******************************************************************************************************************************
ok: [gdb-box]

TASK [Add Docker GPG apt Key]
*******************************************************************************************************************************
changed: [gdb-box]

TASK [Add Docker Repository]
*******************************************************************************************************************************
changed: [gdb-box]

TASK [Update apt and install docker-ce]
*******************************************************************************************************************************
changed: [gdb-box]

TASK [Install Docker Module for Python]
*******************************************************************************************************************************
changed: [gdb-box]

PLAY RECAP
*******************************************************************************************************************************
gdb-box                    : ok=6    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```



### 2. Verifying core dump file build information

In order to open a core dump file in `gdb` we need to use the same binary that was being executed when the file was generated, or else `gdb` won't be able to properly interpret the file content.

Using `strings` utility as shown below we can extract build-info details from a core dump file `core.contrail-vroute.831843.ltnnc01node102.1652345632`. 


```
root@vm28:~# strings core.contrail-vroute.831843.ltnnc01node102.1652345632 | grep build-
(...)
{"build-info":[{"build-time":"2021-11-10 07:34:55.019401","build-hostname":"contrail-nightly-m182n","build-user":"contrail-builder","build-version":"2011","build-id":"2011-383.el7_9","build-number":"@contrail"}]}
```

From the output, we conclude the core dump `core.contrail-vroute.831843.ltnnc01node102.1652345632` was generated on an environment running `2011-383.el7_9`, being `2011` the release number and `383` the build number (build-id).

From the core dump file name itself [`core.contrail-vroute.831843.ltnnc01node102.1652345632`] some information elements can be extracted:
* `contrail-vroute` is the name of the process that produced the core dump, in this case contrail-vrouter-agent
* `ltnnc01node102` is the hostname of the server where the core dump was generated
* `1652345632` is the core dump generation time, in Unix Epoch time format, and converts to Thursday, 12 May 2022 08:53:52 GMT. 
 

### 3. Pulling containers from registry

Now that we have identified the build details for the process that generated the core dump file we need to fetch the matching binaries.

Contrail is distributed in container format, and all GA, pre-release and nightly-build containers are stored in a docker registry located at `hub.juniper.net` under different namespaces. Accessing the registry requires valid credentials.

`docker login hub.juniper.net -u $USER -p $PASSWORD`

We start by searching the tags in the registry, to identify the one that matches the build number of our core dump file - in our example it is build `383`.

In order to correctly decode the core dump, we need two pull 2 containers matching our build of interest. 
One is the container that was running on the environment where the core dump file was generated, normally a GA build. 
The second container needed is known as `contrail-debug` and contains all the unstripped binaries for all contrail processes, the binary with the symbols needed by `gdb` to decode the core dump.

```
root@vm28:~# curl -s -u $USER -X GET https://hub.juniper.net/v2/contrail/contrail-vrouter-agent/tags/list | jq . | grep -i 383
Enter host password for user [HIDDEN]:
    "2011.L3.383",
```

```
root@vm28:~# curl -s -u $USER -X GET https://hub.juniper.net/v2/contrail/contrail-debug/tags/list | jq . | grep -i 383
Enter host password for user 'JNPR-FieldUser464':
    "2011.L3.383",
```


From the previous output we conclude the container's tag for build `383` is `2011.L3.383` for both contrail-debug and contrail-vrouter-agent containers, and therefore we can proceed pulling those two containers using `docker pull` command.



```
root@vm28:~# docker pull hub.juniper.net/contrail/contrail-debug:2011.L3.383
2011.L3.383: Pulling from contrail/contrail-debug
(...)
Status: Downloaded newer image for hub.juniper.net/contrail/contrail-debug:2011.L3.383
hub.juniper.net/contrail/contrail-debug:2011.L3.383
```


```
root@vm28:~# docker pull hub.juniper.net/contrail/contrail-vrouter-agent:2011.L3.383
2011.L3.383: Pulling from contrail/contrail-vrouter-agent
(...)
Status: Downloaded newer image for hub.juniper.net/contrail/contrail-vrouter-agent:2011.L3.383
hub.juniper.net/contrail/contrail-vrouter-agent:2011.L3.383
```


### 4. Fetching unstripped binary from contrail-debug container

In general terms, containers can be started using the following command, which overrides the entrypoint definition.

`docker run --rm --name <CONTAINER_NAME> -it --entrypoint=/bin/bash hub.juniper.net/contrail/<CONTAINER_IMG_NAME>:<TAG>`


From **contrail-debug** container we need to fetch the unstripped binary, which then needs to be transferred into `/usr/bin/` folder inside the **contrail-vrouter-agent** container. All the unstripped binaries are located at `/usr/lib/debug/usr/bin/`.

```
root@vm28:~# docker run --rm --name debug2011l3383 -it --entrypoint=/bin/bash hub.juniper.net/contrail/contrail-debug:2011.L3.383
(contrail-debug)[root@838360e7616a /]$
(contrail-debug)[root@838360e7616a /]$ cd /usr/lib/debug/usr/bin/
(contrail-debug)[root@838360e7616a /usr/lib/debug/usr/bin]$ ls -lsh
total 1.3G
158M -r--r--r-- 1 root root 158M Nov 10  2021 contrail-collector.debug
246M -r--r--r-- 1 root root 246M Nov 10  2021 contrail-control.debug
141M -r--r--r-- 1 root root 141M Nov 10  2021 contrail-dns.debug
3.0M -r--r--r-- 1 root root 3.0M Nov 10  2021 contrail-k8s-cni.debug
3.0M -r--r--r-- 1 root root 3.0M Nov 10  2021 contrail-mesos-cni.debug
2.6M -r--r--r-- 1 root root 2.6M Nov 10  2021 contrail-named.debug
 73M -r--r--r-- 1 root root  73M Nov 10  2021 contrail-query-engine.debug
1.9M -r--r--r-- 1 root root 1.9M Nov 10  2021 contrail-rndc-confgen.debug
472K -r--r--r-- 1 root root 472K Nov 10  2021 contrail-rndc.debug
261M -r--r--r-- 1 root root 261M Nov 10  2021 contrail-tor-agent.debug
348M -r--r--r-- 1 root root 348M Nov 10  2021 contrail-vrouter-agent.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 dpdkconf.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 dpdkinfo.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 dropstats.debug
1.8M -r--r--r-- 1 root root 1.8M Nov 10  2021 flow.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 mirror.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 mpls.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 nh.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 qosmap.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 rt.debug
7.0M -r--r--r-- 1 root root 7.0M Nov 10  2021 vcenter-import.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 vif.debug
1.7M -r--r--r-- 1 root root 1.7M Nov 10  2021 vrfstats.debug
(...)
```

Since we want to open a core dump generated by `contrail-vrouter-agent` process, the `contrail-vrouter-agent.debug` binary is needed.
Open a new SSH session to `gdb-box` and copy the file from the container into the host using `docker cp`.

```
root@vm28:~# docker ps
CONTAINER ID   IMAGE                                                 COMMAND       CREATED         STATUS         PORTS     NAMES
838360e7616a   hub.juniper.net/contrail/contrail-debug:2011.L3.383   "/bin/bash"   7 minutes ago   Up 7 minutes             debug2011l3383
root@vm28:~# docker cp debug2011l3383:/usr/lib/debug/usr/bin/contrail-vrouter-agent.debug contrail-vrouter-agent.debug.2011.L3.383
root@vm28:~# ls | grep debug
contrail-vrouter-agent.debug.2011.L3.383
```

Once this action is finished, we can exit from the container, which will cause its deletion.

### 5. Preparing the container to run gdb

Now that we have the unstripped binary on the host, we need to start the `contrail-vrouter-agent` container and place the file in `/usr/bin/`, so that it will be automatically detected by `gdb` as a symbols file. 

```
root@vm28:~# docker run --rm --name debug2011l3383 -it --entrypoint=/bin/bash hub.juniper.net/contrail/contrail-vrouter-agent:2011.L3.383
(vrouter-agent)[root@a86937dd1acc /]$
```


From the host, we copy into `contrail-vrouter-agent` `/tmp/` folder both the unstripped binary and the core dump file.

```
root@vm28:~# docker ps
CONTAINER ID   IMAGE                                                         COMMAND       CREATED         STATUS         PORTS     NAMES
a86937dd1acc   hub.juniper.net/contrail/contrail-vrouter-agent:2011.L3.383   "/bin/bash"   9 seconds ago   Up 9 seconds             debug2011l3383
root@vm28:~#
root@vm28:~# docker cp contrail-vrouter-agent.debug.2011.L3.383 debug2011l3383:/tmp
root@vm28:~# docker cp core.contrail-vroute.831843.ltnnc01node102.1652345632  debug2011l3383:/tmp
```

Then, we need to place the .debug file in the correct location.

```
(vrouter-agent)[root@a86937dd1acc /]$ cd /tmp
(vrouter-agent)[root@a86937dd1acc /tmp]$ ls -lsh
total 1.1G
348M -r--r--r-- 1 root root 348M Nov 10  2021 contrail-vrouter-agent.debug.2011.L3.383
717M -rw-r--r-- 1 root root 717M Aug 18 13:49 core.contrail-vroute.831843.ltnnc01node102.1652345632
(vrouter-agent)[root@a86937dd1acc /]$ 
(vrouter-agent)[root@a86937dd1acc /tmp]$ cp contrail-vrouter-agent.debug.2011.L3.383 /usr/bin/contrail-vrouter-agent.debug
```


### 6. Starting _gdb_

With the .debug file in the correct location `/usr/bin/` we can finally execute gdb and open the core dump file.


gdb takes two positional arguments. 
`$ gdb /usr/bin/<unstripped_binary> <core_dump_file>`


`(vrouter-agent)[root@a86937dd1acc /tmp]$ gdb /usr/bin/contrail-vrouter-agent core.contrail-vroute.831843.ltnnc01node102.1652345632`

Since we have placed the unstripped binary in `/usr/bin/` folder, `gdb` will automatically detect and load it, as shown by the following message that is presented when gdb starts.

`Reading symbols from /usr/bin/contrail-vrouter-agent...Reading symbols from /usr/bin/contrail-vrouter-agent.debug...done.
done.`


### 7. Checking core dump backtrace _gdb_

The core dump file is now open and it can explored using the gdb terminal. Usually, as a first step, we verify the backtrace by running 'bt' command, as it will show the call trace that was being executed when the program crashed.


```
(vrouter-agent)[root@a86937dd1acc /tmp]$ gdb /usr/bin/contrail-vrouter-agent core.contrail-vroute.831843.ltnnc01node102.1652345632
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /usr/bin/contrail-vrouter-agent...Reading symbols from /usr/bin/contrail-vrouter-agent.debug...done.
done.

[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib64/libthread_db.so.1".
Core was generated by `/usr/bin/contrail-vrouter-agent'.
Program terminated with signal 11, Segmentation fault.
#0  0x00007f82e18a01ab in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned int, int) () from /lib64/libtcmalloc.so.4
Missing separate debuginfos, use: debuginfo-install contrail-vrouter-agent-2011-383.el7_9.x86_64
(gdb) bt
#0  0x00007f82e18a01ab in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned int, int) () from /lib64/libtcmalloc.so.4
#1  0x00007f82e18a054c in tcmalloc::ThreadCache::ListTooLong(tcmalloc::ThreadCache::FreeList*, unsigned int) () from /lib64/libtcmalloc.so.4
#2  0x00007f82df30807e in std::string::assign(std::string const&) () from /lib64/libstdc++.so.6
#3  0x0000000001388411 in operator= (__str="00000000-0000-0000-0000-", '0' <repeats 11 times>, "1", this=0x37c1a48) at /usr/include/c++/4.8.2/bits/basic_string.h:547
#4  FlowEntry::SetAclInfo (this=0x37c1800, sp=0x37c19e8, rsp=0x60e08e8, fwd_flow_info=..., rev_flow_info=..., tcp_rev=<optimized out>, is_sg=true) at controller/src/vnsw/agent/pkt/flow_entry.cc:2317
#5  0x0000000001395471 in FlowEntry::SessionMatch (this=this@entry=0x37c1800, sp=sp@entry=0x37c19e8, rsp=0x60e08e8, is_sg=is_sg@entry=true) at controller/src/vnsw/agent/pkt/flow_entry.cc:2467
#6  0x0000000001395c31 in FlowEntry::DoPolicy (this=this@entry=0x37c1800) at controller/src/vnsw/agent/pkt/flow_entry.cc:2561
#7  0x0000000001395cd9 in FlowEntry::ResyncFlow (this=this@entry=0x37c1800) at controller/src/vnsw/agent/pkt/flow_entry.cc:2599
#8  0x00000000013cc573 in PktFlowInfo::Add (this=this@entry=0x7f82cb3e17e0, pkt=0x8ead880, in=in@entry=0x7f82cb3e1760, out=out@entry=0x7f82cb3e17a0) at controller/src/vnsw/agent/pkt/pkt_flow_info.cc:2063
#9  0x00000000013e3e7d in FlowHandler::Run (this=0x6681540) at controller/src/vnsw/agent/pkt/flow_handler.cc:169
#10 0x00000000013dd904 in RunProtoHandler (handler=0x6681540, this=0x7f82cb3e1a20) at controller/src/vnsw/agent/pkt/proto.cc:51
#11 Proto::ProcessProto (this=this@entry=0x34ec000, msg_info=...) at controller/src/vnsw/agent/pkt/proto.cc:66
#12 0x00000000013ba808 in FlowProto::FlowEventHandler (this=0x34ec000, req=0x1e4dd5f0, table=0x2aa6780) at controller/src/vnsw/agent/pkt/flow_proto.cc:407
#13 0x00000000013e14fd in FlowEventQueueBase::Handler (this=0x2a8a460, event=0x1e4dd5f0) at controller/src/vnsw/agent/pkt/flow_event.cc:104
#14 0x00000000013c00df in operator() (a0=0x1e4dd5f0, this=0x7f82cb3e1af0) at /usr/include/boost/function/function_template.hpp:767
#15 QueueTaskRunner<FlowEvent*, WorkQueue<FlowEvent*> >::RunQueue (this=0x131b2120) at src/contrail-common/base/queue_task.h:67
#16 0x0000000000f00acf in TaskImpl::execute (this=0x8de4b40) at src/contrail-common/base/task.cc:278
#17 0x00007f82df57774a in tbb::internal::custom_scheduler<tbb::internal::IntelSchedulerTraits>::local_wait_for_all(tbb::task&, tbb::task*) () from /lib/libtbb.so.2
#18 0x00007f82df570fe0 in tbb::internal::arena::process(tbb::internal::generic_scheduler&) () from /lib/libtbb.so.2
#19 0x00007f82df56fa83 in tbb::internal::market::process(rml::job&) () from /lib/libtbb.so.2
#20 0x00007f82df56baa7 in tbb::internal::rml::private_worker::run() () from /lib/libtbb.so.2
#21 0x00007f82df56bd19 in tbb::internal::rml::private_worker::thread_routine(void*) () from /lib/libtbb.so.2
#22 0x00007f82df796ea5 in start_thread () from /lib64/libpthread.so.0
#23 0x00007f82dea619fd in clone () from /lib64/libc.so.6
```