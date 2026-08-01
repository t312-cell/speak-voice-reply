# Repository instructions

## Voice reply preference

- When the user explicitly asks for a voice response, use `speak.ps1` to play a concise Traditional Chinese reply.
- When a task is complete, play a short completion notification with Speak when this preference is active.
- Keep the written response concise and include the important result, path, URL, or validation status.
- Use the default `zh-TW-YunJheNeural` voice unless the user explicitly requests another voice.
- Do not store generated audio or credentials in the repository.
