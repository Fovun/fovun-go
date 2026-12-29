# \ProductivityAPI

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CloneAutomationRule**](ProductivityAPI.md#CloneAutomationRule) | **Post** /api/v1/accounts/{account_id}/automation_rules/{automation_rule_id}/clone | Clone an automation rule
[**CreateAutomationRule**](ProductivityAPI.md#CreateAutomationRule) | **Post** /api/v1/accounts/{account_id}/automation_rules | Create an automation rule
[**CreateCannedResponse**](ProductivityAPI.md#CreateCannedResponse) | **Post** /api/v1/accounts/{account_id}/canned_responses | Create a canned response
[**CreateCustomAttributeDefinition**](ProductivityAPI.md#CreateCustomAttributeDefinition) | **Post** /api/v1/accounts/{account_id}/custom_attribute_definitions | Create a custom attribute
[**CreateLabel**](ProductivityAPI.md#CreateLabel) | **Post** /api/v1/accounts/{account_id}/labels | Create a label
[**CreateMacro**](ProductivityAPI.md#CreateMacro) | **Post** /api/v1/accounts/{account_id}/macros | Create a macro
[**DeleteAutomationRule**](ProductivityAPI.md#DeleteAutomationRule) | **Delete** /api/v1/accounts/{account_id}/automation_rules/{automation_rule_id} | Delete an automation rule
[**DeleteCannedResponse**](ProductivityAPI.md#DeleteCannedResponse) | **Delete** /api/v1/accounts/{account_id}/canned_responses/{canned_response_id} | Delete a canned response
[**DeleteCustomAttributeDefinition**](ProductivityAPI.md#DeleteCustomAttributeDefinition) | **Delete** /api/v1/accounts/{account_id}/custom_attribute_definitions/{custom_attribute_id} | Delete a custom attribute
[**DeleteLabel**](ProductivityAPI.md#DeleteLabel) | **Delete** /api/v1/accounts/{account_id}/labels/{label_id} | Delete a label
[**DeleteMacro**](ProductivityAPI.md#DeleteMacro) | **Delete** /api/v1/accounts/{account_id}/macros/{macro_id} | Delete a macro
[**GetAutomationRule**](ProductivityAPI.md#GetAutomationRule) | **Get** /api/v1/accounts/{account_id}/automation_rules/{automation_rule_id} | Show an automation rule
[**GetCustomAttributeDefinition**](ProductivityAPI.md#GetCustomAttributeDefinition) | **Get** /api/v1/accounts/{account_id}/custom_attribute_definitions/{custom_attribute_id} | Show a custom attribute
[**GetLabel**](ProductivityAPI.md#GetLabel) | **Get** /api/v1/accounts/{account_id}/labels/{label_id} | Show a label
[**GetMacro**](ProductivityAPI.md#GetMacro) | **Get** /api/v1/accounts/{account_id}/macros/{macro_id} | Show a macro
[**ListAutomationRules**](ProductivityAPI.md#ListAutomationRules) | **Get** /api/v1/accounts/{account_id}/automation_rules | List automation rules
[**ListCannedResponses**](ProductivityAPI.md#ListCannedResponses) | **Get** /api/v1/accounts/{account_id}/canned_responses | List canned responses
[**ListCustomAttributeDefinitions**](ProductivityAPI.md#ListCustomAttributeDefinitions) | **Get** /api/v1/accounts/{account_id}/custom_attribute_definitions | List custom attributes
[**ListLabels**](ProductivityAPI.md#ListLabels) | **Get** /api/v1/accounts/{account_id}/labels | List labels
[**ListMacros**](ProductivityAPI.md#ListMacros) | **Get** /api/v1/accounts/{account_id}/macros | List macros
[**UpdateCannedResponse**](ProductivityAPI.md#UpdateCannedResponse) | **Patch** /api/v1/accounts/{account_id}/canned_responses/{canned_response_id} | Update a canned response
[**UpdateLabel**](ProductivityAPI.md#UpdateLabel) | **Patch** /api/v1/accounts/{account_id}/labels/{label_id} | Update a label
[**UpdateMacro**](ProductivityAPI.md#UpdateMacro) | **Patch** /api/v1/accounts/{account_id}/macros/{macro_id} | Update a macro



## CloneAutomationRule

> CloneAutomationRuleResponse CloneAutomationRule(ctx, accountId, automationRuleId).Execute()

Clone an automation rule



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
	automationRuleId := "automationRuleId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.CloneAutomationRule(context.Background(), accountId, automationRuleId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.CloneAutomationRule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CloneAutomationRule`: CloneAutomationRuleResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.CloneAutomationRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**automationRuleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCloneAutomationRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**CloneAutomationRuleResponse**](CloneAutomationRuleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAutomationRule

> CreateAutomationRuleResponse CreateAutomationRule(ctx, accountId).CreateAutomationRuleRequest(createAutomationRuleRequest).Execute()

Create an automation rule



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
	createAutomationRuleRequest := *openapiclient.NewCreateAutomationRuleRequest() // CreateAutomationRuleRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.CreateAutomationRule(context.Background(), accountId).CreateAutomationRuleRequest(createAutomationRuleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.CreateAutomationRule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAutomationRule`: CreateAutomationRuleResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.CreateAutomationRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createAutomationRuleRequest** | [**CreateAutomationRuleRequest**](CreateAutomationRuleRequest.md) |  | 

### Return type

[**CreateAutomationRuleResponse**](CreateAutomationRuleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCannedResponse

> CannedResponse CreateCannedResponse(ctx, accountId).CreateCannedResponseRequest(createCannedResponseRequest).Execute()

Create a canned response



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
	createCannedResponseRequest := *openapiclient.NewCreateCannedResponseRequest() // CreateCannedResponseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.CreateCannedResponse(context.Background(), accountId).CreateCannedResponseRequest(createCannedResponseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.CreateCannedResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCannedResponse`: CannedResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.CreateCannedResponse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCannedResponseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCannedResponseRequest** | [**CreateCannedResponseRequest**](CreateCannedResponseRequest.md) |  | 

### Return type

[**CannedResponse**](CannedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCustomAttributeDefinition

> CustomAttributeDefinition CreateCustomAttributeDefinition(ctx, accountId).CreateCustomAttributeDefinitionRequest(createCustomAttributeDefinitionRequest).Execute()

Create a custom attribute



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
	createCustomAttributeDefinitionRequest := *openapiclient.NewCreateCustomAttributeDefinitionRequest() // CreateCustomAttributeDefinitionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.CreateCustomAttributeDefinition(context.Background(), accountId).CreateCustomAttributeDefinitionRequest(createCustomAttributeDefinitionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.CreateCustomAttributeDefinition``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCustomAttributeDefinition`: CustomAttributeDefinition
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.CreateCustomAttributeDefinition`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCustomAttributeDefinitionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCustomAttributeDefinitionRequest** | [**CreateCustomAttributeDefinitionRequest**](CreateCustomAttributeDefinitionRequest.md) |  | 

### Return type

[**CustomAttributeDefinition**](CustomAttributeDefinition.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateLabel

> Label CreateLabel(ctx, accountId).CreateLabelRequest(createLabelRequest).Execute()

Create a label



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
	createLabelRequest := *openapiclient.NewCreateLabelRequest() // CreateLabelRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.CreateLabel(context.Background(), accountId).CreateLabelRequest(createLabelRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.CreateLabel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateLabel`: Label
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.CreateLabel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLabelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createLabelRequest** | [**CreateLabelRequest**](CreateLabelRequest.md) |  | 

### Return type

[**Label**](Label.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateMacro

> CreateMacroResponse CreateMacro(ctx, accountId).MacroInput(macroInput).Execute()

Create a macro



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
	macroInput := *openapiclient.NewMacroInput() // MacroInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.CreateMacro(context.Background(), accountId).MacroInput(macroInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.CreateMacro``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateMacro`: CreateMacroResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.CreateMacro`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMacroRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **macroInput** | [**MacroInput**](MacroInput.md) |  | 

### Return type

[**CreateMacroResponse**](CreateMacroResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAutomationRule

> DeleteAutomationRule(ctx, accountId, automationRuleId).Execute()

Delete an automation rule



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
	automationRuleId := "automationRuleId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProductivityAPI.DeleteAutomationRule(context.Background(), accountId, automationRuleId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.DeleteAutomationRule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**automationRuleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAutomationRuleRequest struct via the builder pattern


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


## DeleteCannedResponse

> DeleteCannedResponse(ctx, accountId, cannedResponseId).Execute()

Delete a canned response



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
	cannedResponseId := "cannedResponseId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProductivityAPI.DeleteCannedResponse(context.Background(), accountId, cannedResponseId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.DeleteCannedResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**cannedResponseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCannedResponseRequest struct via the builder pattern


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


## DeleteCustomAttributeDefinition

> DeleteCustomAttributeDefinition(ctx, accountId, customAttributeId).Execute()

Delete a custom attribute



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
	customAttributeId := "customAttributeId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProductivityAPI.DeleteCustomAttributeDefinition(context.Background(), accountId, customAttributeId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.DeleteCustomAttributeDefinition``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**customAttributeId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCustomAttributeDefinitionRequest struct via the builder pattern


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


## DeleteLabel

> DeleteLabel(ctx, accountId, labelId).Execute()

Delete a label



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
	labelId := "labelId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProductivityAPI.DeleteLabel(context.Background(), accountId, labelId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.DeleteLabel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**labelId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLabelRequest struct via the builder pattern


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


## DeleteMacro

> DeleteMacro(ctx, accountId, macroId).Execute()

Delete a macro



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
	macroId := "macroId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ProductivityAPI.DeleteMacro(context.Background(), accountId, macroId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.DeleteMacro``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**macroId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMacroRequest struct via the builder pattern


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


## GetAutomationRule

> GetAutomationRuleResponse GetAutomationRule(ctx, accountId, automationRuleId).Execute()

Show an automation rule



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
	automationRuleId := "automationRuleId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.GetAutomationRule(context.Background(), accountId, automationRuleId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.GetAutomationRule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAutomationRule`: GetAutomationRuleResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.GetAutomationRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**automationRuleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetAutomationRuleResponse**](GetAutomationRuleResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCustomAttributeDefinition

> CustomAttributeDefinition GetCustomAttributeDefinition(ctx, accountId, customAttributeId).Execute()

Show a custom attribute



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
	customAttributeId := "customAttributeId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.GetCustomAttributeDefinition(context.Background(), accountId, customAttributeId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.GetCustomAttributeDefinition``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCustomAttributeDefinition`: CustomAttributeDefinition
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.GetCustomAttributeDefinition`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**customAttributeId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCustomAttributeDefinitionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**CustomAttributeDefinition**](CustomAttributeDefinition.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLabel

> Label GetLabel(ctx, accountId, labelId).Execute()

Show a label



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
	labelId := "labelId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.GetLabel(context.Background(), accountId, labelId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.GetLabel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLabel`: Label
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.GetLabel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**labelId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLabelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**Label**](Label.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMacro

> GetMacroResponse GetMacro(ctx, accountId, macroId).Execute()

Show a macro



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
	macroId := "macroId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.GetMacro(context.Background(), accountId, macroId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.GetMacro``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMacro`: GetMacroResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.GetMacro`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**macroId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMacroRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetMacroResponse**](GetMacroResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAutomationRules

> ListAutomationRulesResponse ListAutomationRules(ctx, accountId).Execute()

List automation rules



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
	resp, r, err := apiClient.ProductivityAPI.ListAutomationRules(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.ListAutomationRules``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAutomationRules`: ListAutomationRulesResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.ListAutomationRules`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAutomationRulesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListAutomationRulesResponse**](ListAutomationRulesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCannedResponses

> []CannedResponse ListCannedResponses(ctx, accountId).Execute()

List canned responses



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
	resp, r, err := apiClient.ProductivityAPI.ListCannedResponses(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.ListCannedResponses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCannedResponses`: []CannedResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.ListCannedResponses`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCannedResponsesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]CannedResponse**](CannedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCustomAttributeDefinitions

> []CustomAttributeDefinition ListCustomAttributeDefinitions(ctx, accountId).AttributeModel(attributeModel).Execute()

List custom attributes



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
	attributeModel := "conversation_attribute" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.ListCustomAttributeDefinitions(context.Background(), accountId).AttributeModel(attributeModel).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.ListCustomAttributeDefinitions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCustomAttributeDefinitions`: []CustomAttributeDefinition
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.ListCustomAttributeDefinitions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCustomAttributeDefinitionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **attributeModel** | **string** |  | 

### Return type

[**[]CustomAttributeDefinition**](CustomAttributeDefinition.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListLabels

> ListLabelsResponse ListLabels(ctx, accountId).Execute()

List labels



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
	resp, r, err := apiClient.ProductivityAPI.ListLabels(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.ListLabels``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListLabels`: ListLabelsResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.ListLabels`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListLabelsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListLabelsResponse**](ListLabelsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListMacros

> ListMacrosResponse ListMacros(ctx, accountId).Execute()

List macros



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
	resp, r, err := apiClient.ProductivityAPI.ListMacros(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.ListMacros``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMacros`: ListMacrosResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.ListMacros`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMacrosRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListMacrosResponse**](ListMacrosResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateCannedResponse

> CannedResponse UpdateCannedResponse(ctx, accountId, cannedResponseId).UpdateCannedResponseRequest(updateCannedResponseRequest).Execute()

Update a canned response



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
	cannedResponseId := "cannedResponseId_example" // string | 
	updateCannedResponseRequest := *openapiclient.NewUpdateCannedResponseRequest() // UpdateCannedResponseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.UpdateCannedResponse(context.Background(), accountId, cannedResponseId).UpdateCannedResponseRequest(updateCannedResponseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.UpdateCannedResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateCannedResponse`: CannedResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.UpdateCannedResponse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**cannedResponseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCannedResponseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateCannedResponseRequest** | [**UpdateCannedResponseRequest**](UpdateCannedResponseRequest.md) |  | 

### Return type

[**CannedResponse**](CannedResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateLabel

> Label UpdateLabel(ctx, accountId, labelId).UpdateLabelRequest(updateLabelRequest).Execute()

Update a label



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
	labelId := "labelId_example" // string | 
	updateLabelRequest := *openapiclient.NewUpdateLabelRequest() // UpdateLabelRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.UpdateLabel(context.Background(), accountId, labelId).UpdateLabelRequest(updateLabelRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.UpdateLabel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateLabel`: Label
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.UpdateLabel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**labelId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLabelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateLabelRequest** | [**UpdateLabelRequest**](UpdateLabelRequest.md) |  | 

### Return type

[**Label**](Label.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateMacro

> UpdateMacroResponse UpdateMacro(ctx, accountId, macroId).MacroInput(macroInput).Execute()

Update a macro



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
	macroId := "macroId_example" // string | 
	macroInput := *openapiclient.NewMacroInput() // MacroInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ProductivityAPI.UpdateMacro(context.Background(), accountId, macroId).MacroInput(macroInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ProductivityAPI.UpdateMacro``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateMacro`: UpdateMacroResponse
	fmt.Fprintf(os.Stdout, "Response from `ProductivityAPI.UpdateMacro`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**macroId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMacroRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **macroInput** | [**MacroInput**](MacroInput.md) |  | 

### Return type

[**UpdateMacroResponse**](UpdateMacroResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

