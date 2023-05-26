Langchain.rb provides various classes to load, process and chunk data before sending it off to a vector database.

# Processors
| Format | Class             |       Gem Requirements       |
| :------ | :----------------- | :-------------------------- |
| docx   | Langchain::Processors::Docx  | `gem "docx", "~> 0.8.0"`     |
| html   | Langchain::Processors::HTML  | `gem "nokogiri", "~> 1.13"`  |
| JSON   | Langchain::Processors::JSON  |                              |
| JSONL  | Langchain::Processors::JSONL |                              |
| pdf    | Langchain::Processors::PDF   | `gem "pdf-reader", "~> 1.4"` |
| text   | Langchain::Processors::Text  |                              |

# Chunking Data
WIP