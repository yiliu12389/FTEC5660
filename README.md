Agent
text -> chunking -> embedding-> vector base
                                |
      user query -> embedding ->retrieve -> LLM - > answer

key skills:
1. document quality detection: spotting OCR glitched, missing text, structural inconsistencies
2. advanced chunking: preserving hierarchy and adapting chunking to query type
3. metadata architecture: scheme for classification, temporal tagging, cross-references 

###### Document quality:
high quality (text work perfectly): full hierarchical processing
decent docs( ORC): basic chunking with cleanup
garbage docs(handwrite): simple fixed chunks + manual review 

building a scoring system looking at the text extraction quality 

###### Chunking: 
page level chunk
token level chunk
section level chunk

1. consider page level chunk first , it has a highest average accuracy
2. select 1-2 additional chunking strategies based on content type
3. run a small evaluation on dataset
4. analyse both the quantitative metrics and qualitative response quality 
5. iterate and refine based on results

overlap 20%

###### Embedding：
chunking into embedding vector
query into embedding vector

Vector space -> Milvus
build domain-specific metadata schemas 
together with the chunking embedding to stone in the database.

###### Retrieval:
basic is the semantic search 
hybrid search , dense vector and sparse vector
dense vector using embedding 
sparse retrieval, simple keyword or BM25 matching works better 

then we use reranking model to rerank then based on a unified relevance score and return the most relevant matches.

###### Augmentation:
using a prompt and the search result and user query to send to LLM, then it can dynamically choose tools, incorporate complex reasoning , and adapt their analysis based on the situation.

Prompt should be:
1. role, clear definition of the agent's expertise and responsibilities
2. tool utilization: instruct the agent on which tool to use for specific tasks
3. grounding: emphasize the importance of providing answers based on reliable sources 
4. source citation: provide guidance to citing sources to ensure transparency
5. communication style: specify the desired communication style, what kind of data to return

###### Agent configuration:
In tradition, step by step LLM application, we called it chain, 
workflow dynamic, we called it graph.

MCP: 
model context protocol, it provides a standardized way for language model to interact with external tools and data sources.

Reasoning : 
1. Chain of though
2. Test time scaling
3. Reinforcement learning 

Memory:
short term memory
long term memory
