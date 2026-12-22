# **Evolution of Artificial Intelligence (AI)**

## **1. What is Artificial Intelligence (AI)?**

**Definition:** Artificial Intelligence is the science of making machines perform tasks that normally require human intelligence.

**Examples:**

- Playing chess
- Recommending movies
- Driving a car
- Writing poems
- Generating images and videos

## **2. History of Artificial Intelligence**

| Year / Period    | Development      | Description                                                                              |
| ---------------- | ---------------- | ---------------------------------------------------------------------------------------- |
| **1950**         | Alan Turing      | Introduced the Turing Test to evaluate whether a machine can imitate human conversation. |
| **1956**         | John McCarthy    | Coined the term Artificial Intelligence (AI).                                            |
| **1950s–1980s**  | Rule-Based AI    | Machines followed predefined rules and conditions (if-else statements).                  |
| **1987–1993**    | AI Winter        | A period of reduced funding, interest and research in AI.                                |
| **1990s**        | Machine Learning | Machines started learning patterns from data instead of following only predefined rules. |
| **1997**         | Deep Blue        | IBM's Deep Blue defeated chess champion Garry Kasparov.                                  |
| **2000s**        | Deep Learning    | Neural networks helped machines automatically learn important features from data.        |
| **2012**         | AlexNet          | A major breakthrough in image recognition using deep neural networks.                    |
| **2016**         | AlphaGo          | Google's DeepMind AlphaGo defeated Lee Sedol.                                            |
| **2017**         | Transformers     | The Transformer architecture revolutionized Natural Language Processing (NLP).           |
| **2022**         | ChatGPT          | Generative AI became widely accessible to the public through conversational AI.          |
| **2025 onwards** | Agentic AI       | AI systems increasingly perform tasks autonomously using tools, planning and reasoning.  |

## **3. Rule-Based AI**

**Definition:** Rule-Based AI uses predefined rules and conditions to make decisions.

- Based on hundreds of predefined `if-else` conditions.
- Humans manually define the rules.
- Cannot easily handle situations that are not covered by existing rules.

**Example: Spam Detection**

```
if (email.includes("FREE") || email.includes("LOTTERY")) {
  console.log("Spam Email");
} else {
  console.log("Not Spam");
}
```

**Limitation:** Writing rules for every possible situation is difficult.

## **4. Rise of Machine Learning (ML)**

**Definition:** Machine Learning is a subset of AI that allows machines to learn patterns from data and make predictions without being explicitly programmed for every situation.

**Why was ML necessary?**

- Rule-based systems could not handle every possible condition.
- Writing thousands of rules manually was difficult.
- Machines needed to learn from examples.

**Example: Cat and Dog Recognition**

1. Provide thousands or millions of cat and dog images.
2. Train the machine using these images.
3. The machine learns patterns from the training data.
4. Give a new animal image.
5. The machine predicts whether it is a cat or a dog.

