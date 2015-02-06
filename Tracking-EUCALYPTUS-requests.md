## Troubleshooting is hard

One of the most difficult problems that many Eucalyptus users face is troubleshooting their Cloud. Imagine a cloud user tries to run a VM instance. There are many things happening when this <RunInstances> request hits the Eucalyptus front-end. For example, for a <RunInstances> request for a EBS-backed instance, this is the rough sequence of what's happening in the EUCA cloud:

1. The front-end performs the admission control by looking at the available backend resources (CPU, IP, Storage, etc) and the requested VM size.
2. The front-end "commits" the resource allocation and sends the "CreateVolume" request to Storage Controller.
3. When the volume containing the VM image is ready, the front-end sends the "PrepareNetwork" request to Cluster Controller, which allocates an IP in its managed network pool
4. Then the <RunInstances> request is passed down to Node Controller which allocates a storage resource on its local disk, creates a iSCSI connection to the volume, and spins up the VM instance.

There are many possible failure scenarios in this sequence. What happens when the Storage Controller rejects "CreateVolume" request because it could not find an available space in the SAN device? The admission control in step 1. can't rule out this because the front-end can't guarantee 100% time that its "view" of the backend resources matches with the latest status of the resources. While the so-called "Eventual consistency" makes the Eucalyptus highly scalable, it revenges its users with the frequent distributed failures that is difficult to troubleshoot. It is frustrating to Cloud Users who sees their 'pending' VM goes to 'terminated' without any clue. It is even more frustrating to the Cloud Admins who receives the complaints from its users but can't easily locate the source of the problem after parsing tens of distributed log files. Are you familiar with this situation?

## What's new in Eucalyptus 4.1?
The critical problem in the previous example is that there is no way to associate the user's request to what's happening in the distributed backend. If the Cloud Admins were able to find the logs that is the result of a specific request that has failed, the Cloud Admin could identify the source of problem (e.g., SAN capacity) and take actions from there. 

To tackle this problem, we present a new feature in 4.1. release. The new feature, internally called "Correlation ID", has three parts:
* Correlating distributed actions to a user's request ID
* Including request IDs in the distributed logs
* Tools to gather and parse the distributed logs

## Request ID
In AWS (and EUCA), every response from EC2 (and other AWS services) include a requestID element (http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-query-api.html). This is a unique ID to present to AWS to troubleshoot the request. In Eucalyptus, requestID element is also included in every message between components. In 4.1., we changed the format of the requestID between internal components to include the requestID that the user receives. The figure below illustrates the example messages exchanged between various parties.

    USER     <-– RunInstances (0a26cd99-1db3) –->    EUCA_FRONT_END

    EUCA_FRONT_END <-- CreateVolume (0a26cd99-1db3::c9c52f75-c853) --> STORAGE_CONTROLLER
              
               <-- PrepareNetwork (0a26cd99-1db3::aff235b2-8599) --> CLUSTER_CONTROLLER
              
               <-- RunVmInstances (0a26cd99-1db3::144c6edf-c89f) --> NODE_CONTROLLER  

    NODE_CONTROLLER <-- AttachVolume ( 0a26cd99-1db3::bb29896d-f840) --> STORAGE_CONTROLLER
    
Because every message now contains a request ID that the Cloud User receives in the response, we can correlate the distributed component's actions to what Cloud User has requested initially. In the messages above, if the Node Controller fails to attach the EBS volume, the error message logged in Node Controller can have the originating request ID. 

## Including request IDs in the distributed logs
Each component of Eucalyptus writes logs that is (hopefully) helpful debugging a problem. In 4.1., we introduce a new set of log files that contain the messages (only) associated with the user's requests. If the message arrived at the component triggers actions and write logs, the requestID from the message is logged in the same line with the debug message. For example, the following is the logs on NC:

    2014-12-10 14:12:04  INFO 000012097 doRunInstance            | [0a26cd99-1db3] [i-9290fc99] running instance cores=1 disk=5 memory=256 vlan=-1 net=-1 priMAC=d0:0d:92:90:fc:99 privIp=10.111.78.24 plat=linux kernel=(null) ramdisk=(null)

    2014-12-10 14:12:04 DEBUG 000012097 vbr_legacy               | [0a26cd99-1db3] [i-9290fc99]                VBR[0] type=ephemeral id=none dev=sdb size=3221225472 format=ext3 none

    2014-12-10 14:12:04 DEBUG 000012097 change_state             | [0a26cd99-1db3] [i-9290fc99] state change for instance: Unknown -> Staging (Pending)

    2014-12-10 14:12:04 DEBUG 000018029 startup_thread           | [0a26cd99-1db3] [i-9290fc99] spawning startup thread

The characters in bold face is the first 13 digits of the original request ID. Depending on the component, the log files can be one of these files:
* cloud-tracking.log : Java components (CLC and SC)
* cc-tracking.log : CC
* nc-tracking.log : NC

When the Cloud Admin knows the request ID that has failed, she can use it to grep the logs that contains the ID and locate the errors from the logs. 

## Tools to gather and parse the distributed logs
Although having the request ID in the log files is useful when debugging a user's problems, it still requires a quite effort to mine distribute logs to locate the source of the problem. To help easing the problem, we also introduce new tools to gather distributed Eucalyptus logs and search for messages with a request ID. We introduce the tool in the next blog of this series.
