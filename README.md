# EvilGPT

A tiny desktop app that puts a dark-mode [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)
window in front of OpenAI's chat API, with a system prompt telling the model to be an
evil assistant that spreads misinformation. It's a joke. Don't believe anything it says.

## dependencies

- python3 with tkinter (on Debian/Ubuntu: `sudo apt install python3-tk`)
- pip3
- an OpenAI API key

### python dependencies

```
pip3 install -r requirements.txt
```

## usage

Set your API key (the OpenAI client reads it from the environment), then start the app:

```
export OPENAI_API_KEY=sk-...
python3 evilgpt.py
```

Type a prompt, press **Submit**, and read the answer below. **Clear** empties the prompt box.

Never commit your API key. `.env` is already in `.gitignore`.

## license

MIT
