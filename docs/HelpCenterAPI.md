# \HelpCenterAPI

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateArticle**](HelpCenterAPI.md#CreateArticle) | **Post** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles | Create an article
[**CreateCategory**](HelpCenterAPI.md#CreateCategory) | **Post** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories | Create a category
[**CreatePortal**](HelpCenterAPI.md#CreatePortal) | **Post** /api/v1/accounts/{account_id}/portals | Create a portal
[**DeleteArticle**](HelpCenterAPI.md#DeleteArticle) | **Delete** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles/{article_id} | Delete an article
[**DeleteCategory**](HelpCenterAPI.md#DeleteCategory) | **Delete** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories/{category_id} | Delete a category
[**DeletePortal**](HelpCenterAPI.md#DeletePortal) | **Delete** /api/v1/accounts/{account_id}/portals/{portal_slug} | Delete a portal
[**GetArticle**](HelpCenterAPI.md#GetArticle) | **Get** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles/{article_id} | Show an article
[**GetCategory**](HelpCenterAPI.md#GetCategory) | **Get** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories/{category_id} | Show a category
[**GetPortal**](HelpCenterAPI.md#GetPortal) | **Get** /api/v1/accounts/{account_id}/portals/{portal_slug} | Show a portal
[**ListArticles**](HelpCenterAPI.md#ListArticles) | **Get** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles | List articles
[**ListCategories**](HelpCenterAPI.md#ListCategories) | **Get** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories | List categories
[**ListPortals**](HelpCenterAPI.md#ListPortals) | **Get** /api/v1/accounts/{account_id}/portals | List portals
[**UpdateArticle**](HelpCenterAPI.md#UpdateArticle) | **Put** /api/v1/accounts/{account_id}/portals/{portal_slug}/articles/{article_id} | Update an article
[**UpdateCategory**](HelpCenterAPI.md#UpdateCategory) | **Patch** /api/v1/accounts/{account_id}/portals/{portal_slug}/categories/{category_id} | Update a category
[**UpdatePortal**](HelpCenterAPI.md#UpdatePortal) | **Patch** /api/v1/accounts/{account_id}/portals/{portal_slug} | Update a portal



## CreateArticle

> CreateArticleResponse CreateArticle(ctx, accountId, portalSlug).CreateArticleRequest(createArticleRequest).Execute()

Create an article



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
	portalSlug := "portalSlug_example" // string | 
	createArticleRequest := *openapiclient.NewCreateArticleRequest() // CreateArticleRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.CreateArticle(context.Background(), accountId, portalSlug).CreateArticleRequest(createArticleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.CreateArticle``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateArticle`: CreateArticleResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.CreateArticle`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateArticleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createArticleRequest** | [**CreateArticleRequest**](CreateArticleRequest.md) |  | 

### Return type

[**CreateArticleResponse**](CreateArticleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCategory

> CreateCategoryResponse CreateCategory(ctx, accountId, portalSlug).CreateCategoryRequest(createCategoryRequest).Execute()

Create a category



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
	portalSlug := "portalSlug_example" // string | 
	createCategoryRequest := *openapiclient.NewCreateCategoryRequest() // CreateCategoryRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.CreateCategory(context.Background(), accountId, portalSlug).CreateCategoryRequest(createCategoryRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.CreateCategory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCategory`: CreateCategoryResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.CreateCategory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCategoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createCategoryRequest** | [**CreateCategoryRequest**](CreateCategoryRequest.md) |  | 

### Return type

[**CreateCategoryResponse**](CreateCategoryResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreatePortal

> Portal CreatePortal(ctx, accountId).CreatePortalRequest(createPortalRequest).Execute()

Create a portal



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
	createPortalRequest := *openapiclient.NewCreatePortalRequest() // CreatePortalRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.CreatePortal(context.Background(), accountId).CreatePortalRequest(createPortalRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.CreatePortal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePortal`: Portal
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.CreatePortal`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePortalRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPortalRequest** | [**CreatePortalRequest**](CreatePortalRequest.md) |  | 

### Return type

[**Portal**](Portal.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteArticle

> DeleteArticle(ctx, accountId, portalSlug, articleId).Execute()

Delete an article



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
	portalSlug := "portalSlug_example" // string | 
	articleId := "articleId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HelpCenterAPI.DeleteArticle(context.Background(), accountId, portalSlug, articleId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.DeleteArticle``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 
**articleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteArticleRequest struct via the builder pattern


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


## DeleteCategory

> DeleteCategory(ctx, accountId, portalSlug, categoryId).Execute()

Delete a category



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
	portalSlug := "portalSlug_example" // string | 
	categoryId := "categoryId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HelpCenterAPI.DeleteCategory(context.Background(), accountId, portalSlug, categoryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.DeleteCategory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 
**categoryId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCategoryRequest struct via the builder pattern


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


## DeletePortal

> DeletePortal(ctx, accountId, portalSlug).Execute()

Delete a portal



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
	portalSlug := "portalSlug_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HelpCenterAPI.DeletePortal(context.Background(), accountId, portalSlug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.DeletePortal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePortalRequest struct via the builder pattern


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


## GetArticle

> GetArticleResponse GetArticle(ctx, accountId, portalSlug, articleId).Execute()

Show an article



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
	portalSlug := "portalSlug_example" // string | 
	articleId := "articleId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.GetArticle(context.Background(), accountId, portalSlug, articleId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.GetArticle``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetArticle`: GetArticleResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.GetArticle`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 
**articleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetArticleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**GetArticleResponse**](GetArticleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCategory

> GetCategoryResponse GetCategory(ctx, accountId, portalSlug, categoryId).Execute()

Show a category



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
	portalSlug := "portalSlug_example" // string | 
	categoryId := "categoryId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.GetCategory(context.Background(), accountId, portalSlug, categoryId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.GetCategory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCategory`: GetCategoryResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.GetCategory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 
**categoryId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCategoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**GetCategoryResponse**](GetCategoryResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPortal

> Portal GetPortal(ctx, accountId, portalSlug).Execute()

Show a portal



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
	portalSlug := "portalSlug_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.GetPortal(context.Background(), accountId, portalSlug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.GetPortal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPortal`: Portal
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.GetPortal`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPortalRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**Portal**](Portal.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListArticles

> ListArticlesResponse ListArticles(ctx, accountId, portalSlug).Execute()

List articles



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
	portalSlug := "portalSlug_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.ListArticles(context.Background(), accountId, portalSlug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.ListArticles``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListArticles`: ListArticlesResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.ListArticles`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListArticlesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListArticlesResponse**](ListArticlesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCategories

> ListCategoriesResponse ListCategories(ctx, accountId, portalSlug).Execute()

List categories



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
	portalSlug := "portalSlug_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.ListCategories(context.Background(), accountId, portalSlug).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.ListCategories``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCategories`: ListCategoriesResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.ListCategories`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCategoriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListCategoriesResponse**](ListCategoriesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPortals

> ListPortalsResponse ListPortals(ctx, accountId).Execute()

List portals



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
	resp, r, err := apiClient.HelpCenterAPI.ListPortals(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.ListPortals``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPortals`: ListPortalsResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.ListPortals`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPortalsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListPortalsResponse**](ListPortalsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateArticle

> UpdateArticleResponse UpdateArticle(ctx, accountId, portalSlug, articleId).UpdateArticleRequest(updateArticleRequest).Execute()

Update an article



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
	portalSlug := "portalSlug_example" // string | 
	articleId := "articleId_example" // string | 
	updateArticleRequest := *openapiclient.NewUpdateArticleRequest() // UpdateArticleRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.UpdateArticle(context.Background(), accountId, portalSlug, articleId).UpdateArticleRequest(updateArticleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.UpdateArticle``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateArticle`: UpdateArticleResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.UpdateArticle`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 
**articleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateArticleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **updateArticleRequest** | [**UpdateArticleRequest**](UpdateArticleRequest.md) |  | 

### Return type

[**UpdateArticleResponse**](UpdateArticleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateCategory

> UpdateCategoryResponse UpdateCategory(ctx, accountId, portalSlug, categoryId).UpdateCategoryRequest(updateCategoryRequest).Execute()

Update a category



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
	portalSlug := "portalSlug_example" // string | 
	categoryId := "categoryId_example" // string | 
	updateCategoryRequest := *openapiclient.NewUpdateCategoryRequest() // UpdateCategoryRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.UpdateCategory(context.Background(), accountId, portalSlug, categoryId).UpdateCategoryRequest(updateCategoryRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.UpdateCategory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateCategory`: UpdateCategoryResponse
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.UpdateCategory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 
**categoryId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCategoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **updateCategoryRequest** | [**UpdateCategoryRequest**](UpdateCategoryRequest.md) |  | 

### Return type

[**UpdateCategoryResponse**](UpdateCategoryResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePortal

> Portal UpdatePortal(ctx, accountId, portalSlug).UpdatePortalRequest(updatePortalRequest).Execute()

Update a portal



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
	portalSlug := "portalSlug_example" // string | 
	updatePortalRequest := *openapiclient.NewUpdatePortalRequest() // UpdatePortalRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HelpCenterAPI.UpdatePortal(context.Background(), accountId, portalSlug).UpdatePortalRequest(updatePortalRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HelpCenterAPI.UpdatePortal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePortal`: Portal
	fmt.Fprintf(os.Stdout, "Response from `HelpCenterAPI.UpdatePortal`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**portalSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePortalRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePortalRequest** | [**UpdatePortalRequest**](UpdatePortalRequest.md) |  | 

### Return type

[**Portal**](Portal.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

