# AGI-Notes
This is a README for recoding the knowledge during ***Artificial General Intelligence*** learning.

## Ollama
**LLM** deployment toolkit
Ollama => good at local test and integration
install Ollama
```
curl -fsSL https://ollama.com/install.sh | sh
```
download the model
```
ollama pull MODEL_NAME
```
Run the pulled model
```
ollama run MODEL_NAME
```
`MODEL_NAME` depends on which model you want to use, it's quite convenient

Vllm => good at deploy and multi-threaded processing
Open the openai entrypoint api 
```
python -m vllm.entrypoints.openai.api_server --model YOUR_DOWNLOAD_MODEL_PATH --served-model-name YOUR_MODEL_NAME --host 127.0.0.1 --port 8000 --api-key sk-local-strong --max-model-len 8192 --gpu-memory-utilization 0.9
```
Use `curl` to access the api 
```
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "YOUR_MODEL_NAME",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "你好，请简单介绍一下你自己。"}
    ]
  }'
```