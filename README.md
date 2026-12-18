# ChatGPT Quick Chat

Press <kbd>⌥ Option</kbd> + <kbd>Space</kbd> to ask ChatGPT a question from anywhere on your Mac. Send it, read the reply, then press the same shortcut to get back to work.

<p align="center">
  <img src="docs/images/compact.png" width="520" alt="The floating input bar with a question in Chinese asking how to take a screenshot of one window on a Mac.">
</p>

Quick Chat opens on the screen under your pointer. Type a question or paste a screenshot. When you send it, the bar expands into a conversation, with room for a follow-up.

<p align="center">
  <img src="docs/images/expanded.png" width="390" alt="The same conversation expanded to show the reply, formatted keyboard shortcuts and a follow-up field.">
</p>

The app loads [chatgpt.com](https://chatgpt.com/) in a native macOS panel using WebKit. You sign in with your ChatGPT account. The website handles uploads, messages and replies. No API key is needed.

## Build and open

You'll need **macOS 14 or later** and **Xcode**. The build script creates a universal app for Apple silicon and Intel Macs.

```sh
git clone https://github.com/mzssbqd/chatgpt-quick-chat.git
cd chatgpt-quick-chat
bash scripts/build.sh
open build/chatgpt-quick-chat.app
```

On first launch, click the Quick Chat icon in the menu bar and choose **显示完整页面** (Show Full Page) to sign in. The app menus are in Simplified Chinese. The Dock icon is hidden by default.

## Pick up where you left off

- **Keep a reply in view.** Click the pin in the expanded window to keep it above other apps while you work.
- **Hide the window.** Press <kbd>⌥ Space</kbd> or <kbd>⌘ W</kbd>. By default, you can reopen the same conversation for 30 minutes. A reply that continues to arrive while the window is hidden restarts that timer.
- **Start fresh.** In the menu bar, choose **会话重置时间** (Reset Interval). Pick a time limit, **每次打开** (Every Time) or **从不** (Never).

If another app has claimed the shortcut, choose **打开对话** (Open Chat) from the menu bar. If the compact bar stops working after a website update, **显示完整页面** opens the full site.

## Source

[main.swift](Sources/ChatPanel/main.swift) starts the app. [Launcher.swift](Sources/ChatPanel/Launcher.swift) registers the shortcut and builds the menu. [Conversation.swift](Sources/ChatPanel/Conversation.swift) manages the web view, window size and reset timer. The [web adapter and styles](Sources/ChatPanel/Web/) fit the composer into the compact panel.

[Build scripts](scripts/) · [MIT license](LICENSE)
