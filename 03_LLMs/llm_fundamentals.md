An LLM is an AI model trained on massive amounts of text data so that it can understand and generate human-like language.LLM's train on publically available data.
It basically predicts the next token from previous token.
In simple words, itll learn from the feeded data, understands the pattern from the information and responds like a human when we raise a qn to it ,instead of copy pasting it from the source.


## TOKEN:
A token is a small unit of text that an LLM processes.

A token can be:
- A complete word.
- Part of a word.
- A punctuation mark.
- A number or symbol.
For example:
Sentence:

"I love Artificial Intelligence!"

Possible tokenization:
I

 love

 Artificial

 Intelligence

!


Illustrative tokenization. Actual token boundaries depend on the tokenizer.

Important: 1 token does NOT always equal 1 word.

For English, a rough estimate is:
- 1 token ≈ 0.75 words.
- 100 tokens ≈ 75 words.
- 1,000 tokens ≈ 750 words.
This is only an approximation.

## Training Token:

A training token is a token that is used when training an LLM.

Imagine you want to train an LLM.

You collect:
- Books
- Research papers
- Websites
- Articles
- Code
- Other text data
The collected text is converted into tokens.

The model learns patterns by processing these tokens and repeatedly predicting what comes next.

More training tokens can help a model learn more language patterns and information.

# NOTE:More training tokens do NOT automatically mean a better model.

Performance also depends on:
- Data quality.
- Model architecture.
- Number of parameters.
- Training compute.
- Training techniques.
- Data diversity.
A model trained on 100 billion high-quality tokens can outperform one trained on more tokens of poor-quality data.

## Context Window:

A context window is the maximum amount of tokens a model can consider in a single interaction or processing sequence.

Context window = How much information the LLM can keep in its working context at one time.

Think of the context window as the model's working memory for a conversation.

## What happens when it becomes full?
The application may remove older messages, summarize them, or truncate some context to make room.

So the model might no longer have access to some older parts of the conversation.

There are three common possibilities:
1. Older messages get removed (truncation)
Suppose our conversation looks like this:
- Message 1: You asked me to teach Python.
- Message 2: We learned variables.
- Message 3: We learned loops.
- Message 4: We learned functions.
- Message 5: You're now asking about OOP.
If the context window becomes full, the application might remove some older messages to make room.
Before context becomes full
1
Python basics

2
Variables

3
Loops

4
Functions

5
OOP question


After older messages are removed
Lost
Variables

Kept
Loops

Kept
Functions

Kept
OOP question

Illustrative example, not a fixed removal strategy.
Effect: If you later ask me something about the Python basics we discussed, I might not remember exactly what we covered.
2. Older messages get summarized
Instead of deleting everything, the application may summarize older conversations.

For example:

Original conversation:
- You learned Python variables.
- You learned loops.
- You learned functions.
- You solved five coding problems.
Summary:
"User has learned Python basics, including variables, loops and functions, and has solved five beginner problems."

This summary takes fewer tokens than the original conversation.

Effect: I retain the important information, but may lose some exact details.
3. The request gets rejected
Some applications or APIs may reject a request if the input context plus requested output exceeds the allowed token limit.

You might receive an error instead.

This is different from the model automatically forgetting older messages.


## YOU WILL FEED NEW DATA TO LLM THROUGH CONTEXT WINDOW

