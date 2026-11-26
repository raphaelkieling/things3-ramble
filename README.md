# Things 3 Ramble

A macOS menu bar app that turns speech into tasks, previews them, and sends them to Things 3.


<div align="center">
  <img width="512" height="252" alt="image" src="https://github.com/user-attachments/assets/0562e036-1fd2-4234-9878-19fd80b30043" />
</div>


## Build and run

Runs on macOS 14 or later. Building requires the macOS 26 SDK or later.

```sh
./build.sh && open "dist/Things 3 Ramble.app"
```

Open **Ajustes…** (Settings) from the Ramble menu and save your OpenAI API key and Things 3 URL token. In Things, find the token under **Settings → General → Enable Things URLs → Manage**.

Press **⌘⇧.** and grant microphone access on your first capture. Say your tasks, review the preview, then press **Enter** to send or **Esc** to cancel.

In **Settings → Transcription**, choose Apple to transcribe on a supported Mac or GPT to stream audio to OpenAI. The first Apple capture in each language may download the speech model. **Show live transcript** controls whether the dictation appears between the task cards and the waveform. Both options use GPT-6.1 Sol in Ultrafast mode to extract tasks from the text.

## Test

```sh
./test.sh          # Automated tests
./build.sh --demo  # Demo with sample data, no credentials or microphone needed
```