[Home - Image Classification: Cats and Dogs!](https://images.openai.com/static-rsc-4/bOq9k4wXhscgVk4px842oFVLxEQ3xRFEmPaLkCklJtbwfhUoftvmdlI8vZ0hG-zJhmfn3DXbTrWintECq_JowSzwCcCrryEc7xndqkLHqjJM_bDeAc4fUMWuUlhTNucW5y_JgWa7CXXB9-vv0aqHeBDuYGqhePT5To0iesp1SZQ?purpose=inline)

[Built a Flask-based web app for real-time cat vs dog image classification using CNN. | Himanshu Saxena posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/X94pAE5kg-4JRniNCuM_7ECJCmw_Jks5Mvio56Kc-ZS-NNZjfab9LmJiSb8OrKBKICD0FZDM5mohcNivEsbOLfUyBj6AqgWOggeueb13i7MT6SaENSda-59UptVncwvCLRpmYPYpswNHDet-YcrSqkDRb_TCP3erSwywBtHP91k?purpose=inline)

[GitHub - PranavSingh31/Cat-vs-Dog-Classifier: It is a deep learning project that works on the concept of Transfer Learning. Pre-trained model used here is Mobile Net V2 · GitHub](https://images.openai.com/static-rsc-4/sfIrDJLU0o0YHNop-SrrdqnHfWzt3bHeLufv4JVIOliAFuOJq25U2nqdaYzXA_AgxI_TOmPoAahyhb14ykRbT-8a5J42YtdVrbgOev97YyxbBq4S0L7K4lMx3_tyYO9iDV-rjPGoUOR1AJeZt55lkA3Z5yQgFo378ldzpR39xPM?purpose=inline)

9

**Key Point:** Machines started learning patterns from data.

## **5. Deep Learning (Neural Networks)**

**Definition:** Deep Learning is a subset of Machine Learning that uses multi-layered neural networks to learn important features and patterns automatically from data.

**Main Question:** Can computers learn features themselves without humans explicitly identifying them?

For example:

- Humans identify an eye, nose and ears.
- Deep Learning can automatically learn these features from images.

[Was ist Backpropagation? | IBM](https://images.openai.com/static-rsc-4/EVAcL4MM10K_lI5ZTQuKR41NjfFilhZ_HDgDIwfgC4Br3Hf17i_4JuD1Ln6Cm2LywyzsV1QKxCzpT-Id11Hjue1_ashVBbREVxMKiQm0v632_lue4eWYswawEkLERBc0aUfCkdw8gcqLKlYDcDltdJ5iOkca8dBhwr3lC4ryPWY?purpose=inline)

[ibm.com](https://www.ibm.com/de-de/think/topics/backpropagation?utm_source=chatgpt.com)

**Applications:**

1. Image Recognition
2. Speech Recognition
3. Language Translation
4. Face Recognition
5. Computer Vision

**Why did Deep Learning become successful?**

- GPU revolution
- Availability of large datasets
- Growth of the Internet
- Improved neural network algorithms
- Increased computational power

## **6. Machine Learning vs Deep Learning**

| Aspect              | Machine Learning                                               | Deep Learning                                    |
| ------------------- | -------------------------------------------------------------- | ------------------------------------------------ |
| Data Volume         | Hundreds or thousands of data points                           | Millions of data points                          |
| Computational Cost  | Less computational power; CPU is often sufficient              | High computational power; GPU is often necessary |
| Training Time       | Takes less time to train                                       | Takes more time to train                         |
| Feature Engineering | Features are identified explicitly by humans                   | Automatically learns important features          |
| Interpretability    | Easier to interpret                                            | More difficult to interpret                      |
| Applications        | Customer segmentation, recommendation systems, fraud detection | NLP, Computer Vision                             |

**Remember:**

- Machine Learning = Manual Feature Engineering.
- Deep Learning = Automatic Feature Learning.

## **7. Computer Vision Revolution**

**Definition:** Computer Vision is a field of AI that enables machines to understand and interpret images and videos.

**Important Development: ImageNet (2012)**

- ImageNet contains more than 14 million images.
- Alex Krizhevsky and his team developed AlexNet.
- AlexNet was a deep neural network.
- It achieved a major breakthrough in image recognition.

**Applications:**

- Face Unlock
- Self-Driving Cars
- X-ray Recognition
- Product Recognition in Shopping Apps

[Zdjęcia Google oznaczają osoby na zdjęciach, nawet jeśli nie widać ich twarzy](https://images.openai.com/static-rsc-4/gAvUVqCnQHUhXPrCNFqhjfp2Sqt5R9FLmQqZjTidlexK7IQwjNmqmo2tYdQqX8UiReV6_KTLmV7fw9KhX0kFOCuuEe66oIrtiPKPwRfJvFj57wfPxkkcYf-MxO-rsPZhV4jrWKtgFBhzublBZG3B_kv6pVzZB5fEXYVvqcAThOw?purpose=inline)

[特斯拉图像识别原理阐述 - 设计与开发 - AI汽车网](https://images.openai.com/static-rsc-4/yM73IrHYN-qHr9CrFsDjMWSh3EIUaNUgRAAo4P5axYEaOEViKIBTSMbBkPmyH7rRCJDlHv_U1yAF_opKiq7kvh-Ywmkq02DUVNxjtUX0PO5BtpwN2A7ze_bLNcXRFgOusXpQysGnayvZxJxrxUsTOJAUuUQr7OZzeYelr_13neY?purpose=inline)

[Rayscape | Radiology AI](https://images.openai.com/static-rsc-4/PpOjhToohH-w8SF_-MXE1NhVI4NhMxJ3fAB3xT9GHD1HcS6REHF3B72GsZwtfcizMJ9KOtA8wwR3wUP3w67hz66bm5l0SxeobaNao9I5OxyLu5PrMNCceM2kF0-iSbyN5Na_9bAp_zefqmUk465EmQwK8ll94HYdxt6Q7ByxTzg?purpose=inline)

11

**Key Point:** Machines could actually see and understand images.

## **8. Natural Language Processing (NLP)**

**Definition:** Natural Language Processing is a branch of AI that enables machines to understand, interpret and process human language.

**Why is NLP difficult?**

Human language can have multiple meanings depending on context.

**Example 1:**

"I saw a man with a telescope."

This sentence has two possible meanings:

1. I saw a man who had a telescope.
2. I used a telescope to see a man.

**Example 2:**

- River Bank
- Bank of India

The word "Bank" has different meanings depending on context.

**Important NLP Techniques:**

| Technique    | Meaning                                                                 |
| ------------ | ----------------------------------------------------------------------- |
| Bag of Words | Represents text using word frequencies.                                 |
| N-grams      | Represents sequences of words.                                          |
| RNN          | Recurrent Neural Network; processes sequential data.                    |
| LSTM         | Long Short-Term Memory; helps retain information over longer sequences. |

**Key Point:** Context changes meaning, and understanding context is important for NLP.

## **9. Transformers (2017)**

**Definition:** Transformers are a neural network architecture that uses attention mechanisms to understand relationships between words and their context.

**Important Research Paper:**

*Attention Is All You Need* (2017), published by Google researchers.

**Why did Transformers change AI?**

- Better understanding of context.
- Captures relationships between words.
- Processes sequences efficiently using parallel computation.
- Became the foundation for modern LLMs.

**Example:**

"The lion did not cross the river because it cannot swim."

Here, the word "it" refers to the lion.

Transformers use attention mechanisms to understand such relationships.

**Key Point:** Transformers made modern Large Language Models possible.

## **10. Large Language Models (LLMs)**

**Definition:** A Large Language Model (LLM) is an AI model trained on massive amounts of text data to understand and generate human-like language.

**Examples:**

- ChatGPT
- Gemini
- Claude
- DeepSeek
- Grok

**Two major requirements for training LLMs:**

1. Large datasets
2. High computational power (GPUs)

**Key Point:** LLMs are largely based on Transformer architecture.

## **11. Generative AI (Gen AI)**

**Definition:** Generative AI is a type of AI that creates new content such as text, images, audio, videos and code.

| Traditional AI     | Generative AI              |
| ------------------ | -------------------------- |
| Classification     | Generates new content      |
| Prediction         | Generates text             |
| Recommendation     | Generates images           |
| Detects patterns   | Generates audio and videos |
| Identifies objects | Generates code             |

**Examples of Generative AI:**

- Writing articles and poems.
- Generating images.
- Creating videos.
- Generating audio.
- Writing application code.
- Generating documents.

**Multimodal AI:** AI models that can work with multiple types of data, such as text, images, audio and video.

## **12. The ChatGPT Moment (November 2022)**

ChatGPT made conversational AI widely accessible to the public.

**Important Concepts:**

| Concept           | Meaning                                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| Conversational AI | Allows users to communicate with AI using natural language.                                     |
| RLHF              | Reinforcement Learning from Human Feedback; helps align model responses with human preferences. |
| Memory            | Helps AI retain relevant information and context across interactions.                           |

**Impact:**

- Made AI accessible to millions of people.
- Changed how people interact with computers.
- Accelerated the adoption of Generative AI.
- Increased competition among AI companies.

## **13. Agentic AI (2025 onwards)**

**Definition:** Agentic AI refers to AI systems that can plan, make decisions, use tools and perform tasks autonomously to achieve a goal.

**What can Agentic AI do?**

1. Understand instructions.
2. Think and plan.
3. Search the web.
4. Call APIs.
5. Write code.
6. Debug code.
7. Run tests.
8. Complete tasks using tools.

**Example:**

User: Build a React Native login screen.

An AI agent can:

- Understand the requirements.
- Plan the implementation.
- Create components.
- Write code.
- Identify and fix errors.
- Run tests.

[The Rise of Agentic AI: How Agents Are Driving Autonomous Workflows | by Abhishek Kumar Gupta | Medium | Tech with Abhishek](https://images.openai.com/static-rsc-4/DIFhVj9A8Vp1x8gWC5OXFnsNsGP7eIIzNqTsYVoT2z9P1C-mXxO-gq0-6gI39pZUuc28gWgXlSF1t2J4wGeXjttIWDvXnOI0l4NZ33i7FTO9vW4Y75q4ggmD7DRGwDY_qA-vB6-66_94wo7pEzCSk7rOOwtVgNK_tzj68dc363Y?purpose=inline)

[medium.com](https://medium.com/tech-with-abhishek/the-rise-of-agentic-ai-how-agents-are-driving-autonomous-workflows-ed11a9419b1e?utm_source=chatgpt.com)

**Key Point:** Traditional AI mainly predicts or generates responses, whereas Agentic AI can use tools and take actions to complete tasks.

## **14. Complete Evolution of AI – Quick Revision**

## **AI Evolution Timeline**

1. **1950 – Alan Turing**

   Turing Test: Can machines think?
2. **1956 – John McCarthy**

   Artificial Intelligence term introduced.
3. **1950s–1980s – Rule-Based AI**

   Machines followed predefined rules.
4. **1990s – Machine Learning**

   Machines learned patterns from data.
5. **1997 – Deep Blue**

   Defeated Garry Kasparov.
6. **2000s – Deep Learning**

   Neural networks learned features automatically.
7. **2012 – AlexNet**

   Major image recognition breakthrough.
8. **2016 – AlphaGo**

   Defeated Lee Sedol.
9. **2017 – Transformers**

   Attention Is All You Need.
10. **2022 – ChatGPT**

    Generative conversational AI became mainstream.
11. **2025 onwards – Agentic AI**

    AI systems plan, use tools and perform tasks.

## **15. Important Definitions for Interviews**

| Term            | One-Line Definition                                                 |
| --------------- | ------------------------------------------------------------------- |
| AI              | Machines performing tasks that normally require human intelligence. |
| ML              | Machines learning patterns from data.                               |
| DL              | ML using multi-layered neural networks.                             |
| Computer Vision | Enables machines to understand images and videos.                   |
| NLP             | Enables machines to understand human language.                      |
| Transformer     | Neural network architecture based on attention mechanisms.          |
| LLM             | A large AI model trained on massive text datasets.                  |
| Generative AI   | AI that generates new content.                                      |
| Agentic AI      | AI that plans, uses tools and performs tasks autonomously.          |

**Overall learning flow:**

**Artificial Intelligence (AI)**

**Machine Learning (ML)**

**Deep Learning (DL)**

**Transformers**

**Large Language Models (LLMs)**

**Generative AI & Agentic AI**

*These notes follow your provided material, organized for easy revision and interview preparation.*
