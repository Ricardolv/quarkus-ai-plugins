# Evaluation Testing: Quality Sensors for AI Responses

Reference: Spring AI 1.1.7
Source: https://docs.spring.io/spring-ai/reference/api/testing.html

## Overview

Testing AI applications requires evaluating generated content to ensure the model has not produced hallucinated or low-quality responses. Spring AI provides two complementary approaches:

| Approach | Description | Use Case |
|---|---|---|
| **Evaluator API** | Programmatic evaluation using `RelevancyEvaluator` and `FactCheckingEvaluator` | Automated test assertions, CI/CD pipelines |
| **LLM-as-a-Judge** | Self-refining evaluation using recursive advisors with dedicated judge models | Production-quality guardrails, self-improving systems |

## Evaluator API

### Core Interface

```java
@FunctionalInterface
public interface Evaluator {
    EvaluationResponse evaluate(EvaluationRequest evaluationRequest);
}
```

### EvaluationRequest

```java
public class EvaluationRequest {

    private final String userText;            // Raw user input
    private final List<Content> dataList;     // Contextual data (e.g., from RAG)
    private final String responseContent;     // AI model's response

    public EvaluationRequest(String userText, List<Content> dataList, String responseContent) { ... }
}
```

### EvaluationResponse

```java
public class EvaluationResponse {

    boolean isPass();   // Whether the evaluation passed
    String getFeedback(); // Evaluation feedback text
    float getScore();    // Numerical score
}
```

## RelevancyEvaluator

Assesses the relevance of AI-generated responses against provided context. Ideal for evaluating RAG flow quality.

### Default Usage

```java
@Test
void evaluateRelevancy() {
    String question = "Where does the adventure of Anacletus and Birba take place?";

    RetrievalAugmentationAdvisor ragAdvisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
            .vectorStore(pgVectorStore)
            .build())
        .build();

    ChatResponse response = ChatClient.builder(chatModel).build()
        .prompt(question)
        .advisors(ragAdvisor)
        .call()
        .chatResponse();

    EvaluationRequest evalRequest = new EvaluationRequest(
        question,
        response.getMetadata().get(RetrievalAugmentationAdvisor.DOCUMENT_CONTEXT),
        response.getResult().getOutput().getText()
    );

    RelevancyEvaluator evaluator = new RelevancyEvaluator(ChatClient.builder(chatModel));
    EvaluationResponse evalResponse = evaluator.evaluate(evalRequest);

    assertThat(evalResponse.isPass()).isTrue();
}
```

### Default Prompt Template

```
Your task is to evaluate if the response for the query
is in line with the context information provided.

You have two options to answer. Either YES or NO.

Answer YES, if the response for the query
is in line with context information otherwise NO.

Query:
{query}

Response:
{response}

Context:
{context}

Answer:
```

### Custom Template

```java
RelevancyEvaluator evaluator = new RelevancyEvaluator(
    ChatClient.builder(chatModel),
    PromptTemplate.builder()
        .template("""
            Query: {query}
            Response: {response}
            Context: {context}
            Is the response relevant? Answer YES or NO.
            """)
        .build()
);
```

The custom template must contain `{query}`, `{response}`, and `{context}` placeholders.

## FactCheckingEvaluator

Detects and reduces hallucinations by verifying if a claim is logically supported by a document. Optimized for use with smaller, efficient models like **Bespoke-Minicheck** via Ollama.

### Usage with Bespoke-Minicheck

```java
@Test
void testFactChecking() {
    OllamaApi ollamaApi = new OllamaApi("http://localhost:11434");

    ChatModel chatModel = new OllamaChatModel(ollamaApi,
        OllamaChatOptions.builder()
            .model("bespoke-minicheck")
            .numPredict(2)
            .temperature(0.0d)
            .build());

    var factCheckingEvaluator = new FactCheckingEvaluator(ChatClient.builder(chatModel));

    String context = "The Earth is the third planet from the Sun and the only astronomical object known to harbor life.";
    String claim = "The Earth is the fourth planet from the Sun.";

    EvaluationRequest evalRequest = new EvaluationRequest(context, Collections.emptyList(), claim);
    EvaluationResponse evalResponse = factCheckingEvaluator.evaluate(evalRequest);

    assertFalse(evalResponse.isPass(), "The claim should not be supported by the context");
}
```

