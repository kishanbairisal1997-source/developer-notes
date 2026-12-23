# The Secret Language of LLMs

## 1. How Do LLMs Process Text?

Computers process information as numbers. Large Language Models (LLMs) also work with numerical representations of text rather than directly processing English words.

For example, when we provide:

```text
Namaste AI is Amazing
```

A tokenizer breaks the text into smaller units and maps each unit to a number called a **token ID**.

A simplified example:

```text
Namaste  -> 78
AI       -> 12
is       -> 37
Amazing  -> 108
```

The LLM receives a sequence of token IDs. During generation, it predicts the next token ID, which is then converted back into text.

> These numbers are illustrative. Actual token IDs depend on the tokenizer and model.

## 2. What Is a Token?

A **token** is a unit of text defined by a tokenizer.

A token can be:
- A complete word
- Part of a word
- A character
- A punctuation mark
- A space or another text element

For example, a sentence might be split like this:

```text
These notes are awesome
```

```text
These | notes | are | awesome
```

The resulting token IDs could look like:

```text
[78, 12, 23, 433]
```

The exact split and IDs depend on the tokenizer.

**Important:** One word does not always equal one token. For example, `awesome` could be represented as one token or split into smaller pieces such as `awe` and `some`.

## 3. What Is a Tokenizer?

A **tokenizer** is the component that converts text into tokens and maps those tokens to token IDs.

Its basic process is:

1. Receive text.
2. Split the text into tokens.
3. Map each token to its token ID.
4. Pass the sequence of IDs to the model.

The model predicts token IDs during generation. The tokenizer maps those IDs back to text.

## 4. Words vs. Characters vs. Tokens

Words, characters, and tokens are different ways of dividing text.

For example:

```text
Namaste AI is Amazing
```

- **Words:** `Namaste`, `AI`, `is`, `Amazing`
- **Characters:** Individual letters and spaces
- **Tokens:** Units selected by the tokenizer; these may be complete words or smaller pieces.

A sentence is not guaranteed to produce the same number of tokens across different tokenizers.

## 5. Vocabulary and Token IDs

Every tokenizer has a **vocabulary**: a collection of tokens it can represent.

Each token in that vocabulary is associated with a token ID.

Simplified example:

| Token | Token ID |
|---|---:|
| The | 10 |
| Is | 11 |
| Java | 12 |
| `.` | 14 |
| `ing` | 15 |

In simple terms:

- **Vocabulary:** The collection of tokens known to a tokenizer.
- **Token ID:** The number assigned to a token.
- **Mapping:** The relationship between a token and its ID.

A tokenizer's vocabulary can contain words, subwords, characters, and other text pieces.

## 6. Why Do Tokenizers Use Subword Tokenization?

A tokenizer does not need to store every possible word as a separate token. It can represent words using reusable pieces.

For example:

```text
untrustable -> un | trust | able
```

Common pieces can be reused in many words. This helps a tokenizer represent uncommon or unfamiliar words without requiring every complete word to have its own vocabulary entry.

However, tokenization is not necessarily based on grammar or meaning.

For example, `undone` might be represented as one token if it exists in the tokenizer's vocabulary. Another tokenizer might split it into `un` and `done`.

**Remember:** One word is not always one token, and a prefix plus a word is not guaranteed to become multiple tokens.

## 7. Common Tokenization Methods

### 7.1 Byte Pair Encoding (BPE)

**Byte Pair Encoding (BPE)** builds a vocabulary by repeatedly merging frequently occurring neighbouring pieces.

A simplified idea:

1. Start with smaller units.
2. Find neighbouring pairs that occur frequently.
3. Merge those pairs into larger units.
4. Repeat until the vocabulary is built.

For example, frequently occurring pieces such as `low` and `new` may become reusable tokens. Pieces can also be reused across related words such as `lower` and `lowest`.

At the byte level, a byte is represented using 8 bits (`0` and `1`). BPE-based tokenization can start from byte-level units and learn frequently occurring combinations.

### 7.2 WordPiece

WordPiece builds useful vocabulary pieces based on how well they represent the training data. It commonly uses a longest-match-first approach when matching pieces within a pre-tokenized word.

Example notation:

```text
-Play
-##ing
```

The exact notation and segmentation depend on the tokenizer.

### 7.3 Unigram

Unigram starts with a larger set of possible pieces and gradually removes less useful ones. This is different from BPE's repeated merging approach.

### Quick Comparison

| Method | Basic idea |
|---|---|
| BPE | Repeatedly merges frequently occurring neighbouring pieces. |
| WordPiece | Selects useful pieces based on a likelihood-based criterion and matches them during tokenization. |
| Unigram | Starts with many possible pieces and removes less useful ones. |

Modern tokenizers commonly use reusable subword units to handle unfamiliar text.

## 8. Tokenizer Vocabulary Sizes

The source material lists these OpenAI tokenizer families and approximate vocabulary sizes:

| Tokenizer | Approximate vocabulary size | Models mentioned in the source |
|---|---:|---|
| `r50k_base` | 50,000 | GPT-3, `text-davinci-001` |
| `p50k_base` | 50,000 | Includes extra code tokens; `text-davinci-002`, `text-davinci-003` |
| `cl100k_base` | 100,000 | GPT-4, GPT-4o mini, GPT-3.5 Turbo |
| `o200k_base` | 200,000 | GPT-4o, o1, o3 series |

These are the associations and approximate sizes given in the source notes. Tokenizer and model support can vary by model version.

