# Does ChatGPT Know, Search, or Guess?

## Understanding Search Engines, Large Language Models, Hallucinations, and Tools

> Teaching notes \| Beginner-friendly \| GitHub Markdown

## Learning objectives

By the end of this lesson, students should be able to: - Explain the
difference between a search engine and a large language model (LLM). -
Describe how Google Search discovers, indexes, and ranks web pages. -
Explain next-token prediction in simple terms. - Distinguish model
training from inference. - Define base models, instruction tuning, and
AI assistants. - Explain hallucinations and why fluent answers can still
be wrong. - Describe how tools, web search, and Retrieval-Augmented
Generation (RAG) improve answers. - Identify why an LLM is not
necessarily self-aware.

------------------------------------------------------------------------

## 1. Is ChatGPT just a better version of Google Search?

No. They can both help answer questions, but they work differently.

-   **A search engine** finds and ranks existing pages or documents.
-   **An LLM** generates a response based on patterns learned during
    training and the information available in the current conversation.
-   **An AI assistant** may combine an LLM with tools such as web
    search, file access, APIs, and code execution.

A useful distinction is:

  -----------------------------------------------------------------------
  Search engine                       LLM
  ----------------------------------- -----------------------------------
  Retrieves existing information      Generates new text

  Returns links and snippets          Produces a conversational response

  Lets users inspect source pages     May cite sources when
                                      retrieval/tools are used

  Ranking determines visibility       Model generation determines the
                                      response
  -----------------------------------------------------------------------

**Important:** Search engines can surface misinformation, and LLMs can
generate misinformation. Neither guarantees truth.

## 2. How a search engine works

A simplified search-engine pipeline has three main stages:

1.  **Crawling:** Automated programs discover pages by following links
    and using submitted sitemaps.
2.  **Indexing:** The search engine analyzes eligible pages and stores
    information about them in a searchable index.
3.  **Ranking and serving:** When a user searches, the engine retrieves
    candidate pages and orders them using many signals.

### What is an index?

Think of the index at the back of a textbook. It helps you find the page
related to a topic without reading the entire book.

A search engine's index is much larger and more complex: it stores
information about discovered web pages so the engine can retrieve
relevant candidates quickly.

### Does Google search the live internet every time?

Usually, no. It primarily searches its existing index. A newly published
page may not appear immediately; discovery, crawling, and indexing can
take time. Some search experiences may also use additional real-time
systems.

### What affects ranking?

Search engines use many systems and signals. These can include
relevance, meaning and context, page quality, usability, freshness when
relevant, links, and location or language context.

Avoid treating common SEO concepts as confirmed direct ranking
factors: - "Domain Authority" is a third-party SEO metric, not Google's
own ranking score. - Page speed and page experience can matter, but they
are not the only or universal deciding factors. - Average time spent on
a page should not be presented as a confirmed direct Google ranking
factor. - Keywords and backlinks matter in context; simply repeating
keywords or collecting links does not guarantee ranking.

### Strengths and limitations of search

**Strengths** - Provides links to original sources. - Shows publishers
and, often, publication dates. - Makes it possible to compare
independent sources. - Lets users inspect evidence and context.

**Limitations** - Ranking does not guarantee accuracy. - Results may be
outdated, incomplete, or manipulated. - Useful information may not
appear at the top. - Users still need to evaluate sources.

## 3. How an LLM generates a response

LLM means **Large Language Model**. It is a neural-network model trained
on large collections of data to learn patterns in language and other
represented information.

At generation time, the model processes the prompt and predicts a likely
next **token**. A token can be a word, part of a word, punctuation mark,
or other text unit. The model then continues token by token until it
completes the response.

Example:

``` text
Prompt: The sun rises in the ...
Likely continuation: east.
```

Another example:

``` text
Roses are ...
Possible continuations: red, beautiful, fragrant, ...
```

The model does not simply choose from a tiny fixed list of words. It
uses a large learned network and the context of the prompt to calculate
a distribution over possible next tokens. Decoding settings influence
how a token is selected.

### Is an LLM just autocomplete?

It is related to autocomplete, but vastly more capable. Training can
teach complex patterns involving: - Grammar and languages - Facts and
associations - Programming concepts - Summarization and explanation -
Mathematical and logical patterns - Styles, formats, and conversation

However, producing a plausible continuation is not the same as verifying
that a claim is true.

## 4. Where does the model's learned knowledge live?

