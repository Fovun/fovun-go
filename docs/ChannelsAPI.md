# \ChannelsAPI

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateChannelConnect**](ChannelsAPI.md#CreateChannelConnect) | **Post** /api/v1/accounts/{account_id}/channel_connects | Start connecting a channel
[**CreateInbox**](ChannelsAPI.md#CreateInbox) | **Post** /api/v1/accounts/{account_id}/inboxes | Create an API channel inbox



## CreateChannelConnect

> CreateChannelConnect200Response CreateChannelConnect(ctx, accountId).CreateChannelConnectRequest(createChannelConnectRequest).Execute()

Start connecting a channel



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
	createChannelConnectRequest := *openapiclient.NewCreateChannelConnectRequest("ReturnTo_example") // CreateChannelConnectRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChannelsAPI.CreateChannelConnect(context.Background(), accountId).CreateChannelConnectRequest(createChannelConnectRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChannelsAPI.CreateChannelConnect``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateChannelConnect`: CreateChannelConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ChannelsAPI.CreateChannelConnect`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateChannelConnectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createChannelConnectRequest** | [**CreateChannelConnectRequest**](CreateChannelConnectRequest.md) |  | 

### Return type

[**CreateChannelConnect200Response**](CreateChannelConnect200Response.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateInbox

> Inbox CreateInbox(ctx, accountId).CreateInboxRequest(createInboxRequest).Execute()

Create an API channel inbox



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
	createInboxRequest := *openapiclient.NewCreateInboxRequest() // CreateInboxRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ChannelsAPI.CreateInbox(context.Background(), accountId).CreateInboxRequest(createInboxRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ChannelsAPI.CreateInbox``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateInbox`: Inbox
	fmt.Fprintf(os.Stdout, "Response from `ChannelsAPI.CreateInbox`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInboxRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createInboxRequest** | [**CreateInboxRequest**](CreateInboxRequest.md) |  | 

### Return type

[**Inbox**](Inbox.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

