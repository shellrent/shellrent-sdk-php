# ObjectStorageBucketChartPointsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**x** | **float** | UNIX timestamp in milliseconds |
**active_storage_bytes** | **int** | Space used by the active objects on the day, in bytes |
**deleted_storage_bytes** | **int** | Space of the deleted objects still counted on the day, in bytes |
**active_objects** | **int** | Number of active objects on the day |
**deleted_objects** | **int** | Number of deleted objects still counted on the day |
**api_calls_count** | **int** | Number of API calls on the day |
**storage_wrote_bytes** | **int** | Data written to the bucket on the day, in bytes |
**storage_read_bytes** | **int** | Data read from the bucket on the day, in bytes |
**ingress_traffic_bytes** | **int** | Incoming traffic of the bucket on the day, in bytes |
**egress_traffic_bytes** | **int** | Outgoing traffic of the bucket on the day, in bytes |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
