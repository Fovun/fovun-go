# \CampaignsAPI

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCampaign**](CampaignsAPI.md#CreateCampaign) | **Post** /api/v1/accounts/{account_id}/campaigns | Create a campaign
[**CreateSlaPolicy**](CampaignsAPI.md#CreateSlaPolicy) | **Post** /api/v1/accounts/{account_id}/sla_policies | Create an SLA policy
[**DeleteCampaign**](CampaignsAPI.md#DeleteCampaign) | **Delete** /api/v1/accounts/{account_id}/campaigns/{campaign_id} | Delete a campaign
[**DeleteSlaPolicy**](CampaignsAPI.md#DeleteSlaPolicy) | **Delete** /api/v1/accounts/{account_id}/sla_policies/{sla_policy_id} | Delete an SLA policy
[**GetCampaign**](CampaignsAPI.md#GetCampaign) | **Get** /api/v1/accounts/{account_id}/campaigns/{campaign_id} | Show a campaign
[**GetSlaPolicy**](CampaignsAPI.md#GetSlaPolicy) | **Get** /api/v1/accounts/{account_id}/sla_policies/{sla_policy_id} | Show an SLA policy
[**ListCampaigns**](CampaignsAPI.md#ListCampaigns) | **Get** /api/v1/accounts/{account_id}/campaigns | List campaigns
[**ListSlaPolicies**](CampaignsAPI.md#ListSlaPolicies) | **Get** /api/v1/accounts/{account_id}/sla_policies | List SLA policies
[**UpdateCampaign**](CampaignsAPI.md#UpdateCampaign) | **Patch** /api/v1/accounts/{account_id}/campaigns/{campaign_id} | Update a campaign
[**UpdateSlaPolicy**](CampaignsAPI.md#UpdateSlaPolicy) | **Patch** /api/v1/accounts/{account_id}/sla_policies/{sla_policy_id} | Update an SLA policy



## CreateCampaign

> Campaign CreateCampaign(ctx, accountId).CreateCampaignRequest(createCampaignRequest).Execute()

Create a campaign



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	createCampaignRequest := *openapiclient.NewCreateCampaignRequest() // CreateCampaignRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.CreateCampaign(context.Background(), accountId).CreateCampaignRequest(createCampaignRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.CreateCampaign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCampaign`: Campaign
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.CreateCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCampaignRequest** | [**CreateCampaignRequest**](CreateCampaignRequest.md) |  | 

### Return type

[**Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateSlaPolicy

> CreateSlaPolicyResponse CreateSlaPolicy(ctx, accountId).CreateSlaPolicyRequest(createSlaPolicyRequest).Execute()

Create an SLA policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	createSlaPolicyRequest := *openapiclient.NewCreateSlaPolicyRequest() // CreateSlaPolicyRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.CreateSlaPolicy(context.Background(), accountId).CreateSlaPolicyRequest(createSlaPolicyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.CreateSlaPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateSlaPolicy`: CreateSlaPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.CreateSlaPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSlaPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createSlaPolicyRequest** | [**CreateSlaPolicyRequest**](CreateSlaPolicyRequest.md) |  | 

### Return type

[**CreateSlaPolicyResponse**](CreateSlaPolicyResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteCampaign

> DeleteCampaign(ctx, accountId, campaignId).Execute()

Delete a campaign



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	campaignId := "campaignId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CampaignsAPI.DeleteCampaign(context.Background(), accountId, campaignId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.DeleteCampaign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSlaPolicy

> DeleteSlaPolicy(ctx, accountId, slaPolicyId).Execute()

Delete an SLA policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	slaPolicyId := "slaPolicyId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.CampaignsAPI.DeleteSlaPolicy(context.Background(), accountId, slaPolicyId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.DeleteSlaPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**slaPolicyId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSlaPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCampaign

> Campaign GetCampaign(ctx, accountId, campaignId).Execute()

Show a campaign



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	campaignId := "campaignId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.GetCampaign(context.Background(), accountId, campaignId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.GetCampaign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCampaign`: Campaign
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.GetCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSlaPolicy

> GetSlaPolicyResponse GetSlaPolicy(ctx, accountId, slaPolicyId).Execute()

Show an SLA policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	slaPolicyId := "slaPolicyId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.GetSlaPolicy(context.Background(), accountId, slaPolicyId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.GetSlaPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSlaPolicy`: GetSlaPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.GetSlaPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**slaPolicyId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSlaPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetSlaPolicyResponse**](GetSlaPolicyResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCampaigns

> []Campaign ListCampaigns(ctx, accountId).Execute()

List campaigns



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.ListCampaigns(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.ListCampaigns``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCampaigns`: []Campaign
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.ListCampaigns`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCampaignsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSlaPolicies

> ListSlaPoliciesResponse ListSlaPolicies(ctx, accountId).Execute()

List SLA policies



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.ListSlaPolicies(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.ListSlaPolicies``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSlaPolicies`: ListSlaPoliciesResponse
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.ListSlaPolicies`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListSlaPoliciesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListSlaPoliciesResponse**](ListSlaPoliciesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateCampaign

> Campaign UpdateCampaign(ctx, accountId, campaignId).UpdateCampaignRequest(updateCampaignRequest).Execute()

Update a campaign



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	campaignId := "campaignId_example" // string | 
	updateCampaignRequest := *openapiclient.NewUpdateCampaignRequest() // UpdateCampaignRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.UpdateCampaign(context.Background(), accountId, campaignId).UpdateCampaignRequest(updateCampaignRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.UpdateCampaign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateCampaign`: Campaign
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.UpdateCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateCampaignRequest** | [**UpdateCampaignRequest**](UpdateCampaignRequest.md) |  | 

### Return type

[**Campaign**](Campaign.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSlaPolicy

> UpdateSlaPolicyResponse UpdateSlaPolicy(ctx, accountId, slaPolicyId).UpdateSlaPolicyRequest(updateSlaPolicyRequest).Execute()

Update an SLA policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/Fovun/fovun-go"
)

func main() {
	accountId := "accountId_example" // string | 
	slaPolicyId := "slaPolicyId_example" // string | 
	updateSlaPolicyRequest := *openapiclient.NewUpdateSlaPolicyRequest() // UpdateSlaPolicyRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CampaignsAPI.UpdateSlaPolicy(context.Background(), accountId, slaPolicyId).UpdateSlaPolicyRequest(updateSlaPolicyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CampaignsAPI.UpdateSlaPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSlaPolicy`: UpdateSlaPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `CampaignsAPI.UpdateSlaPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**slaPolicyId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSlaPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateSlaPolicyRequest** | [**UpdateSlaPolicyRequest**](UpdateSlaPolicyRequest.md) |  | 

### Return type

[**UpdateSlaPolicyResponse**](UpdateSlaPolicyResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

