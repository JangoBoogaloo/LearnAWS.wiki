## Storage Type

### Block Storage
- file split to blocks of data

frequently update data

Since block storage is optimized for low-latency operations, it is a typical storage choice for high-performance enterprise workloads, such as databases or enterprise resource planning (ERP) systems, that require low-latency storage.



### [Object Storage](https://github.com/JangoBoogaloo/LearnAWS/wiki/Object-Storage)
- 1 big chunk of data

write once read many times.

Object storage is generally useful when storing large data sets, unstructured files like media assets, and static assets, such as photos.


### EFS - Amazon Elastic File System (File Storage)
File storage is ideal when you require centralized access to files that need to be easily shared and managed by multiple host computers. Typically, this storage is mounted onto multiple hosts and requires file locking and integration with existing file system communication protocols.Common use cases for file storage include:

Large content repositories

Development environments

User home directories


## Amazon EC2 Instance Storage (temporary data)
- data attached to instance, really fast
- once instance is gone, data is gone

## EBS - Amazon Elastic Block Storage (persistence data) 
- Only EC2 instances talk with EBS
