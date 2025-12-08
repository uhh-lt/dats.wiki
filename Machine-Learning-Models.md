The Discourse Analysis Tool Suite heavily relies on various Machine Learning Models, especially during document pre-processing. Here, we list all models that are currently in use.

## Document Preprocessing

### OCR & PDF Processing
* Docling [https://docling-project.github.io/docling/](https://docling-project.github.io/docling/)

Docling runs on GPU, served by [Docling-serve](https://github.com/docling-project/docling-serve)

### Language Detection
* GlotLID: [https://huggingface.co/cis-lmu/glotlid](https://huggingface.co/cis-lmu/glotlid)

GlotLID runs on CPU, served by Ray

### Named Entity Recognition
* Spacy NER (eng): [en_core_web_trf](https://spacy.io/models/en#en_core_web_trf)
* Spacy NER (de): [de_core_news_lg](https://spacy.io/models/de#de_core_news_lg)
* Spacy NER (it): [it_core_news_lg](https://spacy.io/models/it#it_core_news_lg)

Spacy runs on CPU, served by Ray

### Object Detection
* [DETR model with ResNet-50 backbone by facebook](https://huggingface.co/facebook/detr-resnet-50)

DETR runs on GPU, served by Ray

### Automatic Video & Audio Transcriptions
* Whisper: [Whisper Timestamped](https://github.com/linto-ai/whisper-timestamped)

Whisper runs on GPU, served by Ray

## Large Language Models
[Gemma 3 27B](https://huggingface.co/google/gemma-3-27b-it) is used for:
* Image Captioning during document preprocessing
* LLM Assistant (metadata extraction, document tagging, sentence annotation, span annotation)
* Automatic memo generation
* RAG chat in Perspectives extension
* Perspectives Document Rewriting

Gemma3 runs on GPU, served by vLLM

## Embedding Models

### Similarity Search
* Sentence Encoder: [CLIP-based sentence-transformer](https://huggingface.co/sentence-transformers/clip-ViT-B-32-multilingual-v1)
* Image Encoder: [CLIP](https://huggingface.co/sentence-transformers/clip-ViT-B-32)

CLIP runs on GPU, served by Ray

### Document Embeddings
* Document Encoder (Text): [Snowflake Arctic Embed v2](https://huggingface.co/Snowflake/snowflake-arctic-embed-l-v2.0)

Arctic Embed runs on GPU, served by vLLM

### Instruction-tuned Embedding Models
* Document Encoder (Text): [Multilingual-E5-large-instruct](https://huggingface.co/intfloat/multilingual-e5-large-instruct)
* Image Encoder: [Qwen2](https://huggingface.co/Alibaba-NLP/gme-Qwen2-VL-2B-Instruct)

**Context size**: ??
Instruction-tuned embedding models are run on GPU, served & trained by GPU workers on demand

### Concept over Time Analysis
* Sentence Embeddings (Text): [paraphrase-multilingual-mpnet-base-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-mpnet-base-v2)

**Context size**: The default context size of the model is used. Since only sentences are processed, input texts should not be truncated.

The COTA embedding model runs on GPU, served & trained by GPU workers on demand

## Classification Models

Classification models can be selected and fine-tuned by the user for specific tasks.
Currently, we only support *text* modality.
We offer a selection of the following models:

**Context size**: The default context size of the chosen model is used. Input texts that are too large are chunked during training dataset creation.

### Base Transformer models
Transformer models are fine-tuned on demand to create document tagging and span classification models.
* ModernBERT-base (EN): [answerdotai/ModernBERT-base](https://huggingface.co/answerdotai/ModernBERT-base)
* ModernBERT-large (EN): [answerdotai/ModernBERT-large](https://huggingface.co/answerdotai/ModernBERT-large)
* ModernGBERT_134M (DE): [LSX-UniWue/ModernGBERT_134M](https://huggingface.co/LSX-UniWue/ModernGBERT_134M)
* mdeberta-v3-base (MULTI): [microsoft/mdeberta-v3-base](https://huggingface.co/microsoft/mdeberta-v3-base)

### Embedding models
Embedding models are fine-tuned on demand to create sentence classification models.
* gte-modernbert-base (EN): [Alibaba-NLP/gte-modernbert-base](https://huggingface.co/Alibaba-NLP/gte-modernbert-base)
* multilingual-e5-small (MULTI): [intfloat/multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small)
* multilingual-e5-large (MULTI): [intfloat/multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)
* paraphrase-multilingual-mpnet-base-v2 (MULTI): [sentence-transformers/paraphrase-multilingual-mpnet-base-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-mpnet-base-v2)

All classification models run on GPU, served & trained by GPU workers on demand

## Analysis Models

Analysis models can be run on demand to enrich documents further.

### Coreference Resolution (DE)
* [Maverick-coref-de](https://pypi.org/project/maverick-coref-de/): [fynnos/maverick-mes-de10](https://huggingface.co/fynnos/maverick-mes-de10):

### Quotation Detection (DE)
* [Quotect](https://pypi.org/project/quotect/): [fynnos/quotect-mt5-base](https://huggingface.co/fynnos/quotect-mt5-base): 

All analysis models run on GPU, served by GPU workers on demand.