A trained neural network contains numerical values called **parameters**
or **weights**. During training, these values are adjusted so the model
becomes better at its training objectives.

The model does not usually store its training data as a searchable
library of complete web pages. Instead, training changes the network's
parameters so it can reproduce learned patterns. Some information can be
recalled, but recall can be incomplete or inaccurate.

Training data may include a mixture of licensed, publicly available, and
human-created data, depending on the model and its provider. It is
inaccurate to assume every company simply scrapes the entire internet.

## 5. Knowledge cutoff and current information

A model's **knowledge cutoff** is the approximate limit of information
included in its training. The exact cutoff varies by model and may be
described in its documentation.

A model does not automatically update its learned parameters every time
a new event happens. Therefore: - It may not know about recent events
from training alone. - It may provide an outdated answer. - It may still
answer current questions if the assistant has access to tools such as
web search or connected data. - Tool results are information supplied at
response time; they do not necessarily retrain the underlying model.

**Teaching point:** Ask whether an answer comes from training knowledge,
the conversation, or a tool.

## 6. Base model vs instruction-tuned model vs AI assistant

### Base model

A **base model** is a model trained to learn patterns in data, commonly
through next-token prediction. It can continue text, but it is not
necessarily optimized to follow user instructions or behave like a
helpful assistant.

### Instruction-tuned model

An **instruction-tuned model** has received additional training to
respond to instructions and conversational requests. Human feedback and
other alignment methods may further shape its behavior.

### AI assistant

An AI assistant is a complete product or system built around one or more
models. It may include: - An instruction-tuned model - System and
developer instructions - Conversation context and memory features -
Safety policies and filters - Tools such as web search, file retrieval,
APIs, and code execution - User interface and orchestration logic

**Analogy:** The model is an engine; the assistant is the complete
vehicle, including controls, safety systems, and tools. The analogy is
useful, but simplified.

A base model is not necessarily unrestricted or exposed to users. Access
and behavior depend on the provider and deployment.

## 7. Training vs inference

  -----------------------------------------------------------------------
  Training                            Inference
  ----------------------------------- -----------------------------------
  The model learns from data          The trained model is used

  Parameters are adjusted             Parameters are generally fixed
                                      during the request

  Requires training infrastructure    Happens when a prompt is processed
  and resources                       

  Produces or updates a model         Produces a prediction or response
  -----------------------------------------------------------------------

**Simple analogy:** - Training is studying and practicing. - Inference
is using what you learned to solve a new question.

Inference does not automatically mean the model has learned permanently
from the question.

## 8. Hallucinations: when fluent answers are wrong

An **AI hallucination** is generated content that is false, fabricated,
unsupported, or presented with more certainty than the evidence
justifies.

Example: - A user asks about a product's availability in a country. -
The model has no reliable source for the specific reason. - It generates
a plausible explanation anyway.

The answer may sound confident, but confidence and correctness are
different things.

### Why can hallucinations happen?

Common contributing factors include: - Missing or incomplete
information - Ambiguous questions - Outdated learned information - False
assumptions in the prompt - Conflicting or low-quality patterns in
training data - A task that requires calculation, retrieval, or
verification - Generation settings and system design that favor
producing an answer

It is too simple to say hallucinations happen only because the model is
"optimized to answer." Modern assistants can be trained to express
uncertainty or abstain, but this is imperfect.

### How to reduce the risk

1.  Ask for sources when the claim needs evidence.
2.  Use web search or trusted documents for current or specific facts.
3.  Check that cited sources actually support the claim.
4.  Ask the model to separate facts, assumptions, and uncertainty.
5.  Verify important claims independently.
6.  For medical, legal, financial, or safety-critical decisions, use
    qualified professionals and authoritative sources.

A prompt such as "If you cannot verify this, say so" may help, but it
does not guarantee accuracy.

## 9. Confidence is not evidence

Humans can mistake a confident tone for expertise. The same mistake can
happen with AI.

-   A fluent answer is not automatically a correct answer.
-   A confident answer is not proof.
-   A citation is useful only if it is genuine and supports the
    statement.
-   Asking for uncertainty can help reveal limitations, but does not
    independently verify the answer.

**Rule:** Evaluate the evidence, not the tone.

## 10. Tools extend what an assistant can do

A model on its own only has access to the information in its learned
parameters and the context provided to it. A deployed assistant may be
connected to tools, subject to permissions and product design.

