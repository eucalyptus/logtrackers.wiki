From the previous blog, we presented "Correlation ID", a new feature in Eucalyptus 4.1 that includes request IDs in the logs of distributed EUCA components. Along with the changes in EUCA's main source tree, we also wrote a simple, proof-of-concept tool to help EUCA users to use the new log files in a simpler manner. Currently the tool is hosted in https://github.com/eucalyptus/logtrackers. To illustrate how to use the tool for troubleshooting, here I present a hypothetic dialogue between a EUCA Admin (Alice) and a User (Bob). 

>Bob: "What the heck is wrong with this EUCA cloud? I ran an instance and it was in pending. After a few minutes, it is in stopped, not running! I can't run any of my images"

>Alice: "Do you know the request ID when you ran the instance?"

>Bob: "What is that? I used the GUI console."

>Alice: "Ok, then do you know when it started to fail? Was it today?"

>Bob: "Yeah it was about an hour ago."

The first thing Alice does is to find the request ID that Bob is complaining about. Here's how she does it:
 
    [root@c-27 ~]# euca-req-history bob -n RunInstance
    DATE                      SERVICE    REQUEST       ID
    ------------------------  ---------  ------------  --------
    Thu Dec 11 16:48:14 2014  compute    RunInstances  7e85d33a
    Wed Dec 10 16:00:52 2014  compute    RunInstances  820b3e4f
    Wed Dec 10 14:50:22 2014  compute    RunInstances  8a2902f2
    Wed Dec 10 14:42:18 2014  compute    RunInstances  9780ef9c
    Wed Dec 10 14:11:59 2014  compute    RunInstances  078c410a
    Wed Dec 10 12:30:18 2014  compute    RunInstances  e1eb66af
    Wed Dec 10 12:25:26 2014  compute    RunInstances  46ae6377
    Wed Dec 10 12:24:14 2014  compute    RunInstances  4395f064

The tool 'euca-req-history' searches for the requests in the cloud-requests.log (the file is found in EUCA front-end). It uses the name of the account (bob), and the name of the specific request (RunInstance in this case) when searching. After locating '7e85d33a' as the request ID of the failed run, Alice run another tool 'euca-req-track' to figure out what went wrong with the request:

    [root@c-27 ~]# euca-req-track 7e85d33a --ssh
    info: Make sure Eucalyptus logs are in /opt/eucalyptus/var/log/eucalyptus/ of euca hosts
    info: log files are copied to /tmp/tmpAnnGIA/
    =======  ==============  ============  ==================  =======  ========================  
      ORDER  DATE            HOST          SERVICE             LEVEL    LOCATION                  LOG
    =======  ==============  ============  ==================  =======  ========================  
      0  12-11 16:48:14  10.111.1.62   EC2/AS/ELB/OSG/IAM  DEBUG    ComputeService    RunInstancesType:7e85d33a-c9b3-470b-9749-615de2b98ae1:return=true:epoch=null:sta
      0                                                                                       tus=null
      0  12-11 16:48:15  10.111.1.62   EC2/AS/ELB/OSG/IAM  DEBUG    ComputeService            RunInstancesResponseType:7e85d33a-c9b3-470b-9749-615de2b98ae1:return=true:epoch=
      0                                                                                       null:status=nul
      1  12-11 16:48:15  10.111.1.62   EC2/AS/ELB/OSG/IAM  INFO     AdmissionControl          Found authorized clusters: [CC_71]
    ......
    ......
      3  12-11 16:48:26  10.111.1.118  NC                  ERROR    InitWSSEC                 could not initialize policy file /opt/eucalyptus/usr/share/eucalyptus/policies/s
      3                                                                                       c-client-policy.xml
      3  12-11 16:48:26  10.111.1.118  NC                  ERROR    scClientCall              Error initializing WSSEC state for SC Client
      3  12-11 16:48:26  10.111.1.118  NC                  ERROR    scExportVolumeStub        operation on 10.111.1.71 could not be invoked (check SC host, port, and credenti
      3                                                                                       als)
      3  12-11 16:48:26  10.111.1.118  NC                  DEBUG    scClientCall              done scOps=ExportVolume clientrc=0 opFail=1
      3  12-11 16:48:26  10.111.1.118  NC                  ERROR    connect_ebs_volume        Failed to get connection information for volume vol-28d85101 from storage contro
      3                                                                                       ller at: http://10.111.1.71:8773/services/Storage
      3  12-11 16:48:26  10.111.1.118  NC                  ERROR    iqn_creator               [i-a42445ab] failed to attach volume during VBR construction for vda
      3  12-11 16:48:26  10.111.1.118  NC                  ERROR    art_implement_tree        [i-a42445ab] failed to create artifact iscsi-vol (error=1, may retry) on try 1
    =======  ==============  ============  ==================  =======  ========================  

After looking through the lines, Alice spots that there were ERRORs in the NC. It appears the first ERROR is suspicious: 
    "could not initialize policy file /opt/eucalyptus/usr/share/eucalyptus/policies/sc-client-policy.xml". 
So she logs on the NC (10.111.1.118) and look for the policy file. Ah ha! The file is not there. So she copies it from another NC and "Voila!" the problem is fixed (by the way, it was due to the upgrade that I've encountered this problem). Alice tells Bob that the problem is fixed and Bob is again happy EUCA user, who is also happy to buy Alice a cup of coffee.

'euca-req-track' is the simple tool that ssh's to distributed EUCA components and aggregate the logs (new *-tracking.log) from the machines. Then it greps the aggregated logs and sorts them according to the order of execution (i.e., The logs of NC's AttachVolume will appear after SC's CreateVolume).

Note that in the above scenario, we assumed that 'ssh' to the remote machines is allowed for Alice. This may not be always the case if Alice only manages EUCA clouds and has no access to physical resources (Resource admin vs Cloud admin). In the next blog of this series, we're going to present how to setup rsyslog to aggregate the distributed EUCA logs to Alice's host so that Alice can run 'euca-req-track' on local log files. 
 