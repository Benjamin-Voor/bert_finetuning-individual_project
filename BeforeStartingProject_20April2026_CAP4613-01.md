The following is a announcement from my instructor, Dr. Paniz Abedin (distributed via Canvas LMS):

> Read the following before starting the project:
>
>You are welcome to fine-tune **any language model from Hugging Face**. For a full fine-tuning project, you should stay around **100M to 500M parameters**. If they want to work with **larger models**, then I would strongly encourage **LoRA / PEFT fine-tuning instead of full fine-tuning**. Hugging Face’s PEFT guidance explains that LoRA trains only small adapter weights, which makes training much more memory efficient, and QLoRA is the standard way to adapt quantized larger models by freezing the base model and training adapters on top. In practice, this means you may be able to experiment with models in roughly the **1B to 3B parameter range** on Colab if you use LoRA carefully, but for a class project I would still steer most of them toward something smaller and simpler so they spend time learning rather than fighting memory errors.
>
> Good choices are things like **DistilBERT, BERT-base, RoBERTa-base, DistilGPT-2, or T5-small/base**, depending on the task. That gives you a real fine-tuning experience without making the project too frustrating.
