In the previous two blogs, we presented the "Correlation ID" and the LogTracker tool (new features in 4.1), that we developed to help troubleshooting a EUCA user's problem. Sometimes, the CloudAdmin who troubleshoots the problem for a Cloud User may not have SSH access to their EUCA components. For example, the physical resources may be managed by IT department while managing the EUCA cloud is in the hands of the DevOps. In that case, setting up a log-aggregation tool such as RSyslog can address the problem.

    _____________________________________  | ______________________________________
                 DevOps                    |                    IT
    -------------------------------------- | --------------------------------------
            <LogTracker> -> LOGGING_HOST < — syslog -- >  EUCA_FRONT_END
                                         < —---------- >  EUCA_CC
                                         < —---------- >  EUCA_NC

Rsyslog's simple file forwarding rules can forward the EUCA's log files to the log-aggregating host and the LogTracker tool can run on the aggregated logs to figure out the user's problem. Below is the simple configuration to setup RSyslog file forwarding for EUCA's log files. Depending on the size of the Cloud, more advanced setup may be necessary to balance the traffic from the log aggregation, but we will not cover that issue in this blog.

##RSyslog Aggregator

Open /etc/rsyslog.conf and uncomment / edit these lines:

    \# Provides UDP syslog reception
    $ModLoad imudp
    $UDPServerRun 514
    $UDPServerAddress 0.0.0.0
 
It will open UDP port 514 for listening to the incoming syslog packets. Then under the RULEs section, add the line:

    user.debug /var/log/eucalyptus/euca_aggregate.log

In the config above, the facility and the severity level are set to "user" and "debug". These are the levels that the syslog senders (EUCA hosts) will use. After the change reload the Rsyslog service:
    
    service rsyslog reload

If you are concerned that the aggregated file sizes grows too big, logrotate can rotate your logs. Change /etc/logrotate.conf and add these lines:

    \# system-specific logs may be also be configured here.
    /var/log/eucalyptus/euca_aggregate.log {
        missingok
        size 10M
        nocompress
        rotate 20
        postrotate
        /sbin/service rsyslog restart > /dev/null 2>/dev/null || true
        endscript
    }

Make sure your daily cron jobs contain logrotate (ls /etc/cron.daily/) 

##Eucalyptus Java Components

In your host that runs EUCA's java components (CLC/SC/VmwareBroker), add these lines in the forwarding rule of /etc/rsyslog.conf:

    $ModLoad imfile
    $InputFileName /var/log/eucalyptus/cloud-tracking.log
    $InputFileTag sc00
    $InputFileStateFile sc00-state
    $InputFileSeverity debug
    $InputFileFacility user
    $InputRunFileMonitor 
    user.debug @10.111.1.62:514

The source file to be forwarded is 'cloud-tracking.log' which contains any logs that is related to a user's request. The tag is 'sc00' as the host runs EUCA's storage controller. The file being forwarded is set to user.debug as the log level and all the user.debug logs in this host is forwarded to the aggregator (10.111.1.62). You can change the log level as you wish, but make sure the log level in the aggregator's rule (user.debug /var/log/eucalyptus/euca_aggregate.log) matches with it.

Reload the rsyslog configuration:

    service rsyslog reload

##Eucalyptus CC / NC

In your host that runs EUCA's CC or NC, add these lines in the forwarding rule of /etc/rsyslog.conf:

    $ModLoad imfile
    $InputFileName /var/log/eucalyptus/cc-tracking.log
    $InputFileTag cc00
    $InputFileStateFile cc00-state
    $InputFileSeverity debug
    $InputFileFacility user
    $InputRunFileMonitor 
    user.debug @10.111.1.62:514

cc-tracking.log and nc-tracking.log are the log files that EUCA's CC and NC writes that only contain the logs related to a user's request. Then reload the rsyslog configuration. 

After these configurations, your aggregated logs should be found in your aggregator host (/var/log/eucalyptus/euca_aggregate.log). Make sure the aggregated log contains the logs from all sources.

##Running LogTracker With the Aggregated Logs

After you locate the request ID of the failed request (using 'euca-req-history'), you can run 'euca-req-track' with the directory containing the aggregated logs. For example,

    [root@c-27 ~]# euca-req-track 820b3e4f -d /var/log/eucalyptus/
    info: Make sure Eucalyptus logs are in /opt/eucalyptus/var/log/eucalyptus/ of euca hosts
    =======  ==============  ============  ==================  =======  ========================  
     ORDER  DATE            HOST          SERVICE             LEVEL    LOCATION                      LOG
    =======  ==============  ============  ==================  =======  ========================      ================================================================================
       0  12-10 16:00:52  10.111.1.62   EC2/AS/ELB/OSG/IAM  DEBUG    ComputeService            RunInstancesType:820b3e4f-c125-46a3-a382-d6f718deaba3:return=true:epoch=null:sta
       0                                                                                       tus=null
       0  12-10 16:00:53  10.111.1.62   EC2/AS/ELB/OSG/IAM  DEBUG    ComputeService            RunInstancesResponseType:820b3e4f-c125-46a3-a382-d6f718deaba3:return=true:epoch=
       0                                                                                       null:status=null
       1  12-10 16:00:52  10.111.1.62   EC2/AS/ELB/OSG/IAM  INFO     StaticDiskImages          Triggering caching: precise-server-cloudimg-amd64-disk1img/precise-server-cloudi
       1                                                                                       mg-amd64-disk1.img.manifest.xml

 
In summary, using RSyslog to setup the log aggregation and using LogTracker on top of the aggregated logs is a nice way to avoid "SSH'ing" to remote machines.
 