The source also notes that Meta Llama uses SentencePiece-BPE frameworks.

## 9. Token Boundaries Are Not Meaning Boundaries

A tokenizer divides text according to its vocabulary and tokenization rules. Token boundaries do not necessarily match word boundaries or meaningful parts of a word.

A familiar English sentence may use fewer tokens than an unusual sequence of random characters.

For example:

```text
This is a simple sentence written in English.
```

Compared with:

```text
Jajfjdfjdslfjlds fdfj dl feds ds fjdsfjdsf dsj
```

The unusual sequence may require more tokens because its text patterns are less familiar to the tokenizer.

## 10. English, Other Languages, and Hinglish

The same idea written in different languages can produce different token sequences and token counts.

For example:

```text
I am learning Artificial Intelligence.
मैं Artificial Intelligence सीख रहा हूँ।
Mai Artificial Intelligence seekh raha hu.
```

Even when the intended meaning is similar, the tokenizer processes the actual text it receives. Different languages, scripts, spellings, and mixed-language text can produce different token IDs and token counts.

The source notes that Hinglish can be more token-expensive than English in some examples. Spellings such as `main`, `mai`, and `maii` may also tokenize differently.

A tokenizer with suitable vocabulary coverage can represent different languages more efficiently.

## 11. Tokenization Fertility

**Tokenization fertility** refers to the average number of tokens produced for each word.

- **Lower fertility:** Fewer tokens are used to represent words.
- **Higher fertility:** More tokens are used to represent words.

Higher fertility can:
- Increase token usage.
- Increase processing cost.
- Use more of the model's context window.

This can be especially noticeable for some languages and writing systems.

## 12. Emojis, Spaces, Case, and Special Characters

Tokenizers also process emojis, punctuation, spaces, and special characters through their vocabulary and tokenization rules.

Small text changes can change tokenization:

```text
hello
Hello
hello!
hello !
```

Similarly, adding or removing spaces, braces, or dashes can change the token sequence and token count.

An emoji that appears as one visual symbol is not guaranteed to be one token.

## 13. Special Tokens and Instructions

LLM inputs can contain special tokens used to structure messages and model interactions.

The source introduces concepts such as:
- Start of a message
- End of a message
- System instructions
- User instructions

A **system instruction** is a set of higher-level rules that guides how an AI should behave.

A **user instruction** is the specific question or task provided by the user.

The way instructions and messages are represented can differ between models and companies.

## 14. Context Window

A **context window** is the amount of tokenized information a model can process within a request or active generation context.

In simple terms, it is the model's short-term working space: the information it can use at one time.

The context window can include:
- System instructions
- User messages
- Conversation content included in the current context
- Documents and other supplied text
- Tool outputs
- The model's generated response

The context window is shared between input and generated output.

### What Happens When the Context Window Is Full?

The model may not be able to include more information in the active context. Practical ways to manage this include:

1. Remove irrelevant information from the prompt.
2. Summarize earlier discussion when appropriate.
3. Split large tasks into smaller parts.
4. Organize separate projects or modules into separate chats.
5. Ask for the specific information needed instead of sending everything.

**Important:** Context is not the same as complete chat history or permanent memory. A model can only use information made available to it in the active context and any memory or retrieval features provided by the product.

## 15. Common Misconceptions

| Misconception | Correct understanding |
|---|---|
| One token equals one word. | A token can be a word, part of a word, character, or other text unit. |
| Every company uses the same tokenizer. | Different models can use different tokenizers. |
| A token ID represents the meaning of a word. | A token ID identifies a vocabulary entry; it is not a direct representation of meaning. |
| One visible emoji equals one token. | An emoji can be represented by one or multiple tokens. |
| A larger vocabulary is always better. | Vocabulary size alone does not determine tokenizer quality. |
| A larger context window means perfect memory. | A context window is limited working context, not perfect or permanent memory. |
| More tokens always produce better results. | More tokens do not automatically improve an answer. |

## 16. Try Tokenization Yourself

Use tokenizer playgrounds to see how text is split and how token counts change.

- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [Tiktokenizer](https://tiktokenizer.vercel.app/)

Try changing:
- The language
- Uppercase and lowercase letters
- Spaces
- Punctuation
- Emojis
- Common and uncommon words
- English and Hinglish spellings

Compare the token boundaries and token counts.

## 17. Key Takeaways

1. LLMs process text using numerical token IDs.
2. A tokenizer splits text into tokens and maps them to IDs.
3. A token is not necessarily a complete word.
4. Each tokenizer has its own vocabulary and tokenization rules.
5. BPE merges frequent neighbouring pieces; WordPiece and Unigram use different approaches.
6. Languages, spaces, punctuation, and emojis can affect tokenization.
7. Token count affects how much text fits into a context window and can affect usage cost.
8. A context window is the model's active working context, not its complete chat history or perfect memory.

---

## Quick Revision

**Token:** A unit of text produced by a tokenizer.

**Tokenizer:** A component that splits text into tokens and maps them to IDs.

**Token ID:** The numerical identifier assigned to a token.

**Vocabulary:** The collection of tokens a tokenizer can represent.

**Subword tokenization:** Representing words using smaller, reusable text pieces.

**BPE:** A method that repeatedly merges frequent neighbouring pieces.

**WordPiece:** A method that selects useful vocabulary pieces and matches them during tokenization.

**Unigram:** A method that starts with many possible pieces and removes less useful ones.

**Tokenization fertility:** The average number of tokens produced per word.

**Context window:** The amount of tokenized information a model can process in its active context.
