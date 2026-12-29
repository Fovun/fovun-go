# \AIAPI

All URIs are relative to *https://app.fovun.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAssistantInbox**](AIAPI.md#AddAssistantInbox) | **Post** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/inboxes | Put an assistant on an inbox
[**AskAssistant**](AIAPI.md#AskAssistant) | **Post** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground | Ask an assistant something
[**BulkUpdateAssistantResponses**](AIAPI.md#BulkUpdateAssistantResponses) | **Post** /api/v1/accounts/{account_id}/captain/bulk_actions | Approve FAQs in bulk
[**CreateApiTool**](AIAPI.md#CreateApiTool) | **Post** /api/v1/accounts/{account_id}/captain/api_tools | Create an action tool
[**CreateAssistant**](AIAPI.md#CreateAssistant) | **Post** /api/v1/accounts/{account_id}/captain/assistants | Create an assistant
[**CreateAssistantResponse**](AIAPI.md#CreateAssistantResponse) | **Post** /api/v1/accounts/{account_id}/captain/assistant_responses | Create an FAQ
[**CreateCopilotMessage**](AIAPI.md#CreateCopilotMessage) | **Post** /api/v1/accounts/{account_id}/captain/copilot_threads/{copilot_thread_id}/copilot_messages | Say something to the copilot
[**CreateCopilotThread**](AIAPI.md#CreateCopilotThread) | **Post** /api/v1/accounts/{account_id}/captain/copilot_threads | Start a copilot thread
[**CreateCopilotUpload**](AIAPI.md#CreateCopilotUpload) | **Post** /api/v1/accounts/{account_id}/captain/direct_uploads | Upload a copilot attachment
[**CreateDocument**](AIAPI.md#CreateDocument) | **Post** /api/v1/accounts/{account_id}/captain/documents | Add a document
[**CreateMcpServer**](AIAPI.md#CreateMcpServer) | **Post** /api/v1/accounts/{account_id}/captain/mcp_servers | Add a connector
[**CreateMcpServerAuthorizeUrl**](AIAPI.md#CreateMcpServerAuthorizeUrl) | **Post** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/authorize_url | Where to authorize a connector
[**CreateScenario**](AIAPI.md#CreateScenario) | **Post** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios | Create a scenario
[**DeauthorizeMcpServer**](AIAPI.md#DeauthorizeMcpServer) | **Delete** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/deauthorize | Forget a connector&#39;s authorization
[**DeleteApiTool**](AIAPI.md#DeleteApiTool) | **Delete** /api/v1/accounts/{account_id}/captain/api_tools/{api_tool_id} | Delete an action tool
[**DeleteAssistant**](AIAPI.md#DeleteAssistant) | **Delete** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id} | Delete an assistant
[**DeleteAssistantResponse**](AIAPI.md#DeleteAssistantResponse) | **Delete** /api/v1/accounts/{account_id}/captain/assistant_responses/{response_id} | Delete an FAQ
[**DeleteDocument**](AIAPI.md#DeleteDocument) | **Delete** /api/v1/accounts/{account_id}/captain/documents/{document_id} | Delete a document
[**DeleteMcpServer**](AIAPI.md#DeleteMcpServer) | **Delete** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id} | Delete a connector
[**DeletePlaygroundSession**](AIAPI.md#DeletePlaygroundSession) | **Delete** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions/{playground_session_id} | Delete a playground run
[**DeleteScenario**](AIAPI.md#DeleteScenario) | **Delete** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios/{scenario_id} | Delete a scenario
[**GetApiTool**](AIAPI.md#GetApiTool) | **Get** /api/v1/accounts/{account_id}/captain/api_tools/{api_tool_id} | Show an action tool
[**GetAssistant**](AIAPI.md#GetAssistant) | **Get** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id} | Show an assistant
[**GetAssistantResponse**](AIAPI.md#GetAssistantResponse) | **Get** /api/v1/accounts/{account_id}/captain/assistant_responses/{response_id} | Show an FAQ
[**GetDocument**](AIAPI.md#GetDocument) | **Get** /api/v1/accounts/{account_id}/captain/documents/{document_id} | Show a document
[**GetMcpServer**](AIAPI.md#GetMcpServer) | **Get** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id} | Show a connector
[**GetPlaygroundSession**](AIAPI.md#GetPlaygroundSession) | **Get** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions/{playground_session_id} | Show a playground run
[**GetScenario**](AIAPI.md#GetScenario) | **Get** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios/{scenario_id} | Show a scenario
[**GetVoice**](AIAPI.md#GetVoice) | **Get** /api/v1/accounts/{account_id}/gradium/voices/{voice_uid} | Show a voice
[**GetVoicePreview**](AIAPI.md#GetVoicePreview) | **Get** /api/v1/accounts/{account_id}/gradium/voices/{voice_uid}/preview | Hear a voice
[**InterruptCopilotThread**](AIAPI.md#InterruptCopilotThread) | **Post** /api/v1/accounts/{account_id}/captain/copilot_threads/{copilot_thread_id}/interrupt | Interrupt the copilot
[**ListApiTools**](AIAPI.md#ListApiTools) | **Get** /api/v1/accounts/{account_id}/captain/api_tools | List action tools
[**ListAssistantInboxes**](AIAPI.md#ListAssistantInboxes) | **Get** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/inboxes | An assistant&#39;s inboxes
[**ListAssistantResponses**](AIAPI.md#ListAssistantResponses) | **Get** /api/v1/accounts/{account_id}/captain/assistant_responses | List FAQs
[**ListAssistantTools**](AIAPI.md#ListAssistantTools) | **Get** /api/v1/accounts/{account_id}/captain/assistants/tools | Available tools
[**ListAssistants**](AIAPI.md#ListAssistants) | **Get** /api/v1/accounts/{account_id}/captain/assistants | List assistants
[**ListCopilotMessages**](AIAPI.md#ListCopilotMessages) | **Get** /api/v1/accounts/{account_id}/captain/copilot_threads/{copilot_thread_id}/copilot_messages | Read a copilot thread
[**ListCopilotThreads**](AIAPI.md#ListCopilotThreads) | **Get** /api/v1/accounts/{account_id}/captain/copilot_threads | List copilot threads
[**ListDocuments**](AIAPI.md#ListDocuments) | **Get** /api/v1/accounts/{account_id}/captain/documents | List documents
[**ListFlows**](AIAPI.md#ListFlows) | **Get** /api/v1/accounts/{account_id}/flows | List flows
[**ListMcpServerResources**](AIAPI.md#ListMcpServerResources) | **Get** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/resources | A connector&#39;s resources and prompts
[**ListMcpServerTools**](AIAPI.md#ListMcpServerTools) | **Get** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/tools | A connector&#39;s tools
[**ListMcpServers**](AIAPI.md#ListMcpServers) | **Get** /api/v1/accounts/{account_id}/captain/mcp_servers | List connectors
[**ListPlaygroundSessions**](AIAPI.md#ListPlaygroundSessions) | **Get** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions | List playground runs
[**ListScenarios**](AIAPI.md#ListScenarios) | **Get** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios | An assistant&#39;s scenarios
[**ListVoiceAgents**](AIAPI.md#ListVoiceAgents) | **Get** /api/v1/accounts/{account_id}/voice_agents | List voice agents
[**ListVoiceFilters**](AIAPI.md#ListVoiceFilters) | **Get** /api/v1/accounts/{account_id}/gradium/voices/facets | Voice filters
[**ListVoices**](AIAPI.md#ListVoices) | **Get** /api/v1/accounts/{account_id}/gradium/voices | List voices
[**RemoveAssistantInbox**](AIAPI.md#RemoveAssistantInbox) | **Delete** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/inboxes/{inbox_id} | Take an assistant off an inbox
[**TestApiTool**](AIAPI.md#TestApiTool) | **Post** /api/v1/accounts/{account_id}/captain/api_tools/test | Try an action tool
[**TestMcpServerConnection**](AIAPI.md#TestMcpServerConnection) | **Post** /api/v1/accounts/{account_id}/captain/mcp_servers/test_connection | Try a connector before saving it
[**TestMcpServerTool**](AIAPI.md#TestMcpServerTool) | **Post** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id}/test_tool | Call a connector&#39;s tool
[**UpdateApiTool**](AIAPI.md#UpdateApiTool) | **Patch** /api/v1/accounts/{account_id}/captain/api_tools/{api_tool_id} | Update an action tool
[**UpdateAssistant**](AIAPI.md#UpdateAssistant) | **Patch** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id} | Give an assistant a voice
[**UpdateAssistantResponse**](AIAPI.md#UpdateAssistantResponse) | **Patch** /api/v1/accounts/{account_id}/captain/assistant_responses/{response_id} | Update an FAQ
[**UpdateMcpServer**](AIAPI.md#UpdateMcpServer) | **Patch** /api/v1/accounts/{account_id}/captain/mcp_servers/{mcp_server_id} | Change who may use a connector
[**UpdatePlaygroundSession**](AIAPI.md#UpdatePlaygroundSession) | **Patch** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/playground_sessions/{playground_session_id} | Rename a playground run
[**UpdateScenario**](AIAPI.md#UpdateScenario) | **Patch** /api/v1/accounts/{account_id}/captain/assistants/{assistant_id}/scenarios/{scenario_id} | Update a scenario



## AddAssistantInbox

> AddAssistantInboxResponse AddAssistantInbox(ctx, accountId, assistantId).AddAssistantInboxRequest(addAssistantInboxRequest).Execute()

Put an assistant on an inbox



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
	assistantId := "assistantId_example" // string | 
	addAssistantInboxRequest := *openapiclient.NewAddAssistantInboxRequest() // AddAssistantInboxRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.AddAssistantInbox(context.Background(), accountId, assistantId).AddAssistantInboxRequest(addAssistantInboxRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.AddAssistantInbox``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AddAssistantInbox`: AddAssistantInboxResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.AddAssistantInbox`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiAddAssistantInboxRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **addAssistantInboxRequest** | [**AddAssistantInboxRequest**](AddAssistantInboxRequest.md) |  | 

### Return type

[**AddAssistantInboxResponse**](AddAssistantInboxResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## AskAssistant

> AskAssistantResponse AskAssistant(ctx, accountId, assistantId).AskAssistantRequest(askAssistantRequest).Execute()

Ask an assistant something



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
	assistantId := "assistantId_example" // string | 
	askAssistantRequest := *openapiclient.NewAskAssistantRequest() // AskAssistantRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.AskAssistant(context.Background(), accountId, assistantId).AskAssistantRequest(askAssistantRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.AskAssistant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AskAssistant`: AskAssistantResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.AskAssistant`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiAskAssistantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **askAssistantRequest** | [**AskAssistantRequest**](AskAssistantRequest.md) |  | 

### Return type

[**AskAssistantResponse**](AskAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkUpdateAssistantResponses

> []ListAssistantResponsesResponsePayloadInner BulkUpdateAssistantResponses(ctx, accountId).BulkUpdateAssistantResponsesRequest(bulkUpdateAssistantResponsesRequest).Execute()

Approve FAQs in bulk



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
	bulkUpdateAssistantResponsesRequest := *openapiclient.NewBulkUpdateAssistantResponsesRequest() // BulkUpdateAssistantResponsesRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.BulkUpdateAssistantResponses(context.Background(), accountId).BulkUpdateAssistantResponsesRequest(bulkUpdateAssistantResponsesRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.BulkUpdateAssistantResponses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkUpdateAssistantResponses`: []ListAssistantResponsesResponsePayloadInner
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.BulkUpdateAssistantResponses`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiBulkUpdateAssistantResponsesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **bulkUpdateAssistantResponsesRequest** | [**BulkUpdateAssistantResponsesRequest**](BulkUpdateAssistantResponsesRequest.md) |  | 

### Return type

[**[]ListAssistantResponsesResponsePayloadInner**](ListAssistantResponsesResponsePayloadInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateApiTool

> CreateApiToolResponse CreateApiTool(ctx, accountId).CreateApiToolRequest(createApiToolRequest).Execute()

Create an action tool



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
	createApiToolRequest := *openapiclient.NewCreateApiToolRequest() // CreateApiToolRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateApiTool(context.Background(), accountId).CreateApiToolRequest(createApiToolRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateApiTool``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateApiTool`: CreateApiToolResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateApiTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateApiToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createApiToolRequest** | [**CreateApiToolRequest**](CreateApiToolRequest.md) |  | 

### Return type

[**CreateApiToolResponse**](CreateApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAssistant

> CreateAssistantResponse CreateAssistant(ctx, accountId).CreateAssistantRequest(createAssistantRequest).Execute()

Create an assistant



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
	createAssistantRequest := *openapiclient.NewCreateAssistantRequest() // CreateAssistantRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateAssistant(context.Background(), accountId).CreateAssistantRequest(createAssistantRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateAssistant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAssistant`: CreateAssistantResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateAssistant`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAssistantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createAssistantRequest** | [**CreateAssistantRequest**](CreateAssistantRequest.md) |  | 

### Return type

[**CreateAssistantResponse**](CreateAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAssistantResponse

> CreateAssistantResponseResponse CreateAssistantResponse(ctx, accountId).CreateAssistantResponseRequest(createAssistantResponseRequest).Execute()

Create an FAQ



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
	createAssistantResponseRequest := *openapiclient.NewCreateAssistantResponseRequest() // CreateAssistantResponseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateAssistantResponse(context.Background(), accountId).CreateAssistantResponseRequest(createAssistantResponseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateAssistantResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAssistantResponse`: CreateAssistantResponseResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateAssistantResponse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAssistantResponseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createAssistantResponseRequest** | [**CreateAssistantResponseRequest**](CreateAssistantResponseRequest.md) |  | 

### Return type

[**CreateAssistantResponseResponse**](CreateAssistantResponseResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCopilotMessage

> CreateCopilotMessageResponse CreateCopilotMessage(ctx, accountId, copilotThreadId).CreateCopilotMessageRequest(createCopilotMessageRequest).Execute()

Say something to the copilot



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
	copilotThreadId := "copilotThreadId_example" // string | 
	createCopilotMessageRequest := *openapiclient.NewCreateCopilotMessageRequest() // CreateCopilotMessageRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateCopilotMessage(context.Background(), accountId, copilotThreadId).CreateCopilotMessageRequest(createCopilotMessageRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateCopilotMessage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCopilotMessage`: CreateCopilotMessageResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateCopilotMessage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**copilotThreadId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCopilotMessageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createCopilotMessageRequest** | [**CreateCopilotMessageRequest**](CreateCopilotMessageRequest.md) |  | 

### Return type

[**CreateCopilotMessageResponse**](CreateCopilotMessageResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCopilotThread

> CreateCopilotThreadResponse CreateCopilotThread(ctx, accountId).CreateCopilotThreadRequest(createCopilotThreadRequest).Execute()

Start a copilot thread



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
	createCopilotThreadRequest := *openapiclient.NewCreateCopilotThreadRequest() // CreateCopilotThreadRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateCopilotThread(context.Background(), accountId).CreateCopilotThreadRequest(createCopilotThreadRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateCopilotThread``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCopilotThread`: CreateCopilotThreadResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateCopilotThread`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCopilotThreadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCopilotThreadRequest** | [**CreateCopilotThreadRequest**](CreateCopilotThreadRequest.md) |  | 

### Return type

[**CreateCopilotThreadResponse**](CreateCopilotThreadResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCopilotUpload

> CreateCopilotUploadResponse CreateCopilotUpload(ctx, accountId).CreateCopilotUploadRequest(createCopilotUploadRequest).Execute()

Upload a copilot attachment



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
	createCopilotUploadRequest := *openapiclient.NewCreateCopilotUploadRequest() // CreateCopilotUploadRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateCopilotUpload(context.Background(), accountId).CreateCopilotUploadRequest(createCopilotUploadRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateCopilotUpload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCopilotUpload`: CreateCopilotUploadResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateCopilotUpload`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCopilotUploadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCopilotUploadRequest** | [**CreateCopilotUploadRequest**](CreateCopilotUploadRequest.md) |  | 

### Return type

[**CreateCopilotUploadResponse**](CreateCopilotUploadResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateDocument

> CreateDocumentResponse CreateDocument(ctx, accountId).CreateDocumentRequest(createDocumentRequest).Execute()

Add a document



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
	createDocumentRequest := *openapiclient.NewCreateDocumentRequest() // CreateDocumentRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateDocument(context.Background(), accountId).CreateDocumentRequest(createDocumentRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateDocument``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateDocument`: CreateDocumentResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateDocument`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDocumentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createDocumentRequest** | [**CreateDocumentRequest**](CreateDocumentRequest.md) |  | 

### Return type

[**CreateDocumentResponse**](CreateDocumentResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateMcpServer

> CreateMcpServerResponse CreateMcpServer(ctx, accountId).CreateMcpServerRequest(createMcpServerRequest).Execute()

Add a connector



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
	createMcpServerRequest := *openapiclient.NewCreateMcpServerRequest() // CreateMcpServerRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateMcpServer(context.Background(), accountId).CreateMcpServerRequest(createMcpServerRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateMcpServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateMcpServer`: CreateMcpServerResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateMcpServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMcpServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createMcpServerRequest** | [**CreateMcpServerRequest**](CreateMcpServerRequest.md) |  | 

### Return type

[**CreateMcpServerResponse**](CreateMcpServerResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateMcpServerAuthorizeUrl

> CreateMcpServerAuthorizeUrlResponse CreateMcpServerAuthorizeUrl(ctx, accountId, mcpServerId).Execute()

Where to authorize a connector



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
	mcpServerId := "mcpServerId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateMcpServerAuthorizeUrl(context.Background(), accountId, mcpServerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateMcpServerAuthorizeUrl``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateMcpServerAuthorizeUrl`: CreateMcpServerAuthorizeUrlResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateMcpServerAuthorizeUrl`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMcpServerAuthorizeUrlRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**CreateMcpServerAuthorizeUrlResponse**](CreateMcpServerAuthorizeUrlResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateScenario

> CreateScenarioResponse CreateScenario(ctx, accountId, assistantId).CreateScenarioRequest(createScenarioRequest).Execute()

Create a scenario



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
	assistantId := "assistantId_example" // string | 
	createScenarioRequest := *openapiclient.NewCreateScenarioRequest() // CreateScenarioRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.CreateScenario(context.Background(), accountId, assistantId).CreateScenarioRequest(createScenarioRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.CreateScenario``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateScenario`: CreateScenarioResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.CreateScenario`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateScenarioRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createScenarioRequest** | [**CreateScenarioRequest**](CreateScenarioRequest.md) |  | 

### Return type

[**CreateScenarioResponse**](CreateScenarioResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeauthorizeMcpServer

> DeauthorizeMcpServer(ctx, accountId, mcpServerId).Execute()

Forget a connector's authorization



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
	mcpServerId := "mcpServerId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeauthorizeMcpServer(context.Background(), accountId, mcpServerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeauthorizeMcpServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeauthorizeMcpServerRequest struct via the builder pattern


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


## DeleteApiTool

> DeleteApiTool(ctx, accountId, apiToolId).Execute()

Delete an action tool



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
	apiToolId := "apiToolId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeleteApiTool(context.Background(), accountId, apiToolId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeleteApiTool``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**apiToolId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteApiToolRequest struct via the builder pattern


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


## DeleteAssistant

> DeleteAssistant(ctx, accountId, assistantId).Execute()

Delete an assistant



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
	assistantId := "assistantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeleteAssistant(context.Background(), accountId, assistantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeleteAssistant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAssistantRequest struct via the builder pattern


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


## DeleteAssistantResponse

> DeleteAssistantResponse(ctx, accountId, responseId).Execute()

Delete an FAQ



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
	responseId := "responseId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeleteAssistantResponse(context.Background(), accountId, responseId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeleteAssistantResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**responseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAssistantResponseRequest struct via the builder pattern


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


## DeleteDocument

> DeleteDocument(ctx, accountId, documentId).Execute()

Delete a document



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
	documentId := "documentId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeleteDocument(context.Background(), accountId, documentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeleteDocument``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**documentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteDocumentRequest struct via the builder pattern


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


## DeleteMcpServer

> DeleteMcpServer(ctx, accountId, mcpServerId).Execute()

Delete a connector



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
	mcpServerId := "mcpServerId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeleteMcpServer(context.Background(), accountId, mcpServerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeleteMcpServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMcpServerRequest struct via the builder pattern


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


## DeletePlaygroundSession

> DeletePlaygroundSession(ctx, accountId, assistantId, playgroundSessionId).Execute()

Delete a playground run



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
	assistantId := "assistantId_example" // string | 
	playgroundSessionId := "playgroundSessionId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeletePlaygroundSession(context.Background(), accountId, assistantId, playgroundSessionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeletePlaygroundSession``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**playgroundSessionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePlaygroundSessionRequest struct via the builder pattern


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


## DeleteScenario

> DeleteScenario(ctx, accountId, assistantId, scenarioId).Execute()

Delete a scenario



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
	assistantId := "assistantId_example" // string | 
	scenarioId := "scenarioId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.DeleteScenario(context.Background(), accountId, assistantId, scenarioId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.DeleteScenario``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**scenarioId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteScenarioRequest struct via the builder pattern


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


## GetApiTool

> GetApiToolResponse GetApiTool(ctx, accountId, apiToolId).Execute()

Show an action tool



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
	apiToolId := "apiToolId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetApiTool(context.Background(), accountId, apiToolId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetApiTool``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetApiTool`: GetApiToolResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetApiTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**apiToolId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetApiToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetApiToolResponse**](GetApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAssistant

> GetAssistantResponse GetAssistant(ctx, accountId, assistantId).Execute()

Show an assistant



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
	assistantId := "assistantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetAssistant(context.Background(), accountId, assistantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetAssistant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAssistant`: GetAssistantResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetAssistant`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAssistantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetAssistantResponse**](GetAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAssistantResponse

> GetAssistantResponseResponse GetAssistantResponse(ctx, accountId, responseId).Execute()

Show an FAQ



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
	responseId := "responseId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetAssistantResponse(context.Background(), accountId, responseId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetAssistantResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAssistantResponse`: GetAssistantResponseResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetAssistantResponse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**responseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAssistantResponseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetAssistantResponseResponse**](GetAssistantResponseResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetDocument

> GetDocumentResponse GetDocument(ctx, accountId, documentId).Execute()

Show a document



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
	documentId := "documentId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetDocument(context.Background(), accountId, documentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetDocument``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDocument`: GetDocumentResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetDocument`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**documentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDocumentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetDocumentResponse**](GetDocumentResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMcpServer

> GetMcpServerResponse GetMcpServer(ctx, accountId, mcpServerId).Execute()

Show a connector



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
	mcpServerId := "mcpServerId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetMcpServer(context.Background(), accountId, mcpServerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetMcpServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMcpServer`: GetMcpServerResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetMcpServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMcpServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetMcpServerResponse**](GetMcpServerResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPlaygroundSession

> GetPlaygroundSessionResponse GetPlaygroundSession(ctx, accountId, assistantId, playgroundSessionId).Execute()

Show a playground run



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
	assistantId := "assistantId_example" // string | 
	playgroundSessionId := "playgroundSessionId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetPlaygroundSession(context.Background(), accountId, assistantId, playgroundSessionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetPlaygroundSession``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPlaygroundSession`: GetPlaygroundSessionResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetPlaygroundSession`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**playgroundSessionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPlaygroundSessionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**GetPlaygroundSessionResponse**](GetPlaygroundSessionResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetScenario

> GetScenarioResponse GetScenario(ctx, accountId, assistantId, scenarioId).Execute()

Show a scenario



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
	assistantId := "assistantId_example" // string | 
	scenarioId := "scenarioId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetScenario(context.Background(), accountId, assistantId, scenarioId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetScenario``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetScenario`: GetScenarioResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetScenario`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**scenarioId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetScenarioRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**GetScenarioResponse**](GetScenarioResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetVoice

> GetVoiceResponse GetVoice(ctx, accountId, voiceUid).Execute()

Show a voice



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
	voiceUid := "voiceUid_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetVoice(context.Background(), accountId, voiceUid).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetVoice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetVoice`: GetVoiceResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetVoice`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**voiceUid** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetVoiceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetVoiceResponse**](GetVoiceResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetVoicePreview

> *os.File GetVoicePreview(ctx, accountId, voiceUid).Execute()

Hear a voice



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
	voiceUid := "voiceUid_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.GetVoicePreview(context.Background(), accountId, voiceUid).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.GetVoicePreview``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetVoicePreview`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.GetVoicePreview`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**voiceUid** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetVoicePreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[***os.File**](*os.File.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: audio/wav

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## InterruptCopilotThread

> InterruptCopilotThread(ctx, accountId, copilotThreadId).Execute()

Interrupt the copilot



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
	copilotThreadId := "copilotThreadId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.InterruptCopilotThread(context.Background(), accountId, copilotThreadId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.InterruptCopilotThread``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**copilotThreadId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiInterruptCopilotThreadRequest struct via the builder pattern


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


## ListApiTools

> ListApiToolsResponse ListApiTools(ctx, accountId).Execute()

List action tools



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
	resp, r, err := apiClient.AIAPI.ListApiTools(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListApiTools``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListApiTools`: ListApiToolsResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListApiTools`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListApiToolsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListApiToolsResponse**](ListApiToolsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAssistantInboxes

> ListAssistantInboxesResponse ListAssistantInboxes(ctx, accountId, assistantId).Execute()

An assistant's inboxes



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
	assistantId := "assistantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListAssistantInboxes(context.Background(), accountId, assistantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListAssistantInboxes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAssistantInboxes`: ListAssistantInboxesResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListAssistantInboxes`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAssistantInboxesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListAssistantInboxesResponse**](ListAssistantInboxesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAssistantResponses

> ListAssistantResponsesResponse ListAssistantResponses(ctx, accountId).Execute()

List FAQs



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
	resp, r, err := apiClient.AIAPI.ListAssistantResponses(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListAssistantResponses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAssistantResponses`: ListAssistantResponsesResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListAssistantResponses`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAssistantResponsesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListAssistantResponsesResponse**](ListAssistantResponsesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAssistantTools

> []ListAssistantToolsResponseInner ListAssistantTools(ctx, accountId).Execute()

Available tools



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
	resp, r, err := apiClient.AIAPI.ListAssistantTools(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListAssistantTools``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAssistantTools`: []ListAssistantToolsResponseInner
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListAssistantTools`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAssistantToolsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]ListAssistantToolsResponseInner**](ListAssistantToolsResponseInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAssistants

> ListAssistantsResponse ListAssistants(ctx, accountId).Execute()

List assistants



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
	resp, r, err := apiClient.AIAPI.ListAssistants(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListAssistants``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAssistants`: ListAssistantsResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListAssistants`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAssistantsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListAssistantsResponse**](ListAssistantsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCopilotMessages

> ListCopilotMessagesResponse ListCopilotMessages(ctx, accountId, copilotThreadId).Execute()

Read a copilot thread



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
	copilotThreadId := "copilotThreadId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListCopilotMessages(context.Background(), accountId, copilotThreadId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListCopilotMessages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCopilotMessages`: ListCopilotMessagesResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListCopilotMessages`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**copilotThreadId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCopilotMessagesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListCopilotMessagesResponse**](ListCopilotMessagesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCopilotThreads

> ListCopilotThreadsResponse ListCopilotThreads(ctx, accountId).Execute()

List copilot threads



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
	resp, r, err := apiClient.AIAPI.ListCopilotThreads(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListCopilotThreads``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCopilotThreads`: ListCopilotThreadsResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListCopilotThreads`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCopilotThreadsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListCopilotThreadsResponse**](ListCopilotThreadsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListDocuments

> ListDocumentsResponse ListDocuments(ctx, accountId).Execute()

List documents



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
	resp, r, err := apiClient.AIAPI.ListDocuments(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListDocuments``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListDocuments`: ListDocumentsResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListDocuments`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListDocumentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListDocumentsResponse**](ListDocumentsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListFlows

> []interface{} ListFlows(ctx, accountId).Execute()

List flows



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
	resp, r, err := apiClient.AIAPI.ListFlows(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListFlows``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListFlows`: []interface{}
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListFlows`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListFlowsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**[]interface{}**

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListMcpServerResources

> ListMcpServerResourcesResponse ListMcpServerResources(ctx, accountId, mcpServerId).Execute()

A connector's resources and prompts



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
	mcpServerId := "mcpServerId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListMcpServerResources(context.Background(), accountId, mcpServerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListMcpServerResources``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMcpServerResources`: ListMcpServerResourcesResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListMcpServerResources`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMcpServerResourcesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListMcpServerResourcesResponse**](ListMcpServerResourcesResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListMcpServerTools

> ListMcpServerToolsResponse ListMcpServerTools(ctx, accountId, mcpServerId).Execute()

A connector's tools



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
	mcpServerId := "mcpServerId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListMcpServerTools(context.Background(), accountId, mcpServerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListMcpServerTools``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMcpServerTools`: ListMcpServerToolsResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListMcpServerTools`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMcpServerToolsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListMcpServerToolsResponse**](ListMcpServerToolsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListMcpServers

> ListMcpServersResponse ListMcpServers(ctx, accountId).Execute()

List connectors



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
	resp, r, err := apiClient.AIAPI.ListMcpServers(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListMcpServers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMcpServers`: ListMcpServersResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListMcpServers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMcpServersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListMcpServersResponse**](ListMcpServersResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPlaygroundSessions

> ListPlaygroundSessionsResponse ListPlaygroundSessions(ctx, accountId, assistantId).Execute()

List playground runs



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
	assistantId := "assistantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListPlaygroundSessions(context.Background(), accountId, assistantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListPlaygroundSessions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPlaygroundSessions`: ListPlaygroundSessionsResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListPlaygroundSessions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPlaygroundSessionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListPlaygroundSessionsResponse**](ListPlaygroundSessionsResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListScenarios

> ListScenariosResponse ListScenarios(ctx, accountId, assistantId).Execute()

An assistant's scenarios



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
	assistantId := "assistantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListScenarios(context.Background(), accountId, assistantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListScenarios``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListScenarios`: ListScenariosResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListScenarios`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListScenariosRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListScenariosResponse**](ListScenariosResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListVoiceAgents

> ListVoiceAgents(ctx, accountId).Execute()

List voice agents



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
	r, err := apiClient.AIAPI.ListVoiceAgents(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListVoiceAgents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListVoiceAgentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListVoiceFilters

> ListVoiceFiltersResponse ListVoiceFilters(ctx, accountId).Execute()

Voice filters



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
	resp, r, err := apiClient.AIAPI.ListVoiceFilters(context.Background(), accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListVoiceFilters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListVoiceFilters`: ListVoiceFiltersResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListVoiceFilters`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListVoiceFiltersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListVoiceFiltersResponse**](ListVoiceFiltersResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListVoices

> []ListVoicesResponseInner ListVoices(ctx, accountId).Limit(limit).Execute()

List voices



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
	limit := "2" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.ListVoices(context.Background(), accountId).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.ListVoices``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListVoices`: []ListVoicesResponseInner
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.ListVoices`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListVoicesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **string** |  | 

### Return type

[**[]ListVoicesResponseInner**](ListVoicesResponseInner.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveAssistantInbox

> RemoveAssistantInbox(ctx, accountId, assistantId, inboxId).Execute()

Take an assistant off an inbox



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
	assistantId := "assistantId_example" // string | 
	inboxId := "inboxId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.RemoveAssistantInbox(context.Background(), accountId, assistantId, inboxId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.RemoveAssistantInbox``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**inboxId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemoveAssistantInboxRequest struct via the builder pattern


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


## TestApiTool

> TestApiToolResponse TestApiTool(ctx, accountId).TestApiToolRequest(testApiToolRequest).Execute()

Try an action tool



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
	testApiToolRequest := *openapiclient.NewTestApiToolRequest() // TestApiToolRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.TestApiTool(context.Background(), accountId).TestApiToolRequest(testApiToolRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.TestApiTool``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TestApiTool`: TestApiToolResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.TestApiTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTestApiToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **testApiToolRequest** | [**TestApiToolRequest**](TestApiToolRequest.md) |  | 

### Return type

[**TestApiToolResponse**](TestApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TestMcpServerConnection

> TestMcpServerConnection(ctx, accountId).TestMcpServerConnectionRequest(testMcpServerConnectionRequest).Execute()

Try a connector before saving it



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
	testMcpServerConnectionRequest := *openapiclient.NewTestMcpServerConnectionRequest() // TestMcpServerConnectionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AIAPI.TestMcpServerConnection(context.Background(), accountId).TestMcpServerConnectionRequest(testMcpServerConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.TestMcpServerConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTestMcpServerConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **testMcpServerConnectionRequest** | [**TestMcpServerConnectionRequest**](TestMcpServerConnectionRequest.md) |  | 

### Return type

 (empty response body)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TestMcpServerTool

> TestMcpServerToolResponse TestMcpServerTool(ctx, accountId, mcpServerId).TestMcpServerToolRequest(testMcpServerToolRequest).Execute()

Call a connector's tool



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
	mcpServerId := "mcpServerId_example" // string | 
	testMcpServerToolRequest := *openapiclient.NewTestMcpServerToolRequest() // TestMcpServerToolRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.TestMcpServerTool(context.Background(), accountId, mcpServerId).TestMcpServerToolRequest(testMcpServerToolRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.TestMcpServerTool``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TestMcpServerTool`: TestMcpServerToolResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.TestMcpServerTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTestMcpServerToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **testMcpServerToolRequest** | [**TestMcpServerToolRequest**](TestMcpServerToolRequest.md) |  | 

### Return type

[**TestMcpServerToolResponse**](TestMcpServerToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateApiTool

> UpdateApiToolResponse UpdateApiTool(ctx, accountId, apiToolId).UpdateApiToolRequest(updateApiToolRequest).Execute()

Update an action tool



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
	apiToolId := "apiToolId_example" // string | 
	updateApiToolRequest := *openapiclient.NewUpdateApiToolRequest() // UpdateApiToolRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.UpdateApiTool(context.Background(), accountId, apiToolId).UpdateApiToolRequest(updateApiToolRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.UpdateApiTool``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateApiTool`: UpdateApiToolResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.UpdateApiTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**apiToolId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateApiToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateApiToolRequest** | [**UpdateApiToolRequest**](UpdateApiToolRequest.md) |  | 

### Return type

[**UpdateApiToolResponse**](UpdateApiToolResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAssistant

> UpdateAssistantResponse UpdateAssistant(ctx, accountId, assistantId).UpdateAssistantRequest(updateAssistantRequest).Execute()

Give an assistant a voice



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
	assistantId := "assistantId_example" // string | 
	updateAssistantRequest := *openapiclient.NewUpdateAssistantRequest() // UpdateAssistantRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.UpdateAssistant(context.Background(), accountId, assistantId).UpdateAssistantRequest(updateAssistantRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.UpdateAssistant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAssistant`: UpdateAssistantResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.UpdateAssistant`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAssistantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateAssistantRequest** | [**UpdateAssistantRequest**](UpdateAssistantRequest.md) |  | 

### Return type

[**UpdateAssistantResponse**](UpdateAssistantResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAssistantResponse

> UpdateAssistantResponseResponse UpdateAssistantResponse(ctx, accountId, responseId).UpdateAssistantResponseRequest(updateAssistantResponseRequest).Execute()

Update an FAQ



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
	responseId := "responseId_example" // string | 
	updateAssistantResponseRequest := *openapiclient.NewUpdateAssistantResponseRequest() // UpdateAssistantResponseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.UpdateAssistantResponse(context.Background(), accountId, responseId).UpdateAssistantResponseRequest(updateAssistantResponseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.UpdateAssistantResponse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAssistantResponse`: UpdateAssistantResponseResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.UpdateAssistantResponse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**responseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAssistantResponseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateAssistantResponseRequest** | [**UpdateAssistantResponseRequest**](UpdateAssistantResponseRequest.md) |  | 

### Return type

[**UpdateAssistantResponseResponse**](UpdateAssistantResponseResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateMcpServer

> UpdateMcpServerResponse UpdateMcpServer(ctx, accountId, mcpServerId).UpdateMcpServerRequest(updateMcpServerRequest).Execute()

Change who may use a connector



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
	mcpServerId := "mcpServerId_example" // string | 
	updateMcpServerRequest := *openapiclient.NewUpdateMcpServerRequest() // UpdateMcpServerRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.UpdateMcpServer(context.Background(), accountId, mcpServerId).UpdateMcpServerRequest(updateMcpServerRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.UpdateMcpServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateMcpServer`: UpdateMcpServerResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.UpdateMcpServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**mcpServerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMcpServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateMcpServerRequest** | [**UpdateMcpServerRequest**](UpdateMcpServerRequest.md) |  | 

### Return type

[**UpdateMcpServerResponse**](UpdateMcpServerResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePlaygroundSession

> UpdatePlaygroundSessionResponse UpdatePlaygroundSession(ctx, accountId, assistantId, playgroundSessionId).UpdatePlaygroundSessionRequest(updatePlaygroundSessionRequest).Execute()

Rename a playground run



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
	assistantId := "assistantId_example" // string | 
	playgroundSessionId := "playgroundSessionId_example" // string | 
	updatePlaygroundSessionRequest := *openapiclient.NewUpdatePlaygroundSessionRequest() // UpdatePlaygroundSessionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.UpdatePlaygroundSession(context.Background(), accountId, assistantId, playgroundSessionId).UpdatePlaygroundSessionRequest(updatePlaygroundSessionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.UpdatePlaygroundSession``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePlaygroundSession`: UpdatePlaygroundSessionResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.UpdatePlaygroundSession`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**playgroundSessionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePlaygroundSessionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **updatePlaygroundSessionRequest** | [**UpdatePlaygroundSessionRequest**](UpdatePlaygroundSessionRequest.md) |  | 

### Return type

[**UpdatePlaygroundSessionResponse**](UpdatePlaygroundSessionResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateScenario

> UpdateScenarioResponse UpdateScenario(ctx, accountId, assistantId, scenarioId).UpdateScenarioRequest(updateScenarioRequest).Execute()

Update a scenario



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
	assistantId := "assistantId_example" // string | 
	scenarioId := "scenarioId_example" // string | 
	updateScenarioRequest := *openapiclient.NewUpdateScenarioRequest() // UpdateScenarioRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AIAPI.UpdateScenario(context.Background(), accountId, assistantId, scenarioId).UpdateScenarioRequest(updateScenarioRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AIAPI.UpdateScenario``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateScenario`: UpdateScenarioResponse
	fmt.Fprintf(os.Stdout, "Response from `AIAPI.UpdateScenario`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 
**assistantId** | **string** |  | 
**scenarioId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateScenarioRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **updateScenarioRequest** | [**UpdateScenarioRequest**](UpdateScenarioRequest.md) |  | 

### Return type

[**UpdateScenarioResponse**](UpdateScenarioResponse.md)

### Authorization

[apiAccessToken](../README.md#apiAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