### Default Fact-Checking Prompt

```
Document: {document}
Claim: {claim}
```

**Key insight:** Smaller dedicated models like Bespoke-Minicheck reduce the cost of evaluation compared to flagship models like GPT-4.

## LLM-as-a-Judge Pattern

A powerful technique that uses LLMs themselves to evaluate the quality of AI-generated content. Research shows judge models can align with human judgment up to 85%.

### Why It Works

Evaluation is fundamentally easier than generation. An LLM-as-a-Judge performs a simpler, more focused task (assessing specific properties of existing text) rather than the complex task of creating original content.

### Evaluation Patterns

| Pattern | Description | Use Case |
|---|---|---|
| **Direct Assessment** (Point-wise) | Judge evaluates individual responses with a score (e.g., 1-4) | Self-refinement, quality gates |
| **Pairwise Comparison** | Judge selects the better of two candidate responses | A/B testing, model comparison |

### Evaluation Quality Dimensions

- Relevance to the user's question
- Factual accuracy and faithfulness to sources
- Instruction adherence
- Overall coherence and clarity

### Choosing the Right Judge Model

Dedicated LLM-as-a-Judge models consistently outperform general-purpose models. See the [Judge Arena Leaderboard](https://huggingface.co/spaces/AtlaAI/judge-arena).

## SelfRefineEvaluationAdvisor (Recursive Advisor Implementation)

Spring AI's Recursive Advisors enable self-refining evaluation workflows: generate → evaluate → retry with feedback → repeat until quality threshold is met.

![Self Refine Evaluation Advisor](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/20251031/spring-ai-evaluation-advisor.png)

### Implementation

```java
public final class SelfRefineEvaluationAdvisor implements CallAdvisor {

    private static final PromptTemplate DEFAULT_EVALUATION_PROMPT_TEMPLATE = new PromptTemplate("""
        You will be given a user_question and assistant_answer couple.
        Your task is to provide a 'total rating' scoring how well the assistant_answer
        answers the user concerns expressed in the user_question.

        Give your answer on a scale of 1 to 4, where 1 means that the assistant_answer
        is not helpful at all, and 4 means that the assistant_answer completely and
        helpfully addresses the user_question.

        Provide your feedback as follows:
        {
            "rating": 0,
            "evaluation": "Explanation of the evaluation result.",
            "feedback": "Constructive and specific feedback."
        }

        Question: {question}
        Answer: {answer}

        Evaluation:
        """);

    @JsonClassDescription("The evaluation response")
    public record EvaluationResponse(int rating, String evaluation, String feedback) {}

    private final ChatClient chatClient;
    private final int maxRepeatAttempts;
    private final int successRating;

    // Constructor, builder...

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        ChatClientResponse response;

        for (int attempt = 1; attempt <= maxRepeatAttempts + 1; attempt++) {
            response = chain.copy(this).nextCall(request);
            EvaluationResponse evaluation = this.evaluate(request, response);

            if (evaluation.rating() >= this.successRating) {
                return response;
            }

            if (attempt > maxRepeatAttempts) {
                logger.warn("Max attempts reached. Returning last response.");
                return response;
            }

            request = addEvaluationFeedback(request, evaluation);
        }

        throw new IllegalStateException("Unexpected loop exit");
    }

    private EvaluationResponse evaluate(ChatClientRequest request, ChatClientResponse response) {
        var prompt = DEFAULT_EVALUATION_PROMPT_TEMPLATE.render(Map.of(
            "question", getPromptQuestion(request),
            "answer", getAssistantAnswer(response)));
        return chatClient.prompt(prompt).call().entity(EvaluationResponse.class);
    }

    private ChatClientRequest addEvaluationFeedback(ChatClientRequest original,
            EvaluationResponse eval) {
        Prompt augmented = original.prompt()
            .augmentUserMessage(msg -> msg.mutate().text(String.format("""
                %s
                Previous response evaluation failed with feedback: %s
                Please repeat until evaluation passes!
                """, msg.getText(), eval.feedback())).build());
        return original.mutate().prompt(augmented).build();
    }
}
```

### Integration with ChatClient

```java
@SpringBootApplication
public class EvaluationAdvisorDemoApplication {

    @Bean
    CommandLineRunner commandLineRunner(
            AnthropicChatModel anthropicChatModel,
            OllamaChatModel ollamaChatModel) {
        return args -> {

            ChatClient chatClient = ChatClient.builder(anthropicChatModel)
                .defaultTools(new MyTools())
                .defaultAdvisors(
                    SelfRefineEvaluationAdvisor.builder()
                        .chatClientBuilder(ChatClient.builder(ollamaChatModel)) // Separate judge model
                        .maxRepeatAttempts(15)
                        .successRating(4)
                        .order(0)
                        .build(),
                    new MyLoggingAdvisor(2))
                .build();

            var answer = chatClient
                .prompt("What is current weather in Paris?")
                .call()
                .content();
        };
    }
}
```

### Key Implementation Features

| Feature | Description |
|---|---|
| **Recursive Pattern** | Uses `chain.copy(this).nextCall(request)` for recursive sub-chains |
| **Structured Output** | Evaluation parsed into `EvaluationResponse` record with rating, evaluation, feedback |
| **Separate Judge Model** | Uses a different ChatClient for evaluation to avoid narcissistic bias |
| **Feedback-Driven Retry** | Failed evaluations include specific feedback for the next attempt |
| **Configurable Retry Logic** | `maxRepeatAttempts` with graceful degradation |

### Example Output

```
REQUEST: [{"role":"user","content":"What is current weather in Paris?"}]

>>> Tool Call responseTemp: -255
Evaluation failed on attempt 1, evaluation: The response contains unrealistic
temperature data, feedback: The temperature of -255°C is physically impossible
and indicates a data error.

>>> Tool Call responseTemp: 15
Evaluation passed on attempt 2, evaluation: Excellent response with realistic
weather data

RESPONSE: The current weather in Paris is sunny with a temperature of 15°C.
```

## Best Practices

### Evaluator API

- Use `RelevancyEvaluator` for RAG flow quality validation in integration tests
- Use `FactCheckingEvaluator` with dedicated fact-checking models (Bespoke-Minicheck) for hallucination detection
- Customize evaluation prompt templates to match your domain's quality criteria
- Always set `temperature=0.0` for deterministic evaluation results

### LLM-as-a-Judge

- **Use dedicated judge models** — they consistently outperform general-purpose models
- **Mitigate bias** through separate generation and evaluation models
- **Ensure deterministic results** — set `temperature=0.0` on judge models
- **Engineer prompts** with integer scales and clear criteria
- **Maintain human oversight** for high-stakes decisions
- **Set termination conditions** — always configure retry limits to prevent infinite loops
- **Be careful with inner advisors** that maintain external state across iterations

### Comparison Table

| Aspect | Evaluator API | LLM-as-a-Judge |
|---|---|---|
| Complexity | Simple, stateless | Complex, stateful (recursive) |
| Use Case | Unit/integration tests | Production quality gates |
| Performance | Single pass | Multiple rounds |
| Cost | Low (single evaluation) | Higher (multiple LLM calls) |
| Bias Risk | Low | Higher (need separate judge model) |
| Customization | Custom prompt templates | Custom evaluation criteria + retry logic |

## Related Documentation

- [Recursive Advisors](https://docs.spring.io/spring-ai/reference/api/advisors-recursive.html)
- [Advisors API](https://docs.spring.io/spring-ai/reference/api/advisors.html)
- [Structured Output](https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html)
- [LLM-as-a-Judge Blog Post](https://spring.io/blog/2025/11/10/spring-ai-llm-as-judge)
- [Spring AI Recursive Advisors Blog](https://spring.io/blog/2025/11/04/spring-ai-recursive-advisors)
- [Evaluation Advisor Demo](https://github.com/spring-projects/spring-ai-examples/tree/main/advisors/evaluation-recursive-advisor-demo)
- [Judge Arena Leaderboard](https://huggingface.co/spaces/AtlaAI/judge-arena)
