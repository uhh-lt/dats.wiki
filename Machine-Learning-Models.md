The Discourse Analysis Tool Suite makes heavy use of various Machine Learning Models, especially during the import and pre-processing of documents. Here, we list all models that are currently in use.

### Named Entity Recognition
* Spacy NER (eng): [en_core_web_trf](https://spacy.io/models/en#en_core_web_trf)
* Spacy NER (de): [de_core_news_lg](https://spacy.io/models/de#de_core_news_lg)
* Spacy NER (it): [it_core_news_lg](https://spacy.io/models/it#it_core_news_lg)

### Object Detection
* [DETR model with ResNet-50 backbone by facebook](https://huggingface.co/facebook/detr-resnet-50)

### Image Caption Generation
* [Vision Transformer + GPT-2 for Image Captioning by nlpconnect](https://huggingface.co/nlpconnect/vit-gpt2-image-captioning)

### Multi-modal Similarity Search
* Text Encoder: [CLIP-based sentence-transformer](https://huggingface.co/sentence-transformers/clip-ViT-B-32-multilingual-v1)
* Image Encoder: [CLIP](https://huggingface.co/sentence-transformers/clip-ViT-B-32)#

### Automatic Video & Audio Transcriptions
* Whisper: [Whisper Timestamped](https://github.com/linto-ai/whisper-timestamped)

### Largue Language Models
* Gemini