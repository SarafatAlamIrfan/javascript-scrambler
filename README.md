# Panda_Claw JS Scrambler

## Overview
The **Panda_Claw Code Scrambler** (also known as the Panda_Claw Anti-Cheat Encoder) is a lightweight, browser-based utility designed to quickly obfuscate plain-text JavaScript. It features a dark-themed, cyberpunk-inspired UI built with Tailwind CSS and operates entirely locally within your browser.

## Why We Created It
When developing browser-based games or simple web applications, raw JavaScript is entirely exposed to the end-user via the browser's Developer Tools. We created this tool to provide a frictionless, immediate way to mask game logic and variables without needing to set up complex build pipelines (like Webpack or standalone obfuscator libraries). 

## Why We Use It
* **Basic Anti-Cheat:** It deters casual players from opening the console, reading the raw source code, and easily modifying game states (e.g., changing `playerHealth = 100` to `9999`).
* **Code Masking:** It hides the immediate structure and readability of your JavaScript.
* **Zero Dependencies:** The tool runs entirely in a single HTML file. No server, no APIs, and no Node.js environment are required to encode your scripts.

## How It Works
Under the hood, the scrambler uses a straightforward but effective encoding method:
1. It takes your raw JavaScript and securely encodes it into a **Base64** string.
2. It generates a small, scrambled execution wrapper.
3. To prevent basic keyword searches in DevTools, it hides the native `eval` and `atob` (Base64 decode) functions within a hex-encoded array (`const _0x4b2a=['\x61\x74\x6f\x62','\x65\x76\x61\x6c']`).
4. When the browser loads the scrambled script, it seamlessly decodes and executes your original logic in real-time.

## How to Use It

**Step 1: Launch the Tool**
Open `scrambler.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari). No web server is needed.

**Step 2: Paste Your Code**
In the left-hand text area labeled **"1. Paste Raw Game JavaScript Here"**, paste the code you want to hide. 
* *Note: Only paste the JavaScript itself. Do not include the `<script>` or `</script>` HTML tags.*

**Step 3: Scramble**
Click the large red **"2. INITIATE SCRAMBLE"** button at the bottom of the screen.

**Step 4: Copy & Deploy**
Your obfuscated code will instantly appear in the right-hand text area. Click the **"Copy"** button at the top right of that panel. You can now replace your original readable code with this new scrambled string in your project files.

⚠️ Important Security Disclaimer
*This tool provides **obfuscation, not encryption**.* It is designed to stop casual snooping and amateur tampering. A determined developer or reverse-engineer can unpack the Base64 string and read your original code. Do not use this tool to hide sensitive information such as API keys, passwords, or secure backend logic. 
