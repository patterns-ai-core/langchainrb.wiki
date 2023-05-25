## Vector Databases

Langchain.rb provides a common interface to interact with all supported vector databases.

List of supported vector databases:
| Name         | ENV Requirements  | Gem Requirements |
| :------------ | :--------------  | :-------------- |
| [Chroma](https://trychroma.com/) | `ENV["CHROMA_URL"]` | `gem "chroma-db", "~> 0.3.0"` |
| [Milvus](https://milvus.io/)     | `ENV["MILVUS_URL"]` | `gem "milvus", "~> 0.9.0"`        |
| [Pinecone](https://www.pinecone.io/) | `ENV["PINECONE_API_KEY"]`, `ENV["PINECONE_ENVIRONMENT"]` | `gem "pinecone", "~> 0.1.6"` |
| [Qdrant](https://qdrant.tech/)   | `ENV["QDRANT_URL"]`, `ENV["QDRANT_API_KEY"]` | `gem "qdrant-ruby", "~> 0.9.0"`
| [Weaviate](https://weaviate.io/) | `ENV["WEAVIATE_URL"]`, ENV["WEAVIATE_API_KEY"] | `gem "weaviate-ruby", "~> 0.8.0"`

### Usage

1. Pick vector database from list above and install the gem listed under **Gem Requirements**
2. Set the environment variable(s) listed under **ENV Requirements**
3. Instantiate the vector database class:
```ruby
weaviate = Vectorsearch::Weaviate.new(
  url:         ENV["WEAVIATE_URL"],
  api_key:     ENV["WEAVIATE_API_KEY"],
  llm:         :openai,              # or :cohere, :hugging_face, :google_palm, or :replicate
  llm_api_key: ENV["OPENAI_API_KEY"] # API key for the selected LLM
)

# You can instantiate other supported vector databases the same way:
milvus   = Vectorsearch::Milvus.new(...)
qdrant   = Vectorsearch::Qdrant.new(...)
pinecone = Vectorsearch::Pinecone.new(...)
chrome   = Vectorsearch::Chroma.new(...)
```
### Methods

#### Schema Creation
`create_default_schema()` creates default schema in your vector database.
```ruby
weaviate.create_default_schema
```
(We plan on offering customizable schema creation shortly)

#### Adding Data
You can add data with:
1. `add_data(path:, paths:)` to add any kind of data type or
```ruby
my_pdf = Langchain.root.join("path/to/my.pdf")
my_text = Langchain.root.join("path/to/my.txt")
my_docx = Langchain.root.join("path/to/my.docx")
my_csv = Langchain.root.join("path/to/my.csv")

weaviate.add_data(paths: [my_pdf, my_text, my_docx, my_csv])
```

2. `add_texts(texts:)` to only add textual data
```ruby
client.add_texts(
  texts: [
    "Lorem Ipsum is simply dummy text of the printing and typesetting industry.",
    "Lorem Ipsum has been the industry's standard dummy text ever since the 1500s"
  ]
)
```

#### Retrieving Data
`similarity_search_by_vector(embedding:, k:)` searches the vector database for the closest `k` number of embeddings.
```ruby
client.similarity_search_by_vector(
  embedding:,
  k: # number of results to be retrieved
)
```

`client.similarity_search(query:, k:)` generates an embedding for the query and searches the vector database for the closest `k` number of embeddings.
```ruby
client.similarity_search_by_vector(
  embedding:,
  k: # number of results to be retrieved
)
```

`ask(question:)` generates an embedding for the passed-in question, search the vector database for closest embeddings and then passes these as context to the LLM to generate an answer to the question.
```ruby
client.ask(
  question:
)
```

