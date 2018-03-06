_If you are not familiar with the basic characteristics of a PSTL Job, please refer to the [Job Overview Guide][PSTL-job-overview-guide]._

_If you are not familiar with the basics of launching PSTL jobs, please refer to the [Job Launching Guide][PSTL-job-launching-guide]._

_If you are not familiar with the basics of YARN, please refer to the [YARN Documentation][yarn]. If you are typically a CLI user, you may find the [YARN Commands Documentation][yarn-commands] documentation a useful reference._

---

**WARNING**: PSTL is currently feature rich for Spark's YARN integration. To date we have not deployed with Spark's MESOS integration. As such, avid users may encounter issues if they attempt to launch jobs via PSTL on Spark with MESOS. This guide is specific to job management on YARN.

**WARNING**: If you are running YARN securely (eg. with Kerberos or similar), this guide assumes you are capable of authenticating prior to running YARN commands.

---

## Find Running Job

You may have many PSTL jobs running on your cluster, as well as other applications leveraging YARN for resource management. In these cases, you may need to locate a specific PSTL job when you do not have the YARN `application_id` available. Fortunately, we can easily search YARN applications:

~~~bash
[bowdch01@msc02-jag-en-001 ~]$ yarn application -appStates RUNNING -appTypes SPARK -list
18/01/04 23:17:05 INFO impl.TimelineClientImpl: Timeline service address: http://msc02-jag-yrm-001.uat.gdcs.microfocus.com:8188/ws/v1/timeline/
18/01/04 23:17:06 INFO client.AHSProxy: Connecting to Application History server at msc02-jag-yrm-001.uat.gdcs.microfocus.com/10.190.178.98:10200
Total number of applications (application-types: [SPARK] and states: [RUNNING]):4
                Application-Id      Application-Name      Application-Type        User       Queue               State         Final-State         Progress                        Tracking-URL
application_1514929143019_0007           Spark shell                 SPARK    bowdch01     default             RUNNING           UNDEFINED              10%          http://10.190.178.113:4040
~~~

As seen above, we can easily search for applications based on their state and application type. Once we locate the `application_id`, in this case `application_1514929143019_0007`, we can then [stop the running job](#stop-running-job), etc.

## Stop Running Job

Once you have successfully launched a PSTL job, there may come a point in time where you need to stop the job. If you have the job's YARN `application_id` handy, this is a simple operation:

~~~bash
[bowdch01@msc02-jag-en-001 ~]$ yarn application -kill application_1514929143019_0005
18/01/04 23:05:32 INFO impl.TimelineClientImpl: Timeline service address: http://msc02-jag-yrm-001.uat.gdcs.microfocus.com:8188/ws/v1/timeline/
18/01/04 23:05:32 INFO client.AHSProxy: Connecting to Application History server at msc02-jag-yrm-001.uat.gdcs.microfocus.com/10.190.178.98:10200
Killing application application_1514929143019_0005
18/01/04 23:05:33 INFO impl.YarnClientImpl: Killed application application_1514929143019_0005
~~~

## View Job Logs

While your PSTL job is running, you may need to periodically view the job logs to investigate outstanding issues, etc. While PSTL's metrics make processing issues obvious in near real-time, they may not necessarily point you to the root cause of an issue. If you have the job's YARN `application_id` handy, this is a simple operation:

~~~bash
[bowdch01@msc02-jag-en-001 ~]$ yarn logs -applicationId application_1514929143019_0008 -log_files stderr
18/01/04 23:25:22 INFO impl.TimelineClientImpl: Timeline service address: http://msc02-jag-yrm-001.uat.gdcs.microfocus.com:8188/ws/v1/timeline/
18/01/04 23:25:23 INFO client.AHSProxy: Connecting to Application History server at msc02-jag-yrm-001.uat.gdcs.microfocus.com/10.190.178.98:10200
Container: container_e52_1514929143019_0008_01_000001 on msc02-jag-dn-015.uat.gdcs.microfocus.com:45454
==================================================================================================
LogType:stderr
Log Upload Time:Thu Jan 04 23:25:24 +0000 2018
Log Contents:
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/hadoop/yarn/local/01/filecache/539/spark-hdp-assembly.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/usr/hdp/2.5.3.0-37/hadoop/lib/slf4j-log4j12-1.7.10.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.slf4j.impl.Log4jLoggerFactory]
18/01/04 23:24:31 INFO ApplicationMaster: Registered signal handlers for [TERM, HUP, INT]
18/01/04 23:24:31 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
18/01/04 23:24:31 INFO ApplicationMaster: ApplicationAttemptId: appattempt_1514929143019_0008_000001
...
~~~

Note we specify a specific log file name. While specific applications may log as they see fit (to custom file names, etc), it is very common for YARN applications to emit a `stderr` and `stdout` file. Spark applications like PSTL often use `stderr` as a replacement to `stdout` for reasons not worth detailing here (feel free to ask if you are interested). You can also request all logs for a specific YARN `application_id` by simply not specifying `-log_files ...`.

If you will frequently interact with YARN logging infrastructure, we highly recommend you read the [YARN Documentation][yarn] and the [YARN Commands Documentation][yarn-commands].

[PSTL-job-overview-guide]: Job-Overview
[PSTL-job-launching-guide]: Job-Launching
[yarn]: https://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html
[yarn-commands]: https://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YarnCommands.html