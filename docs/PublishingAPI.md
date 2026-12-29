# \PublishingAPI

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreatePost**](PublishingAPI.md#CreatePost) | **Post** /api/v1/accounts/{account_id}/posting/posts | Schedule a post
[**DeletePost**](PublishingAPI.md#DeletePost) | **Delete** /api/v1/accounts/{account_id}/posting/posts/{post_id} | Delete a post
[**FindPostSlot**](PublishingAPI.md#FindPostSlot) | **Get** /api/v1/accounts/{account_id}/posting/posts/find_slot/{integration_id} | Find the next free slot
[**GetIntegrationAnalytics**](PublishingAPI.md#GetIntegrationAnalytics) | **Get** /api/v1/accounts/{account_id}/posting/analytics/{integration_id} | Channel analytics
[**GetIntegrationsConnected**](PublishingAPI.md#GetIntegrationsConnected) | **Get** /api/v1/accounts/{account_id}/posting/integrations/is_connected | Check a connection is live
[**GetPost**](PublishingAPI.md#GetPost) | **Get** /api/v1/accounts/{account_id}/posting/posts/{post_id} | Read one post
[**GetPostStatistics**](PublishingAPI.md#GetPostStatistics) | **Get** /api/v1/accounts/{account_id}/posting/posts/{post_id}/statistics | Post statistics
[**ListIntegrations**](PublishingAPI.md#ListIntegrations) | **Get** /api/v1/accounts/{account_id}/posting/integrations | List connected social accounts
[**ListMedia**](PublishingAPI.md#ListMedia) | **Get** /api/v1/accounts/{account_id}/posting/media | List uploaded media
[**ListPostingNotifications**](PublishingAPI.md#ListPostingNotifications) | **Get** /api/v1/accounts/{account_id}/posting/notifications | Publishing notifications
[**ListPosts**](PublishingAPI.md#ListPosts) | **Get** /api/v1/accounts/{account_id}/posting/posts | List posts
[**ListPostsMissingContent**](PublishingAPI.md#ListPostsMissingContent) | **Get** /api/v1/accounts/{account_id}/posting/posts/missing_content | Posts with no content yet
[**UpdatePostAttachments**](PublishingAPI.md#UpdatePostAttachments) | **Put** /api/v1/accounts/{account_id}/posting/posts/{post_id}/attachments | Replace post attachments
[**UpdatePostDate**](PublishingAPI.md#UpdatePostDate) | **Put** /api/v1/accounts/{account_id}/posting/posts/{post_id}/date | Reschedule a post
[**UpdatePostReleaseId**](PublishingAPI.md#UpdatePostReleaseId) | **Put** /api/v1/accounts/{account_id}/posting/posts/{post_id}/release_id | Record the platform post id
[**UpdatePostSettings**](PublishingAPI.md#UpdatePostSettings) | **Put** /api/v1/accounts/{account_id}/posting/posts/{post_id}/settings | Replace post settings
[**UpdatePostStatus**](PublishingAPI.md#UpdatePostStatus) | **Put** /api/v1/accounts/{account_id}/posting/posts/{post_id}/status | Change a post state



## CreatePost

> []CreatePost200ResponseInner CreatePost(ctx, accountId).CreatePostRequest(createPostRequest).Execute()

Schedule a post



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
	createPostRequest := *openapiclient.NewCreatePostRequest("Type_example", "Date_example", false, []openapiclient.CreatePostRequestTagsInner{*openapiclient.NewCreatePostRequestTagsInner("Value_example", "Label_example")}) // CreatePostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.CreatePost(context.Background(), accountId).CreatePostRequest(createPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.CreatePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePost`: []CreatePost200ResponseInner
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.CreatePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPostRequest** | [**CreatePostRequest**](CreatePostRequest.md) |  | 

### Return type

[**[]CreatePost200ResponseInner**](CreatePost200ResponseInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeletePost

> DeletePost(ctx, accountId, postId).Execute()

Delete a post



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
	postId := "postId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.PublishingAPI.DeletePost(context.Background(), accountId, postId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.DeletePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePostRequest struct via the builder pattern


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


## FindPostSlot

> FindPostSlotResponse FindPostSlot(ctx, accountId, integrationId).Execute()

Find the next free slot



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
	integrationId := "integrationId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.FindPostSlot(context.Background(), accountId, integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.FindPostSlot``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `FindPostSlot`: FindPostSlotResponse
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.FindPostSlot`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**integrationId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiFindPostSlotRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**FindPostSlotResponse**](FindPostSlotResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntegrationAnalytics

> []GetIntegrationAnalyticsResponseInner GetIntegrationAnalytics(ctx, accountId, integrationId).Execute()

Channel analytics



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
	integrationId := "integrationId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.GetIntegrationAnalytics(context.Background(), accountId, integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.GetIntegrationAnalytics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntegrationAnalytics`: []GetIntegrationAnalyticsResponseInner
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.GetIntegrationAnalytics`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**integrationId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrationAnalyticsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**[]GetIntegrationAnalyticsResponseInner**](GetIntegrationAnalyticsResponseInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntegrationsConnected

> GetIntegrationsConnectedResponse GetIntegrationsConnected(ctx, accountId).Execute()

Check a connection is live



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
	resp, r, err := apiClient.PublishingAPI.GetIntegrationsConnected(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.GetIntegrationsConnected``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntegrationsConnected`: GetIntegrationsConnectedResponse
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.GetIntegrationsConnected`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrationsConnectedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetIntegrationsConnectedResponse**](GetIntegrationsConnectedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPost

> GetPostResponse GetPost(ctx, accountId, postId).Execute()

Read one post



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
	postId := "postId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.GetPost(context.Background(), accountId, postId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.GetPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPost`: GetPostResponse
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.GetPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetPostResponse**](GetPostResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPostStatistics

> GetPostStatisticsResponse GetPostStatistics(ctx, accountId, postId).Execute()

Post statistics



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
	postId := "postId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.GetPostStatistics(context.Background(), accountId, postId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.GetPostStatistics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPostStatistics`: GetPostStatisticsResponse
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.GetPostStatistics`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPostStatisticsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetPostStatisticsResponse**](GetPostStatisticsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListIntegrations

> []ListIntegrationsResponseInner ListIntegrations(ctx, accountId).Execute()

List connected social accounts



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
	resp, r, err := apiClient.PublishingAPI.ListIntegrations(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.ListIntegrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListIntegrations`: []ListIntegrationsResponseInner
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.ListIntegrations`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListIntegrationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]ListIntegrationsResponseInner**](ListIntegrationsResponseInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListMedia

> ListMediaResponse ListMedia(ctx, accountId).Page(page).Execute()

List uploaded media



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
	page := "1" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.ListMedia(context.Background(), accountId).Page(page).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.ListMedia``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMedia`: ListMediaResponse
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.ListMedia`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMediaRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **string** |  | 

### Return type

[**ListMediaResponse**](ListMediaResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPostingNotifications

> []ListPostingNotificationsResponseInner ListPostingNotifications(ctx, accountId).Since(since).Execute()

Publishing notifications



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
	since := "2026-12-01" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.ListPostingNotifications(context.Background(), accountId).Since(since).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.ListPostingNotifications``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPostingNotifications`: []ListPostingNotificationsResponseInner
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.ListPostingNotifications`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPostingNotificationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **since** | **string** |  | 

### Return type

[**[]ListPostingNotificationsResponseInner**](ListPostingNotificationsResponseInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPosts

> ListPostsResponse ListPosts(ctx, accountId).StartDate(startDate).EndDate(endDate).Execute()

List posts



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
	startDate := "2026-11-23" // string |  (optional)
	endDate := "2027-01-22" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.ListPosts(context.Background(), accountId).StartDate(startDate).EndDate(endDate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.ListPosts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPosts`: ListPostsResponse
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.ListPosts`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPostsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **string** |  | 
 **endDate** | **string** |  | 

### Return type

[**ListPostsResponse**](ListPostsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPostsMissingContent

> []Post ListPostsMissingContent(ctx, accountId).Execute()

Posts with no content yet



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
	resp, r, err := apiClient.PublishingAPI.ListPostsMissingContent(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.ListPostsMissingContent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPostsMissingContent`: []Post
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.ListPostsMissingContent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPostsMissingContentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePostAttachments

> Post UpdatePostAttachments(ctx, accountId, postId).UpdatePostAttachmentsRequest(updatePostAttachmentsRequest).Execute()

Replace post attachments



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
	postId := "postId_example" // string | 
	updatePostAttachmentsRequest := *openapiclient.NewUpdatePostAttachmentsRequest() // UpdatePostAttachmentsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.UpdatePostAttachments(context.Background(), accountId, postId).UpdatePostAttachmentsRequest(updatePostAttachmentsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.UpdatePostAttachments``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePostAttachments`: Post
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.UpdatePostAttachments`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePostAttachmentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePostAttachmentsRequest** | [**UpdatePostAttachmentsRequest**](UpdatePostAttachmentsRequest.md) |  | 

### Return type

[**Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePostDate

> Post UpdatePostDate(ctx, accountId, postId).UpdatePostDateRequest(updatePostDateRequest).Execute()

Reschedule a post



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
	postId := "postId_example" // string | 
	updatePostDateRequest := *openapiclient.NewUpdatePostDateRequest() // UpdatePostDateRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.UpdatePostDate(context.Background(), accountId, postId).UpdatePostDateRequest(updatePostDateRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.UpdatePostDate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePostDate`: Post
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.UpdatePostDate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePostDateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePostDateRequest** | [**UpdatePostDateRequest**](UpdatePostDateRequest.md) |  | 

### Return type

[**Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePostReleaseId

> Post UpdatePostReleaseId(ctx, accountId, postId).UpdatePostReleaseIdRequest(updatePostReleaseIdRequest).Execute()

Record the platform post id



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
	postId := "postId_example" // string | 
	updatePostReleaseIdRequest := *openapiclient.NewUpdatePostReleaseIdRequest() // UpdatePostReleaseIdRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.UpdatePostReleaseId(context.Background(), accountId, postId).UpdatePostReleaseIdRequest(updatePostReleaseIdRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.UpdatePostReleaseId``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePostReleaseId`: Post
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.UpdatePostReleaseId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePostReleaseIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePostReleaseIdRequest** | [**UpdatePostReleaseIdRequest**](UpdatePostReleaseIdRequest.md) |  | 

### Return type

[**Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePostSettings

> Post UpdatePostSettings(ctx, accountId, postId).UpdatePostSettingsRequest(updatePostSettingsRequest).Execute()

Replace post settings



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
	postId := "postId_example" // string | 
	updatePostSettingsRequest := *openapiclient.NewUpdatePostSettingsRequest() // UpdatePostSettingsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.UpdatePostSettings(context.Background(), accountId, postId).UpdatePostSettingsRequest(updatePostSettingsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.UpdatePostSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePostSettings`: Post
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.UpdatePostSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePostSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePostSettingsRequest** | [**UpdatePostSettingsRequest**](UpdatePostSettingsRequest.md) |  | 

### Return type

[**Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePostStatus

> Post UpdatePostStatus(ctx, accountId, postId).UpdatePostStatusRequest(updatePostStatusRequest).Execute()

Change a post state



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
	postId := "postId_example" // string | 
	updatePostStatusRequest := *openapiclient.NewUpdatePostStatusRequest() // UpdatePostStatusRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublishingAPI.UpdatePostStatus(context.Background(), accountId, postId).UpdatePostStatusRequest(updatePostStatusRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublishingAPI.UpdatePostStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePostStatus`: Post
	fmt.Fprintf(os.Stdout, "Response from `PublishingAPI.UpdatePostStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePostStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePostStatusRequest** | [**UpdatePostStatusRequest**](UpdatePostStatusRequest.md) |  | 

### Return type

[**Post**](Post.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

