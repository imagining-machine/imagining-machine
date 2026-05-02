# Imagining-Machine
A machine that imagines.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Can you imagine it, machine?" \
  | uvx imagining-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install imagining-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
imagining-machine -a multilogue.txt
```
Or:
```bash
imagining-machine multilogue.txt > response.txt
```
Or:
```bash
imagining-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import imagining_machine
```
