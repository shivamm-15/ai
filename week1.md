# Week 1: AI Basics, Prompting and Tools

## Day 1: AI, ML, deep learning, GenAI
`AI ⊃ Machine Learning ⊃ Deep Learning`, and most GenAI sits inside deep learning.

| Term | Meaning | Example |
|---|---|---|
| AI | Software doing tasks that need judgement | Rule-based chess search |
| ML | Learns patterns from data | Spam filter |
| Deep learning | ML with many-layered neural networks | Face unlock |
| GenAI | Creates text, images, audio or code | Chatbots |

Not all AI is ML.

## Day 2: How a chatbot works
- **LLM:** predicts the next token, again and again.
- **Token:** a small chunk of text. In English, 100 tokens ≈ 75 words.
- **Context window:** how much text the model can work with at once.
- **Training:** adjusting a model using examples. **Inference:** using the trained model.
- **Hallucination:** a confident but false answer. Give the source, allow "I don't know", and verify.

Long chats cost more because earlier messages are usually sent again.

## Day 3: Comparing chatbots
Use the same prompt in a new chat for each bot. Score correctness, clarity and instruction following.

## Day 4: Good prompts
**Task + Context + Format**

> Explain loops (task). I'm new to Python (context). Use 3 bullets (format).

To save tokens: cut filler, state the length, send only relevant text, and start a new chat for a new topic.

## Day 5: Google Colab
Runs Python in the browser. `Shift + Enter` runs a cell. Comments start with `#`.

## Day 6: Git and GitHub
- **Repository:** a project's folder
- **Commit:** a saved version with a message
- From Colab: File → Save a copy in GitHub

## Day 7: Revision
Review the week and publish these notes.
