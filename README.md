# colQWEN3 RAG POC

## How to launch vLLM

````shell
git clone https://github.com/craftsangjae/vllm
cd vllm/

uv venv --python 3.12 --seed
source .venv/bin/activate

uv pip install -r requirements/build.txt
VLLM_USE_PRECOMPILED=1 uv pip install -U -e . --torch-backend=cu128

vllm serve TomoroAI/tomoro-ai-colqwen3-embed-8b-awq --max-model-len 20000 --dtype float16 --gpu-memory-utilization 0.9
````
