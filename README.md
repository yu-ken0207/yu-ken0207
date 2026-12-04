# Hi, I'm Ken 👋

**English** | [繁體中文](README.zh-TW.md)

**Demo:** an LLM agent sends a robot on patrol in a simulated hospital through MCP tools, a vision-language model reads the camera, and the agent writes the patrol report (86 s, sped up in places).

https://github.com/user-attachments/assets/a7fcd38f-c90b-4aef-ba4c-3c8a9c095044



- 🤖 At work I build the AI for an inspection robot and test it in Isaac Sim: situations that are hard to stage on site, like a person who has fallen or a car crash with smoke, can be tested again and again in simulation
- 🏢 I open-sourced [site-twin](https://github.com/yu-ken0207/site-twin): it builds an Isaac Sim scene of a real place and measures the gap between the scene and the real place
- 🧰 I build AI agents and MCP servers that connect to the robot's navigation, camera, and incident reporting: the same tools work with a different AI model as they are
- 🔧 Fixes I sent to open-source robotics projects, all merged:
  - [commaai/openpilot#39210](https://github.com/commaai/openpilot/pull/39210): the delay the speed planner logs mixed up seconds and nanoseconds
  - [ros-navigation/navigation2#6906](https://github.com/ros-navigation/navigation2/pull/6906) (also backported to Lyrical): two Nav2 navigators defaulted to the same port, so Nav2 failed to start with Groot monitoring on
  - [ros-navigation/docs.nav2.org#1018](https://github.com/ros-navigation/docs.nav2.org/pull/1018), [#1019](https://github.com/ros-navigation/docs.nav2.org/pull/1019): parameter names and defaults in the Nav2 docs did not match the code
- 📱 I also build [a phone app](https://github.com/yu-ken0207/local-chat) that lets your phone use local AI models: chats go only to your own computer, and there is no cloud subscription to pay for (listed in [open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps#productivity))
  - On the computer it uses [local-ai-helper](https://github.com/yu-ken0207/local-ai-helper), for Windows and Linux: [download](https://github.com/yu-ken0207/local-ai-helper/releases)
    <details><summary>Screenshots</summary>

    <a href="https://github.com/yu-ken0207/local-ai-helper"><img src="https://raw.githubusercontent.com/yu-ken0207/local-ai-helper/main/docs/images/admin-main-en.png" height="300" alt="local-ai-helper admin page with a paired phone"></a> <a href="https://github.com/yu-ken0207/local-ai-helper"><img src="https://raw.githubusercontent.com/yu-ken0207/local-ai-helper/main/docs/images/admin-pair-en.png" height="300" alt="Pairing a phone with a QR code"></a>

    </details>

**Tools:** Python, TypeScript, Go, React Native / Expo, PyTorch, Hugging Face Transformers, Unsloth, Ollama, MCP (FastMCP), FastAPI, ROS 2, Nav2, Isaac Sim, OpenUSD, Docker

<details>
<summary><b>What I do</b></summary>

- AI agents: check before using a tool, ask a person before changing data, undo mistakes; several AIs discussing together
- MCP servers: login authentication, audit logs
- Evaluation: scenario tests for agents, comparing how accurately different models use tools
- Running models locally: Ollama, LM Studio, OpenAI-compatible servers
- Vision and robotics: vision-language models that judge inspection photos, ROS 2 / Nav2 navigation in simulation
- Fine-tuning: LoRA fine-tuning of Llama, served with FastAPI

</details>

<details>
<summary><b>Work projects</b></summary>

**Inspection robot** (my main project)

- The AI uses MCP tools to send the robot on patrol through a simulated site, take pictures, and report back, while a vision-language model looks at the pictures. Inspection SOPs are written as AI skills, so a new SOP needs no code changes.
- Different sites are staged with situations such as a fallen person, a car crash with smoke, or falling boxes, to test whether the robot notices and follows the SOP.

**openpilot simulation testing**

- Fixed three problems in the code that connects the simulator to openpilot: the steering angle was converted wrong, the cameras ran at only about 15 frames per second (it should be 20), and the motion sensor (IMU) always read zero. After the fixes, the car drove 1.5 laps steadily, never more than 0.24 m from the lane center.
- Switched to replaying recorded real-world drives: moved the image conversion to the GPU (from about 15 ms to about 2 ms per frame), and replayed turn signals and steering nudges so openpilot changes lanes in the simulation too, letting whole routes run to the end.
- Found that the processing delay logged by the speed planner mixed seconds and nanoseconds (it came out around -8.5×10¹¹ instead of a few milliseconds); the fix was merged into openpilot ([#39210](https://github.com/commaai/openpilot/pull/39210))

</details>
