# Reference
## Chat
<details><summary><code>client.Chat.ListChatCompletions() -> *apgsdkgo.ListChatCompletionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of chat completions (prompts) for the agent, with applied tags expanded as { id, name } and share metadata.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ListChatCompletionsRequest{
    Traceparent: apgsdkgo.String(
        "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    ),
}
client.Chat.ListChatCompletions(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `*int` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**agentID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**channelID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**bibleID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**cached:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**client:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**configID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**conversationID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**deviceID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**flagged:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**favorited:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**language:** `*string` — A 2-letter code, a 3-letter code, or a locale. Matched as the stored tag.
    
</dd>
</dl>

<dl>
<dd>

**liked:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**sessionID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**userID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**traceparent:** `*string` — W3C Trace Context parent. When present, the Agent continues this trace for the request. Applies to all `/api/v1` endpoints.
    
</dd>
</dl>

<dl>
<dd>

**tracestate:** `*string` — Optional W3C tracestate associated with traceparent.
    
</dd>
</dl>

<dl>
<dd>

**baggage:** `*string` — Optional W3C baggage. Prompt text is never copied onto spans.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.CreateChatCompletion(request) -> *apgsdkgo.ChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a chat completion using the agent's configured model. Supports both streaming and non-streaming responses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ChatCompletionRequest{
    Traceparent: apgsdkgo.String(
        "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    ),
}
client.Chat.CreateChatCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**traceparent:** `*string` — W3C Trace Context parent. When present, the Agent continues this trace for the request. Applies to all `/api/v1` endpoints.
    
</dd>
</dl>

<dl>
<dd>

**tracestate:** `*string` — Optional W3C tracestate associated with traceparent.
    
</dd>
</dl>

<dl>
<dd>

**baggage:** `*string` — Optional W3C baggage. Prompt text is never copied onto spans.
    
</dd>
</dl>

<dl>
<dd>

**audio:** `map[string]any` 
    
</dd>
</dl>

<dl>
<dd>

**frequencyPenalty:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**logitBias:** `map[string]any` 
    
</dd>
</dl>

<dl>
<dd>

**logprobs:** `*apgsdkgo.ChatCompletionRequestLogprobs` 
    
</dd>
</dl>

<dl>
<dd>

**topLogprobs:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**maxCompletionTokens:** `*int` — Output-token cap for this request. An API key may set this above the agent's Max Output Tokens. The value cannot exceed the model's maximum. Requests without an API key keep the agent's Max Output Tokens.
    
</dd>
</dl>

<dl>
<dd>

**maxTokens:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**numSources:** `*int` — Retrieval-source cap for this request. Replaces the responder's Max Sources. 0 includes no sources, including sources carried forward from earlier turns. Omit this field to keep the responder setting.
    
</dd>
</dl>

<dl>
<dd>

**messages:** `[]*apgsdkgo.ChatMessage` — Chat messages in OpenAI format. Required when `prompt` is omitted.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `*apgsdkgo.ChatCompletionRequestMetadata` 
    
</dd>
</dl>

<dl>
<dd>

**modalities:** `[]any` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**n:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**parallelToolCalls:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**prediction:** `map[string]any` 
    
</dd>
</dl>

<dl>
<dd>

**presencePenalty:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**prompt:** `*string` — User text to complete. Required when `messages` is omitted.
    
</dd>
</dl>

<dl>
<dd>

**reasoningEffort:** `*apgsdkgo.ChatCompletionRequestReasoningEffort` 
    
</dd>
</dl>

<dl>
<dd>

**verbosity:** `*apgsdkgo.ChatCompletionRequestVerbosity` 
    
</dd>
</dl>

<dl>
<dd>

**responseFormat:** `*apgsdkgo.ChatCompletionRequestResponseFormat` 
    
</dd>
</dl>

<dl>
<dd>

**seed:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**serviceTier:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**stop:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**store:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**stream:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**streamOptions:** `map[string]any` 
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**topP:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**tools:** `[]any` — OpenAI-compatible function tool definitions. Passed through to the model as declaration-only tools (the client executes them and returns role=tool messages).
    
</dd>
</dl>

<dl>
<dd>

**toolChoice:** `*apgsdkgo.ChatCompletionRequestToolChoice` 
    
</dd>
</dl>

<dl>
<dd>

**user:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.LikeCompletion(ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the like status of a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.LikeRequest{
    ID: "id",
    Liked: true,
}
client.Chat.LikeCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**liked:** `bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.FlagCompletion(ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the flagged status of a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.FlagRequest{
    ID: "id",
    Flagged: true,
}
client.Chat.FlagCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**flagged:** `bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.FeedbackCompletion(ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds user feedback to a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.FeedbackRequest{
    ID: "id",
    Feedback: "feedback",
}
client.Chat.FeedbackCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**feedback:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.ShareCompletion(ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a share record for a specific chat completion
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ShareRequest{
    ID: "id",
}
client.Chat.ShareCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID of the chat completion
    
</dd>
</dl>

<dl>
<dd>

**conversationID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**sessionID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**userID:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.ScrubCompletion(ID) -> *apgsdkgo.ScrubCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces this chat completion's message-adjacent text with a placeholder. Conversation rows, identifiers, likes, flags, and analytics identity stay in place. Repeat calls finish leftover rows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ScrubCompletionRequest{
    ID: "id",
}
client.Chat.ScrubCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The numeric id or UUID of the chat completion
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.AnonymizeCompletion(ID) -> *apgsdkgo.AnonymizeCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redacts detected personal data in this chat completion's message-adjacent text with regex, then an optional hosted redaction service when the Agent has that option on. Conversation rows, identifiers, likes, flags, and analytics identity stay in place. Repeat calls finish leftover rows and skip text that is already redacted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.AnonymizeCompletionRequest{
    ID: "id",
}
client.Chat.AnonymizeCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The numeric id or UUID of the chat completion
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Chat.GetChatCompletion(ID) -> *apgsdkgo.GetChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single chat completion (prompt) by numeric id or UUID, including applied tags, guardrail/cta metadata, share metadata, and automation results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetChatCompletionRequest{
    ID: "id",
}
client.Chat.GetChatCompletion(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The numeric id or UUID of the chat completion
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Corpus
<details><summary><code>client.Corpus.SearchCorpus(request) -> *apgsdkgo.SearchCorpusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Performs a semantic search across the agent's corpus of knowledge
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.CorpusSearchRequest{
    Query: "query",
}
client.Corpus.SearchCorpus(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**promptID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**filters:** `*apgsdkgo.CorpusSearchRequestFilters` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Corpus.LogCorpusView(Model, ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a user viewed a specific corpus item
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ViewRequest{
    Model: "model",
    ID: "id",
    PromptID: "prompt_id",
}
client.Corpus.LogCorpusView(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `string` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `string` — The ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**promptID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userID:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Corpus.LogCorpusImpression(Model, ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a corpus item was shown to a user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ImpressionRequest{
    Model: "model",
    ID: "id",
    PromptID: "prompt_id",
}
client.Corpus.LogCorpusImpression(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `string` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `string` — The ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**promptID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userID:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Corpus.LogCorpusReferralRedirect(Model, ID) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records a referral for a corpus item and, when a `url` is supplied, issues a 302 redirect to it. Without a `url`, responds with a success message. Requires either the search API entitlement or a signed `browser_key` cookie.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.LogCorpusReferralRedirectRequest{
    Model: "model",
    ID: "id",
    PromptID: "prompt_id",
}
client.Corpus.LogCorpusReferralRedirect(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `string` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `string` — The numeric ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**promptID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**url:** `*string` — URL-encoded destination to redirect to after logging the referral.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Corpus.LogCorpusReferral(Model, ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a user was referred to a corpus item
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReferralRequest{
    Model: "model",
    ID: "id",
    PromptID: "prompt_id",
}
client.Corpus.LogCorpusReferral(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `string` — Listing model. One of collection, contributor, organization, or source.
    
</dd>
</dl>

<dl>
<dd>

**id:** `string` — The ID of the corpus item
    
</dd>
</dl>

<dl>
<dd>

**promptID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userID:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluators
<details><summary><code>client.Evaluators.ListEvaluations(ID) -> *apgsdkgo.ListEvaluationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of evaluations for the evaluator, scoped to the requesting agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ListEvaluationsRequest{
    ID: "id",
}
client.Evaluators.ListEvaluations(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID or key of the evaluator
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `*int` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**minTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minDuration:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxDuration:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minScore:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxScore:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**passed:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**benchmark:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**benchmarkRunID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**benchmarkQuestionID:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Evaluators.EvaluateContent(ID, request) -> *apgsdkgo.EvaluateContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs an evaluation on the provided content using the specified evaluator
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.EvaluatorRequest{
    ID: "id",
    Content: &apgsdkgo.EvaluatorRequestContent{
        String: "content",
    },
}
client.Evaluators.EvaluateContent(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID or key of the evaluator
    
</dd>
</dl>

<dl>
<dd>

**frequencyPenalty:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**confidenceThreshold:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**content:** `*apgsdkgo.EvaluatorRequestContent` — Text to evaluate, an array of strings, or chat messages.
    
</dd>
</dl>

<dl>
<dd>

**model:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**presencePenalty:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**reasoningEffort:** `*apgsdkgo.EvaluatorRequestReasoningEffort` 
    
</dd>
</dl>

<dl>
<dd>

**verbosity:** `*apgsdkgo.EvaluatorRequestVerbosity` 
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**topP:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**variables:** `map[string]*string` — Flat string key/value pairs substituted into `{key}` placeholders in the evaluator prompt. Reserved keys (`options`, `option_descriptions`, `criteria`) cannot be overridden. Not persisted; omitted from the response.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Evaluators.GetEvaluation(ID, EvaluationID) -> *apgsdkgo.GetEvaluationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single evaluation for the evaluator, scoped to the requesting agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetEvaluationRequest{
    ID: "id",
    EvaluationID: "evaluationId",
}
client.Evaluators.GetEvaluation(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The id or key of the evaluator
    
</dd>
</dl>

<dl>
<dd>

**evaluationID:** `string` — The id or UUID of the evaluation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## CTAs
<details><summary><code>client.CtAs.MatchCtas(request) -> *apgsdkgo.MatchCtasResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds matching CTAs based on conversation context, user, session, device, or messages
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.CtaMatchRequest{}
client.CtAs.MatchCtas(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**client:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**device:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**language:** `*apgsdkgo.CtaMatchRequestLanguage` — Language code, `auto` to detect from the prompt, or a language id. A numeric string is a code.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**messages:** `[]*apgsdkgo.ChatMessage` — Chat messages in OpenAI format.
    
</dd>
</dl>

<dl>
<dd>

**session:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**user:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**variables:** `map[string]*string` — Flat string key/value pairs substituted into `{key}` placeholders in evaluator prompts run during CTA matching. Not persisted.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CtAs.LogCtaClick(ID, request) -> *apgsdkgo.SuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that a user clicked on a specific CTA
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.CtaClickRequest{
    ID: "id",
    PromptID: "prompt_id",
}
client.CtAs.LogCtaClick(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The ID of the CTA
    
</dd>
</dl>

<dl>
<dd>

**promptID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.Users.ListUsers() -> *apgsdkgo.ListUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of users for the agent's team, with applied tags expanded as { id, name } and the persisted responder id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ListUsersRequest{}
client.Users.ListUsers(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `*int` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**externalID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `*string` — Comma-separated tag ids.
    
</dd>
</dl>

<dl>
<dd>

**responderID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxTimestamp:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.ListUserFlags() -> *apgsdkgo.ListUserFlagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of user flag definitions for the agent's team (all columns from user_flags), ordered by id ascending.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ListUserFlagsRequest{}
client.Users.ListUserFlags(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `*int` — Results per page (clamped to 100).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.GetUser(UserID) -> *apgsdkgo.GetUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single user by external id or internal id, with expanded tags and the persisted responder for the agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetUserRequest{
    UserID: "user_id",
}
client.Users.GetUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — The user's external id or internal id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.UpdateUser(UserID, request) -> *apgsdkgo.UpdateUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a user's external_id and/or tags and upserts the persisted responder for the agent. Only provided fields are changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.UserUpdateRequest{
    UserID: "user_id",
}
client.Users.UpdateUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — The user's external id or internal id
    
</dd>
</dl>

<dl>
<dd>

**externalID:** `*string` — Your external identifier for the user.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `[]*apgsdkgo.UserUpdateRequestTagsItem` — Applied tags as a mix of existing tag ids and/or default-language tag names. Unknown ids or names are rejected. Tags are mirror-owned and never created here.
    
</dd>
</dl>

<dl>
<dd>

**responderID:** `*int` — Responder to persist for this user on the requesting agent. Must be active on the agent.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.ScrubUser(UserID) -> *apgsdkgo.ScrubUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces this user's message-adjacent text with a placeholder. Conversation rows, identifiers, flags, and analytics identity stay in place. Repeat calls finish leftover rows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ScrubUserRequest{
    UserID: "user_id",
}
client.Users.ScrubUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — The user's external id or internal id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.AnonymizeUser(UserID) -> *apgsdkgo.AnonymizeUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redacts detected personal data in this user's message-adjacent text with regex, then an optional hosted redaction service when the Agent has that option on. Conversation rows, identifiers, flags, and analytics identity stay in place. Repeat calls finish leftover rows and skip text that is already redacted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.AnonymizeUserRequest{
    UserID: "user_id",
}
client.Users.AnonymizeUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — The user's external id or internal id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Benchmarks
<details><summary><code>client.Benchmarks.ListBenchmarkRuns(ID) -> *apgsdkgo.ListBenchmarkRunsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of runs for a benchmark, scoped to the requesting agent. Each run carries nested evaluators, questions, and a flat evaluations array.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ListBenchmarkRunsRequest{
    ID: "id",
}
client.Benchmarks.ListBenchmarkRuns(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The id or key of the benchmark
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `*int` — Results per page (clamped to 100).
    
</dd>
</dl>

<dl>
<dd>

**minTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxTimestamp:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minDuration:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxDuration:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minScore:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxScore:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**passed:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**minResponses:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**maxResponses:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Benchmarks.RunBenchmark(ID, request) -> map[string]any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Executes a benchmark run and returns the aggregated result with nested evaluators, questions, and a flat evaluations array. A run that cannot finish inside one request returns 202 with `completed_at` null and continues in the background. Poll Get a benchmark run until `completed_at` is set.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.BenchmarkRunRequest{
    ID: "id",
}
client.Benchmarks.RunBenchmark(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The id or key of the benchmark
    
</dd>
</dl>

<dl>
<dd>

**content:** `*apgsdkgo.BenchmarkRunRequestContent` — Content to evaluate. Required when `source_id` is supplied.
    
</dd>
</dl>

<dl>
<dd>

**completionID:** `*string` — Completion UUID whose stored response should be evaluated.
    
</dd>
</dl>

<dl>
<dd>

**sourceID:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**numResponses:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**useQuestionVariants:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**reasoningEffort:** `*apgsdkgo.BenchmarkRunRequestReasoningEffort` 
    
</dd>
</dl>

<dl>
<dd>

**verbosity:** `*apgsdkgo.BenchmarkRunRequestVerbosity` 
    
</dd>
</dl>

<dl>
<dd>

**scoreThreshold:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**valueThreshold:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**topP:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**frequencyPenalty:** `*float64` 
    
</dd>
</dl>

<dl>
<dd>

**presencePenalty:** `*float64` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Benchmarks.GetBenchmarkRun(ID, RunID) -> *apgsdkgo.GetBenchmarkRunResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single benchmark run by id or UUID, scoped to the requesting agent, including nested evaluators, questions, and evaluations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetBenchmarkRunRequest{
    ID: "id",
    RunID: "runId",
}
client.Benchmarks.GetBenchmarkRun(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The id or key of the benchmark
    
</dd>
</dl>

<dl>
<dd>

**runID:** `string` — The id or UUID of the run
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agent
<details><summary><code>client.Agent.PauseAgent() -> *apgsdkgo.PauseAgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses the agent globally and fans out pause transition messages to open conversations. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Agent.PauseAgent(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agent.ResumeAgent() -> *apgsdkgo.ResumeAgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes the agent globally and fans out resume transition messages to open conversations. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Agent.ResumeAgent(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Conversations
<details><summary><code>client.Conversations.ListConversations() -> *apgsdkgo.ListConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of conversations for the requesting agent, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ListConversationsRequest{}
client.Conversations.ListConversations(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `*int` — Results per page (clamped to 100).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversations.GetConversation(ID) -> *apgsdkgo.GetConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single conversation by internal UUID or team-scoped external id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetConversationRequest{
    ID: "id",
}
client.Conversations.GetConversation(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The conversation UUID or team-scoped external id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversations.PauseConversation(ID) -> *apgsdkgo.PauseConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses the agent on a conversation identified by internal UUID or team-scoped external id. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.PauseConversationRequest{
    ID: "id",
}
client.Conversations.PauseConversation(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The conversation UUID or team-scoped external id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversations.ResumeConversation(ID) -> *apgsdkgo.ResumeConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes the agent on a conversation identified by internal UUID or team-scoped external id. Requires an API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ResumeConversationRequest{
    ID: "id",
}
client.Conversations.ResumeConversation(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The conversation UUID or team-scoped external id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Channels
<details><summary><code>client.Channels.GetChatwootChannelStatus(ID) -> *apgsdkgo.GetChatwootChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the Chatwoot channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetChatwootChannelStatusRequest{
    ID: "id",
}
client.Channels.GetChatwootChannelStatus(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveChatwootWebhook(ChannelID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Chatwoot Agent Bot webhook events for the channel. Chatwoot owns the messaging inbox (Facebook, website widget, and others). This Agent replies through the Chatwoot API and maps native bot handoff to conversation pause/resume. Requests are verified via the `X-Chatwoot-Signature` HMAC-SHA256 header using the configured webhook secret unless an `api_key` is present and no secret is set. The route acknowledges immediately (Chatwoot times out in about 5 seconds) and processes events asynchronously.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ChatwootWebhookPayload{
    ChannelID: "91",
    ChatwootSignature: apgsdkgo.String(
        "sha256=2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824",
    ),
    ChatwootTimestamp: apgsdkgo.String(
        "1710000000",
    ),
    Event: apgsdkgo.String(
        "message_created",
    ),
    ID: apgsdkgo.Int(
        9001,
    ),
    Content: apgsdkgo.String(
        "Hello from Messenger",
    ),
    MessageType: apgsdkgo.String(
        "incoming",
    ),
    Private: apgsdkgo.Bool(
        false,
    ),
    Account: &apgsdkgo.ChatwootWebhookPayloadAccount{
        ID: apgsdkgo.Int(
            7,
        ),
    },
    Sender: &apgsdkgo.ChatwootWebhookPayloadSender{
        ID: apgsdkgo.Int(
            55,
        ),
        Name: apgsdkgo.String(
            "Pat",
        ),
        Type: apgsdkgo.String(
            "contact",
        ),
    },
    Conversation: &apgsdkgo.ChatwootWebhookPayloadConversation{
        ID: apgsdkgo.Int(
            42,
        ),
        Status: apgsdkgo.String(
            "pending",
        ),
        Account: &apgsdkgo.ChatwootWebhookPayloadConversationAccount{
            ID: apgsdkgo.Int(
                7,
            ),
        },
        Meta: &apgsdkgo.ChatwootConversationMeta{
            AssigneeType: apgsdkgo.String(
                "AgentBot",
            ),
            Sender: &apgsdkgo.ChatwootConversationMetaSender{
                ID: apgsdkgo.Int(
                    55,
                ),
                Name: apgsdkgo.String(
                    "Pat",
                ),
            },
        },
    },
}
client.Channels.ReceiveChatwootWebhook(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**channelID:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**chatwootSignature:** `*string` — `sha256=` plus hex HMAC-SHA256 of `{timestamp}.{rawBody}` keyed with the Agent Bot webhook secret. Required when the webhook URL does not include an api_key, and whenever a webhook secret is configured.
    
</dd>
</dl>

<dl>
<dd>

**chatwootTimestamp:** `*string` — Unix timestamp used in the HMAC payload.
    
</dd>
</dl>

<dl>
<dd>

**event:** `*string` — Chatwoot event name. Incoming visitor messages use `message_created`. Staff takeover and assignment use conversation events such as `conversation_opened`, `conversation_status_changed`, and `conversation_updated`.
    
</dd>
</dl>

<dl>
<dd>

**id:** `*int` — Message id on `message_*` events. Conversation display id on `conversation_*` events.
    
</dd>
</dl>

<dl>
<dd>

**content:** `*string` — Message text. Present on message events. Empty or private notes are ignored.
    
</dd>
</dl>

<dl>
<dd>

**messageType:** `*string` — Incoming visitor messages are `incoming` (or `0`). Staff replies are `outgoing` (or `1`).
    
</dd>
</dl>

<dl>
<dd>

**private:** `*bool` — When true, the Agent ignores the message (Chatwoot private note).
    
</dd>
</dl>

<dl>
<dd>

**account:** `*apgsdkgo.ChatwootWebhookPayloadAccount` 
    
</dd>
</dl>

<dl>
<dd>

**sender:** `*apgsdkgo.ChatwootWebhookPayloadSender` — Present on message events.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `*apgsdkgo.ChatwootWebhookPayloadConversation` — Nested on message events. Conversation events send `id`, `status`, and `meta` at the top level instead.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*string` — Top-level conversation status on conversation events.
    
</dd>
</dl>

<dl>
<dd>

**meta:** `*apgsdkgo.ChatwootConversationMeta` — Top-level conversation meta on conversation events.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.GetManychatChannelStatus(ID) -> *apgsdkgo.GetManychatChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the Manychat channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetManychatChannelStatusRequest{
    ID: "id",
}
client.Channels.GetManychatChannelStatus(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveManychatWebhook(ChannelID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives a Manychat External Request for the channel. Manychat owns the contact on Instagram, Messenger, WhatsApp, or Telegram. This Agent replies with Manychat sendContent. Requests are verified with `X-Manychat-Webhook-Secret` when a webhook secret is configured. Otherwise the webhook URL must include an `api_key`. The route acknowledges immediately and processes the message asynchronously. Empty text is ignored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ManychatWebhookPayload{
    ChannelID: "91",
    ManychatWebhookSecret: apgsdkgo.String(
        "manychat-webhook-secret",
    ),
    SubscriberID: &apgsdkgo.ManychatWebhookPayloadSubscriberID{
        Integer: 123456789,
    },
    LastInputText: apgsdkgo.String(
        "Hello from Manychat",
    ),
}
client.Channels.ReceiveManychatWebhook(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**channelID:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**manychatWebhookSecret:** `*string` — Shared secret from the channel's Webhook Secret field. Required whenever that field is set, including when the URL already has an api_key.
    
</dd>
</dl>

<dl>
<dd>

**subscriberID:** `*apgsdkgo.ManychatWebhookPayloadSubscriberID` — Manychat subscriber id. The Agent stores this as the contact.
    
</dd>
</dl>

<dl>
<dd>

**lastInputText:** `*string` — The contact's latest message. Empty text is ignored.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.GetDiscordChannelStatus(ID) -> *apgsdkgo.GetDiscordChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the Discord channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetDiscordChannelStatusRequest{
    ID: "id",
}
client.Channels.GetDiscordChannelStatus(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveDiscordInteraction(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Discord interaction callbacks for the channel. Requests are verified via Ed25519 signature headers; unsigned or invalid requests are rejected. Payload shape is defined by Discord.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReceiveDiscordInteractionRequest{
    ID: "id",
    SignatureEd25519: "x-signature-ed25519",
    SignatureTimestamp: "x-signature-timestamp",
    Body: map[string]any{
        "key": "value",
    },
}
client.Channels.ReceiveDiscordInteraction(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**signatureEd25519:** `string` — Discord request signature (hex).
    
</dd>
</dl>

<dl>
<dd>

**signatureTimestamp:** `string` — Discord request timestamp.
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` — Discord interaction payload.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.GetLineChannelStatus(ID) -> *apgsdkgo.GetLineChannelStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status of the LINE channel. Used as a lightweight health/verification endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetLineChannelStatusRequest{
    ID: "id",
}
client.Channels.GetLineChannelStatus(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveLineWebhook(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives LINE Messaging API webhook events for the channel. Requests are verified via the `x-line-signature` HMAC-SHA256 (Base64) header using the channel secret unless an `api_key` is present. Payload shape is defined by LINE. The route acknowledges quickly and processes text `message` and `follow` events asynchronously.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReceiveLineWebhookRequest{
    ID: "id",
    Body: map[string]any{
        "key": "value",
    },
}
client.Channels.ReceiveLineWebhook(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**lineSignature:** `*string` — Base64-encoded HMAC-SHA256 of the raw body keyed with the LINE channel secret. Required when the webhook URL does not include an api_key.
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` — LINE webhook payload (`destination` + `events`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.VerifyFacebookWebhook(ID) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Handles the Meta webhook verification handshake, echoing `hub.challenge` when `hub.verify_token` matches the channel's configured token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.VerifyFacebookWebhookRequest{
    ID: "id",
    HubMode: apgsdkgo.VerifyFacebookWebhookRequestHubModeSubscribe,
    HubVerifyToken: "hub.verify_token",
}
client.Channels.VerifyFacebookWebhook(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**hubMode:** `*apgsdkgo.VerifyFacebookWebhookRequestHubMode` 
    
</dd>
</dl>

<dl>
<dd>

**hubVerifyToken:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**hubChallenge:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveFacebookMessage(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Facebook/Messenger (and Instagram-style) message events for the channel. Payload shape is defined by Meta.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReceiveFacebookMessageRequest{
    ID: "id",
    Body: map[string]any{
        "key": "value",
    },
}
client.Channels.ReceiveFacebookMessage(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` — Meta webhook payload.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.GetInstagramPrivacyPolicy(ID) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a static HTML privacy policy page for the Instagram integration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetInstagramPrivacyPolicyRequest{
    ID: "id",
}
client.Channels.GetInstagramPrivacyPolicy(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveTelegramUpdate(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives Telegram bot update events for the channel. Non-message updates are acknowledged and ignored. Payload shape is defined by Telegram.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReceiveTelegramUpdateRequest{
    ID: "id",
    Body: map[string]any{
        "key": "value",
    },
}
client.Channels.ReceiveTelegramUpdate(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` — Telegram update payload.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveTwilioMessage(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives inbound Twilio messages for the channel as form-encoded data. Payload fields are defined by Twilio.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReceiveTwilioMessageRequest{
    ID: "id",
}
client.Channels.ReceiveTwilioMessage(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**from:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**body:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.VerifyWhatsAppWebhook(ID) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Handles the Meta WhatsApp Cloud API webhook verification handshake. Requires an `api_key` query parameter or `x-api-key` header, then echoes `hub.challenge` when `hub.verify_token` matches the channel's configured token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.VerifyWhatsAppWebhookRequest{
    ID: "id",
    HubMode: apgsdkgo.VerifyWhatsAppWebhookRequestHubModeSubscribe,
    HubVerifyToken: "hub.verify_token",
}
client.Channels.VerifyWhatsAppWebhook(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**hubMode:** `*apgsdkgo.VerifyWhatsAppWebhookRequestHubMode` 
    
</dd>
</dl>

<dl>
<dd>

**hubVerifyToken:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**hubChallenge:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.ReceiveWhatsAppMessage(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Receives WhatsApp Cloud API message events for the channel. Payload shape is defined by Meta. An `api_key` query parameter or `x-api-key` header is required. Signature verification via `x-hub-signature-256` is also required when the channel has an App Secret configured.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.ReceiveWhatsAppMessageRequest{
    ID: "id",
    Body: map[string]any{
        "key": "value",
    },
}
client.Channels.ReceiveWhatsAppMessage(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — The channel id
    
</dd>
</dl>

<dl>
<dd>

**hubSignature256:** `*string` — Meta `sha256=<hex>` HMAC of the raw body keyed with the WhatsApp App Secret. Required when the channel has an App Secret configured.
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` — WhatsApp Cloud API webhook payload (`entry` + `changes`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Shares
<details><summary><code>client.Shares.GetSharedMessages(Token) -> *apgsdkgo.GetSharedMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Public, unauthenticated read of the messages behind a share token. The token is the bearer capability and enforces tenant isolation against the host agent. An empty or invalid token yields an empty messages array.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &apgsdkgo.GetSharedMessagesRequest{
    Token: "token",
}
client.Shares.GetSharedMessages(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `string` — The share token
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

