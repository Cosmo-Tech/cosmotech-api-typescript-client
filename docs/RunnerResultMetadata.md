# RunnerResultMetadata

Metadata for a runner result file

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | the result filename | [default to undefined]
**size** | **number** | the result file size in bytes | [default to undefined]
**updated_date** | **string** | The update timestamp in milliseconds since epoch, represented as a string | [default to undefined]

## Example

```typescript
import { RunnerResultMetadata } from '@cosmotech/api-ts';

const instance: RunnerResultMetadata = {
    name,
    size,
    updated_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
