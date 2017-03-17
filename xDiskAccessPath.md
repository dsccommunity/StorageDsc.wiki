**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **AccessPath** | Key | String | Specifies the access path folder to the assign the disk volume to. | |
| **DiskNumber** | Required | Uint32 | Specifies the disk number for which disk to modify. | |
| **Size** | Write | Uint64 | Specifies the size of new volume. | |
| **FSLabel** | Write | String | Define volume label if required. | |
| **AllocationUnitSize** | Write | uint32 | Specifies the allocation unit size to use when formatting the volume. | |
| **FSFormat** | Write | String | Specifies the file system format of the new volume. | NTFS, ReFS|

# Description

The resource is used to initialize, format and mount the partition to a folder
access path.

**Examples**


    ***Example 1***

        This configuration will wait for disk 2 to become available, and then make the disk available as
        two new formatted volumes mounted to folders c:\SQLData and c:\SQLLog, with c:\SQLLog using all
        available space after c:\SQLData has been created.

Configuration Example
{

    Import-DSCResource -ModuleName xStorage

    Node localhost
    {
        xWaitforDisk Disk2
        {
             DiskNumber = 2
             RetryIntervalSec = 60
             RetryCount = 60
        }

        xDiskAccessPath DataVolume
        {
             DiskNumber = 2
             AccessPath = 'c:\SQLData'
             Size = 10GB
             FSLabel = 'SQLData1'
             DependsOn = '[xWaitForDisk]Disk2'
        }

        xDiskAccessPath LogVolume
        {
             DiskNumber = 2
             AccessPath = 'c:\SQLLog'
             FSLabel = 'SQLLog1'
             DependsOn = '[xDiskAccessPath]DataVolume'
        }
    }
}
````
