# ChatGPT Quick Chat

A floating ChatGPT window for macOS. Press <kbd>⌥ Option</kbd> + <kbd>Space</kbd> to open it on the display under your pointer.

<p align="center">
  <img src="docs/images/compact.png" width="520" alt="A compact prompt asking how to take a screenshot of a single window on a Mac.">
</p>

Type a question or paste a screenshot. The window expands when you send the message. Pin the reply above your other windows to keep it in view, or press <kbd>⌥ Space</kbd> again to hide it.

<p align="center">
  <img src="docs/images/expanded.png" width="360" alt="The expanded conversation with keyboard shortcuts for taking a screenshot and a field for follow-up questions.">
</p>

Quick Chat runs [chatgpt.com](https://chatgpt.com/) in a WebKit panel. Sign in with your ChatGPT account. Messages, attachments and replies go through the website. No API key is required.

## Build and run

Requires macOS 14 or later and Xcode. The build produces a universal app for Apple silicon and Intel Macs.

```sh
git clone https://github.com/mzssbqd/chatgpt-quick-chat.git
cd chatgpt-quick-chat
bash scripts/build.sh
open build/chatgpt-quick-chat.app
```

The app starts in the menu bar. Choose **显示完整页面** (Show Full Page) to sign in. The menu labels are in Simplified Chinese.

## Resuming a conversation

Quick Chat keeps the conversation open for 30 minutes after you hide the window. If a reply is still coming in, the timer restarts with each update. After the interval expires, the next press of <kbd>⌥ Space</kbd> starts a new chat.

Use **会话重置时间** (Reset Interval) to choose 5, 15, 30 or 60 minutes, start fresh every time, or turn off automatic resets. If another app uses the shortcut, **打开对话** (Open Chat) is available from the menu bar.

## Source

[main.swift](Sources/ChatPanel/main.swift) starts the app. [Launcher.swift](Sources/ChatPanel/Launcher.swift) owns the menu and global shortcut. [Conversation.swift](Sources/ChatPanel/Conversation.swift) manages the window and reset timer. The [web adapter and CSS](Sources/ChatPanel/Web/) handle the compact layout.

[Build scripts](scripts/) · [MIT license](LICENSE)