Examples: - Web search - Private documents and files - Databases -
Company APIs - Email and calendars - Maps and location services - Code
execution - Weather and other live data

A tool-enabled assistant can retrieve information or perform permitted
actions. It should still interpret tool results carefully.

## 11. Retrieval-Augmented Generation (RAG)

**RAG = Retrieval-Augmented Generation.**

RAG combines retrieval with language generation.

A simplified RAG pipeline:

1.  A user asks a question.
2.  The system searches a knowledge source for relevant passages.
3.  It selects useful retrieved content.
4.  The LLM receives the question plus that content.
5.  The LLM generates an answer grounded in the retrieved material.
6.  The system may provide references to the source documents.

``` text
User question
     |
     v
Retriever ----> Knowledge base / documents
     |                 |
     +<-- relevant passages
     |
     v
LLM + question + retrieved context
     |
     v
Grounded response + source references
```

RAG can make answers more current or specific to a private knowledge
base without retraining the model for every document. It does not
eliminate hallucinations: retrieval can fail, sources can be wrong, and
the model can misinterpret the retrieved content.

## 12. Does a model have self-awareness?

An AI assistant can describe its capabilities, limitations, and some
available context. That does not prove it has subjective experience or
human-like self-awareness.

A response may be influenced by: 1. **Training:** patterns learned
during model development. 2. **Conversation context:** messages and
files provided in the current interaction. 3. **Instructions:** rules
that guide the assistant's behavior. 4. **Tools:** external information
or actions made available at response time.

The assistant may not know its exact internal parameters, training
examples, or all details of its own deployment. It can also make
mistakes when describing itself.

**Key distinction:** Being able to talk about oneself is not the same as
being self-aware.

## 13. Search engine vs LLM vs RAG

  -----------------------------------------------------------------------
  Approach                Main job                Typical output
  ----------------------- ----------------------- -----------------------
  Search engine           Find and rank existing  Links, snippets,
                          sources                 documents

  LLM without retrieval   Generate from learned   Generated response
                          patterns and prompt     
                          context                 

  RAG-enabled assistant   Retrieve relevant       Response grounded in
                          sources, then generate  retrieved content
  -----------------------------------------------------------------------

## 14. Practical checklist: should I trust this answer?

Before relying on an AI answer, ask:

-   Is the question asking for current information?
-   Does the answer provide a source?
-   Does the source really support the claim?
-   Could the question contain a false assumption?
-   Is the answer specific enough to be checked?
-   Is the topic high-stakes?
-   Should I compare it with an official source or expert?

## 15. Quick recap

-   Search engines mainly retrieve and rank indexed information.
-   LLMs generate text using patterns learned during training and the
    current context.
-   LLM generation works token by token.
-   Training and inference are different stages.
-   A base model is not the same thing as a finished AI assistant.
-   Fluent language and confidence do not guarantee truth.
-   Hallucinations are a real limitation.
-   Tools can provide external information and capabilities.
-   RAG combines retrieval with generation, but does not guarantee
    correctness.
-   Talking about itself does not prove that a model is self-aware.

## 16. Questions for students

1.  What is the difference between crawling and indexing?
2.  Why does a search engine usually search an index rather than the
    entire live internet?
3.  What is a token?
4.  Why is an LLM described as a next-token prediction model?
5.  How is inference different from training?
6.  What is the difference between a base model and an AI assistant?
7.  What is an AI hallucination?
8.  Why is confidence not evidence?
9.  What does a tool allow an AI assistant to do?
10. Explain RAG using a simple example.
11. Does a model's ability to describe itself prove self-awareness? Why
    or why not?

## Suggested classroom activity

Ask students the same question in two places: - A search engine - An LLM
without browsing, then an LLM with browsing if available

Have them compare: - Whether the answer is retrieved or generated -
Whether sources are visible - Whether the sources support the answer -
Whether the answer includes uncertainty - What they would verify before
trusting it

## Further reading

-   [Google Search: How Search
    works](https://www.google.com/search/howsearchworks/)
-   [Google Search Central: How Google Search
    works](https://developers.google.com/search/docs/fundamentals/how-search-works)
-   [Toloka: Base LLM vs. instruction-tuned
    LLM](https://toloka.ai/blog/base-llm-vs-instruction-tuned-llm/)
-   [OpenAI: Model behavior and
    documentation](https://platform.openai.com/docs/)
