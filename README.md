# OpenRealm Studio

A desktop editor for making small 3D and 2D games, and maps for Free Fire's Craftland, on Windows. This page holds only the finished program. The studio also looks here for its own updates.

## Install

1. Download [OpenRealm-Studio-0.2.0-windows.zip](https://raw.githubusercontent.com/approachmedia/openrealm-studio-updates/main/files/OpenRealm-Studio-0.2.0-windows.zip).
2. Unzip the whole file into a folder of your own, such as Documents.
3. Open `OpenRealm-Studio.exe`. The program is not signed, so Windows may warn about an unknown publisher: choose **More info**, then **Run anyway**.

You do this once. After that the studio updates itself, also to a version newer than the file above. Your projects stay as they are.

You need a 64-bit computer with Windows and OpenGL 3.3. OpenRealm Studio is not made by or connected with Garena.

## New in 0.6.0

- Log in with OpenRouter: one button, a yes in your browser, and the assistant works with models that cost nothing. No key to copy. OpenRouter limits how many free requests you can make each day.
- Use the chat you already have: choose "My own chat" as the connection, copy a text into ChatGPT, Claude, Gemini or any other chat, and paste the answer back. No key is needed, and free accounts work too.
- FreeLLMAPI is on the list of connections, with its address filled in. Paste its key and save.
- A pasted answer is checked first, and the studio says what is wrong with it.
- Almost any API key works now: paste it, and the studio usually sees which service it is for. New on the list with their addresses filled in: Groq, DeepSeek, Mistral, xAI, Moonshot, Cerebras, Together AI and Hugging Face.
- A key that several services could have given out is never sent to a guessed one. The studio asks you to choose.
- Google Gemini: the newer keys, which begin with "AQ.", are recognised when you paste them.
- Google Gemini: large answers are no longer cut off early, because its thinking counts towards the limit.
- Google Gemini: a wrong key is now called a wrong key.
