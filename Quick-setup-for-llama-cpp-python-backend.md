The llama-cpp-python project itself has [installation notes on its PyPI page](https://pypi.org/project/llama-cpp-python/).

Windows: ["how to run llama.cpp on windows"](https://github.com/mpwang/llama-cpp-windows-guide)

[An M1/M2 Mac llama.cpp install recipe I found](https://til.simonwillison.net/llms/llama-7b-m2). After this you should be able to easily install llama-cpp-python as a Python package. Reports that this recipe also works with WSL2 on Windows.

# My quick Linux recipe

```shell
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
mkdir build
cd build
cmake .. -DLLAMA_CUBLAS=ON
cmake --build . --config Release
cd ..
`python3 -m pip install -r requirements.txt`
```

Next pip install [llama-cpp-python](https://pypi.org/project/llama-cpp-python/), and you can run it e.e. like so:

```shell
# Replace with whatever GGML module you've downloaded
python3 -m llama_cpp.server --model /path/to/TheBloke_open-llama-7b-open-instruct-GGML/open-llama-7B-open-instruct.ggmlv3.q4_K_M.bin
```
