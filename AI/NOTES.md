
Q-1 How to download some model using ollama ?
ANS- ollama run gemma3:270m
     ollama run gpt:oss

Q-2 uv sync
ANS- uv sync --python python

Q-3 WHAT IS HUGGING FACE ?
ANS- It's repo for data science. Maybe like github of data science, You can find dataset similar to kaggle, 
     spaces -: Apps built in Gradio

Q-4 TWO LEVELS OF HUGGING FACE API ?
ANS- 1 High level 
          Pipeline -: High level API which to carry out standards tasks very quickly

          E.g
               1-: sentiment analysis
               2-: classifier
               3-: Named entity recognition
               4-: Question Answers

     2-: Low level
          Tokenizer and Models
               Lower level API to provide the most power and control


Q-5 TRAINING VS INFERENCE ?
ANS- Training -: when training the model
     Inference -: Using pre trained model to predict the output

# Revised
Q- WHAT IS DIFFUSION MODEL IN HUGGING FACE ?
ANS- Used for image generation

Q- WHAT IS TEMPERATURE MEANS IN OPENAPI ?
ANS- The temperature in Openai api is the randomness and creativity in the response. It ranges b/w 0 to 2

     Low temperature: 0 to 0.3. More consisten answers
     Medium: 0.7 to 1.0. It's blend 
     High temperature: 1 to 2

Q- WHAT DIIFERENCE YOU NOTICED WHEN USED OPEN SOURCE("openai/whisper-medium.en") VS CLOSED SOURCE("gpt-4o-mini-transcribe") FOR
     AUDIO TRANSCRIPTION ?
ANS- Closed source transcibed correctly even though open source was also good but with closed source , fullstop and no typo which
     were present in open source.

Q- HOW TO KNOW WHICH LLM IS BEST FOR THE TASK ?
ANS- Start with basics
          1-: Parameters
          2-: Context length
          3-: pricing

     Then look at the results
          1-: Benchmarks
          2-: LeaderBoards
          3-: Arenas

     
     The Basics-:
          1-: Open-source or closed
          2-: Chat / Reasoning /Hybrid
          3-: Release date and knowledge cut-off
          4-: Parameters
          5-: Context windows
          6-: Training Tokens
          7-: Inference cost
               -: API charge or Runtime compute
          8-: Training cost
          9-: Build cost
          10-: Time to Market
          11-: Rate limit
          12-: Speed
          13-: Latency
          14-: License


Q- CHINCHILLA SCALING LAW ?
ANS- Number of parameters ~ proportional to number of training tokens

     * If you getting diminishing returns from training with more training data, then this law gives you a rule of thumb for scaling the model.
     * And vice versa: if you upgrade to a model with doubles the numbers of weights, this law suggests you need  twice the
          data

Q- 6 HARD, NEXT-LEVEL BENCHMARKS ?
ANS- Page 14, 15

Q- FIVE LEARDEBOARDS ?
ANS- 1-: Artificial Analysis
          https://artificialanalysis.ai/
          -: The leaderborads
     2-: Vellum
          -: Includes API cost and window context
          https://www.vellum.a
     3-: Scale.com
          -: SEAL Leaderboards
               https://labs.scale.com/leaderboard
     4-: Hugging Face
          -: Open source leaderboards
     5-: Live Bench
          -: Contamination free
          https://livebench.ai/#/

Q- LLM ARENA ?
ANS- https://arena.ai/leaderboard

Q- FIVE STEP STRATEGY TO SLECTING, TRAINING AND APPLYING THE LLM TO A COMMERCIAL PROBLEM ?
ANS- 1-: Understand -: The business problem
     2-: Prepare
     3-: Select
     4-: Customize
     5-: productionize

Q- HOW TO EVALUATE THE PEFORMANCE OF THE GEN AI SOLUTION ?
ANS- 1-: MODEL-CENTRIC OR TECHNICAL METRICS:
          1-: Loss(eg cross-entropy loss, MSE)
          2-: Perplexity
          3-: Accuracy
          4-: Precision, Recall, F1

     2-: Business-cenric or Outcome metric
          1-: KPIs tied to business objectives
          2-: Improvemnets in time, cost or resources
          3-: Customer satisfaction
          4-: Benchmark comparision
          5-: Most tangible impact

* gpt-oss-20B is much powerful open source model from GPT.

Q- INTRODUCING RAG (Retrieval augumented generation) ?
ANS- We've already used techniques to improve prompts
     -: Multi-shot prompoting
     -: Use of tools
     -: Additional context

     We can take this to next level
     -: Build a database of expert information, called knowledge base
     -: Everytime user asks a question, search the knowledge base for the relevant information
     -: Add relevant info to the prompts.

Q- TOKEN VS VECTORS ?
ANS- TOKEN_VS_VECTORS.jpeg

Q- AUTO-ENCODING VS AUTO-REGRESSIIVE ?
ANS- AUTO-ENCODING VS AUTO-REGRESSIIVE1.jpeg
     AUTO-ENCODING VS AUTO-REGRESSIIVE2.jpeg.jpeg

Q- BIG IDEA BEHIND RAG ?
ANS- idea_behind_rag.jpeg

Q- LANGCHAIN ?
ANS- 1-: open source framework launched in oct 2022
     2-: Provides a common framework to interacts with many LLMs
     3-: Langchain v1 rereleased in oct 2025 with significant changes

     Pros & cons
     1-: Simplies the creation of Applications using LLM(eg AI assistance, RAG, summarization) -
          fast time to market
     2-: Significant adoption in enterprises
     3-: As APIs for LLMs have matured, converged and simplified, the need for a unifying
          framework like langchain has decreased - particularly with OpenAI endpoints
     4-: Langchain is more heavyweight abstraction layer then liteLLM and others, and some of 
          it's code is leagcy.

Q- ENCODER/EMBEDDING MODELS ?
ANS- The Encoder model turns text into vector EMbeddings. This is then stored in the vector database like Chroma.

     E.g.
          -: word2vec
          -: BERT
          -: OpenAI 
               text embedding 3 small
               text embedding 3 large
          -: Google
               gemini-embedding-001
          -: Hugging face Sentence Transformers
               all-MiniLM-L6-v2
          
     encoder_vector.jpeg

Q: What does it mean to store a vector in 300 dimensions, and what does it look like?
Ans: A 300-dimensional vector is a list of 300 numbers, for example [0.21, -0.53, 0.08, …, 0.67]. Each number is the vector’s position along one axis. Humans can only picture up to 3 dimensions, so we can’t directly see what 300 dimensions look like. To get around this, we use t-SNE (t-distributed Stochastic Neighbor Embedding). It reduces the 300-dimensional vectors to 2D while keeping similar vectors close together, so we can plot them and see the patterns.

* keep in mind vectors are stored in chroma but the vectors are created by the huggingface mode all-MiniLM-L6-V2


