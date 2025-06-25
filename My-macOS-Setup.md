# My macOS Setup
A guide on what app's I use in case I ever need to set my Mac up from scratch again

## Everyday tools
- [Notion Calendar](https://www.notion.com/product/calendar) - Syncs with my Google Calendar and it can run in the background to make sure I don’t miss any events
- [Affinity Photo](https://affinity.serif.com/en-us/photo/?srsltid=AfmBOopnuJmOQ8u5XrTiyG-cOFwibjI7i1kl5EbBLZR_3DcB4OXt3ERi) - Photoshop replacement, only needs a one time purchase
- Figma - For designs
- Steam - For games
- Moonlight - For streaming my desktop pc to my Mac
- Proton - For password manager, also includes browser extensions
- Google Chrome - No explanation needed
- Google Messages - Web shortcut for messages on my Android phone
- [Modrinth](https://modrinth.com/app) - Best Minecraft launcher for macOS or linux (I use it on Windows too)
- Discord - For chats and games
- Signal - For private chats

## Developer tools
- [Ghostty](https://ghostty.org/) - My preferred terminal emulator for platform-native Ui and GPU acceleration. See my config file [here](https://github.com/austin-karren/dotfiles/wiki/Ghostty-Settings)
- [Homebrew](https://brew.sh/) - Can be managed through the homebrew raycast extension
- [Zed](https://zed.dev/) - My preferred editor. Built in Rust so it's super fast. Managing extensions isn't needed with this editor as much compared to Vscode. See my Zed settings [here](https://github.com/austin-karren/dotfiles/wiki/Zed-Settings)
- [Expo Orbit](https://docs.expo.dev/build/orbit/) - One-click build, launcher, and simulator management application for Expo React Native. Follow the docs for installation. Requires Android studio or Xcode as dependencies to emulate Android or iOS applications.
- [Open Code AI](https://opencode.ai/) - CLI application for agentic code editing with a really clean UI and easy to understand (I prefer to use this over Cursor and other Vscode clones, also try Gemini CLI and Claude Code)
- [GNU Stow](https://austink.dev/articles/make-managing-dotfiles-a-breeze-with-stow) - Symlink your files so that you can track changes with git. [This repo](https://github.com/austin-karren/dotfiles) uses GNU Stow to symlink to the home directory of my macOS user.
- [TablePlus](https://tableplus.com/) - Great if you need to run a PostgreSQL, Mysql, or other relational DB locally without docker (macOS only)

## Mac specific tools
- [Raycast](https://www.raycast.com/) - Replaces spotlight and great for extensions and shortcuts. For my Raycast setup and preferences click [here](https://github.com/austin-karren/dotfiles/wiki/Raycast)
- [Mac Mouse Fix](https://macmousefix.com/en/) - Paid but affordable. Fixes problems with macOS not supporting 3rd party mice. Adds all OS features to your mouse and lets you separate normal scrolling and natural scrolling behaviors for mouses and track pads (IDK why macOS doesn't have an option for this by default but it's dumb)
- [AltTab](https://alt-tab-macos.netlify.app/) - Window management for alt-tab on macOS
- Screen Studio - Paid but great for recording product demo's. I don't recommend unless you really need this because it is pricy
- [Cleanshot X](https://cleanshot.com/) - Paid but affordable. Not a necessary app but really great for taking clean screenshots or recording video as gif's. I use it every day

## JS Stuff
- [Volta](https://volta.sh/) - My default version manager for all things nodejs, npm and pnpm related
- Node.js - Managed through Volta (don't mix with a homebrew install, NVM, or a manual download, it might confuse your system on which nodejs and npm version to use)
- NPM - Can be managed through NVM, pnpm, or Volta but don't mix them. Just pick one solution to manage your npm version
- Pnpm - Stands for Performant NPM. Great for nodejs applications and I prefer to use this over NPM if I can. Can be managed through homebrew or Volta but don't mix them. I prefer to keep everything in Volta
- [Bun](https://bun.sh/) - A runtime and package manager but distinctly separate from nodejs. Compatible with most nodejs applications such as next.js
- Deno - A runtime and package manager but distinctly separate from nodejs. Compatible with most nodejs applications such as next.js. Different than Bun but another great option

![CleanShot 2025-06-25 at 10 43 31@2x](https://github.com/user-attachments/assets/4efe5b1a-e43f-44e7-84d2-2aded00c5250)
Screenshot to show you how I manage my JS stuff