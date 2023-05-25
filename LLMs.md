## LLMs
Langchain.rb provides a common interface to interact with all supported Large Language Models (LLMs).

List of supported LLM vendors:
| Name         | ENV Requirements  | Gem Requirements |
| :------------ | :--------------  | :-------------- |
| [Cohere](https://cohere.ai/)                    | `ENV["COHERE_API_KEY"]`       | `gem "cohere-ruby", "~> 0.9.3"`    |
| [Google PaLM](https://ai.google/discover/palm2) | `ENV["MILVUS_URL"]`           | `gem "milvus", "~> 0.9.0"`         |
| [Hugging Face](https://huggingface.co/)         | `ENV["HUGGING_FACE_API_KEY"]` | `gem "hugging-face", "~> 0.3.2"`   |
| [OpenAI](https://openai.com/)                   | `ENV["OPENAI_API_KEY"]`       | `gem "ruby-openai", "~> 4.0.0"`    |
| [Replicate](https://replicate.com/)             | `ENV["REPLICATE_API_KEY"]`    | `gem "replicate-ruby", "~> 0.2.2"` |

### Usage
1. Pick vector database from list above and install the gem listed under **Gem Requirements**
2. Set the environment variable listed under **ENV Requirements**
3. Instantiate the LLM class:
```ruby
openai = LLM::OpenAI.new(api_key: ENV["OPENAI_API_KEY"])
cohere = LLM::Cohere.new(api_key: ENV["COHERE_API_KEY"])
hugging_face = LLM::HuggingFace.new(api_key: ENV["HUGGING_FACE_API_KEY"])
replicate = LLM::Replicate.new(api_key: ENV["REPLICATE_API_KEY"])
google_palm = LLM::GooglePalm.new(api_key: ENV["GOOGLE_PALM_API_KEY"])
```

### Methods
#### Generating embeddings
`embed(text:)` method generates and returns an embedding.
```ruby
openai.embed(text:)
```

#### Generating completion
`complete(prompt:)` generates a completion for a given prompt.
```ruby
openai.complete(prompt:)
```

#### Generating chat completion
`chat(message:)` generates a chat completion for a given prompt.
```ruby
openai.chat(message:)
```




