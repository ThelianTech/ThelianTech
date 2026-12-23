# ThelianTech
**Software Developer | .NET & Software Architecture | Aspiring Game Studio Founder**

*Focused on building software tools today and laying the foundation for immersive game systems tomorrow.*

---

## 🛠 Tech Stack

![C#](https://img.shields.io/badge/C%23-%23239120.svg?style=for-the-badge&logo=c-sharp&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-%23007ACC.svg?style=for-the-badge&logo=dotnet&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-%23007ACC.svg?style=for-the-badge&logo=dotnet&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-%23FF6F61.svg?style=for-the-badge&logo=postman&logoColor=white)

## 🌱 Founder & Vision

My interests in software development extend beyond just building applications. I enjoy digging into how software works, understanding the systems behind it, and figuring out how those systems can be improved or designed differently.

Most of my development experience is with C# and .NET. I also have a particular interest in desktop applications, software utilities, systems architecture, and game development/modding. Throughout my projects, I've developed a strong appreciation for the technical concept planning that goes into developing software, and establishing a solid architectural foundation by designing systems with future expansion and maintainability in mind.

I'm also interested in improving how software is developed in general, which has led me towards researching and developing my own development workflows, engineering standards, and practices for incorporating AI into the software development process and lifecycle. I want to utilize AI beyond just its capabilities of generating code, and figure out how I can effectively incorporate it throughout the various stages of software development without sacrificing the quality of the software I'm developing.

My intentions with ThelianTech go beyond just having a name to publish my software under. I want to utilize the projects I work on today as a means of developing both my technical and entrepreneurial skills, while establishing the foundation for what I eventually want ThelianTech to become. A lot of what goes into my current projects, from the architecture behind them to the development practices I establish along the way, are things I want to be able to carry forward into larger and more ambitious projects in the future.

Ultimately, my goal is to establish my own independent software and game development studio. In the meantime, I want to continue building practical software tools and applications that serve a purpose for others, while expanding upon my experience as a developer and gradually working towards developing my own game systems and games.

###### Leveraging AI-assisted coding, I refine & hone in source code using modern software architecture and design patterns to build scalable and maintainable projects.

---

### 📂 Notable Software Projects

<details>
<summary>BlueprintStack <img src="https://img.shields.io/badge/status-v1.0.0%20Private%20Release-blue.svg" alt="Development Status" height="15"></summary>

**Description:**
BlueprintStack is a software development framework I developed to improve how I organize, plan, develop, and maintain my software projects while incorporating AI throughout the development process. The idea behind BlueprintStack was to establish a common foundation that I could carry forward into each of my projects without having to reestablish my development practices, engineering standards, and AI agent instructions every time I started a new project.

Although initially developed for my own projects under ThelianTech, the framework was designed to be adaptable to different types of software projects, development environments, and AI coding agents. I intend to continue developing the framework as I utilize it throughout my own projects, with the possibility of eventually making it available to other developers.

**Technical Overview:**
- Supports five software development categories: desktop applications, web applications, standalone game development, game modding, and development utilities
- Includes a library of 35 reusable AI agent skills covering various aspects of software development and project maintenance
- Shared engineering standards, development procedures, project templates, and technical references
- Project initialization and integration workflows for both new and existing repositories
- Independent project organization and documentation within single-project and multi-project repositories
- Project documentation and development records designed to maintain continuity between independent AI agent sessions
- Defined responsibilities between human developers and AI agents throughout the software development lifecycle
- PowerShell-based recovery utilities for preserving existing work and supporting controlled restoration
- Automated testing of framework resources, initialization workflows, recovery utilities, and operational boundaries
- Tested through practical project initialization, software implementation, continued development, and maintenance exercises
- Repository: Private

</details>

<details>
<summary>CalradiaForge <img src="https://img.shields.io/badge/status-v0.14.0%20Beta%20Release-blue.svg" alt="Beta Status" height="15"></summary>

**Description:**
A modern, standalone game launcher and mod manager for Mount & Blade II: Bannerlord, designed to streamline mod installation, load order management, modpack management, and game launching. Built as a portable Windows desktop application using C#, .NET 10, and WPF, featuring a modular, layered architecture with strict separation of concerns.

**Technical Overview:**
- Built with C#, .NET 10, WPF, and CommunityToolkit.MVVM
- Multi-project solution architecture: UI, Core, Nexus, ConsoleUtils, Tests, and Benchmarks
- Microsoft Dependency Injection with centralized service composition and lifecycle management
- Platform-independent Core architecture with no WPF dependencies
- Application-owned mod installation pipeline with cancellation, correlated progress reporting, explicit operation outcomes, and accepted-state reconciliation
- Module discovery, metadata parsing, load order management, archive extraction, and automatic DLL unblocking
- Modpack creation, persistence, management, and import support for native JSON and Novus XML presets
- Game platform detection, installation validation, and controlled game launching with optional BLSE integration
- Defensive state management with accepted module snapshots, atomic file persistence, and defaults-first configuration recovery
- Provider-owned Serilog logging and diagnostic infrastructure
- Localization, resource management, retained ViewModels, UI dispatching, and notification systems
- Coordinated application startup and shutdown lifecycle management
- Dedicated automated Core/UI testing and performance benchmarking projects
- Structured technical documentation, architectural governance, and release verification processes
- Repository: [GitHub](https://github.com/ThelianTech/CalradiaForge)

</details>

<details>
<summary>SevenZipWrapper <img src="https://img.shields.io/badge/status-v1.0.0%20Release-blue.svg" alt="Development Status" height="15"></summary>

**Description:**
A modern .NET 10 managed wrapper around 7z.dll supporting 40+ archive formats, with automatic format detection and stream support. Full rewrite to replace legacy, vulnerable implementations.

**Technical Overview:**
- Supports 40+ archive formats: 7z, ZIP, RAR/RAR5, TAR, GZip, BZip2, XZ, Zstd, ISO, CAB, WIM, NSIS
- Stream support for reading/extracting archives
- Modern .NET 10 features: nullable annotations, FrozenDictionary, ReadOnlySpan<byte>, NativeLibrary, sealed classes
- Immutable public API with init-only properties
- Repository: [GitHub](https://github.com/ThelianTech/SevenZipWrapper)

</details>

<details>
<summary>Multi-Stream Chat Overlay <img src="https://img.shields.io/badge/status-v1.0.0%20Release-blue.svg" alt="Development Status" height="15"></summary>

**Description:**
A custom live-streaming chat overlay for OBS Studio that combines Twitch and YouTube chat messages into a unified interface using StreamElements. Designed to provide real-time, multi-platform chat visualization with configurable layouts and automated message management.

**Technical Overview:**
- Built with JavaScript, HTML5, CSS3, WebSockets, and StreamElements
- Real-time chat integration through the StreamElements Astro WebSocket feed
- Platform-specific event handling and message normalization for Twitch and YouTube
- Event-driven architecture with dynamic DOM manipulation
- Automatic WebSocket reconnection and duplicate-message suppression
- Platform indicators, message timestamps, automatic message expiration, and overflow management
- Two configurable layouts: 350 × 450 vertical and 800 × 250 horizontal
- Customizable appearance and behavior through StreamElements widget configuration fields
- Successfully tested with live Twitch and YouTube chat messages through StreamElements and OBS Studio

</details>

---

### 📚 Projects in Progress

<details>
<summary>ThelianTech Visible Source License (TTVSL) <img src="https://img.shields.io/badge/status-Concept%20Planning-orange.svg" alt="Development Status" height="15"></summary>

**Description:**
A custom visible source software licensing framework designed to provide controlled source code visibility while preserving intellectual property rights, distribution authority, and commercialization flexibility. The framework establishes a modular, configuration-driven licensing architecture applicable to general software development and game modifications.

**Technical Overview:**
- Modular licensing architecture with reusable clauses and configurable policy provisions
- Two licensing profiles: Game Modifications and General Software
- Two commercialization models governing distribution, source availability, and commercial rights
- Configurable policies for redistribution, derivative works, third-party integrations, and contributions
- Defined restrictions governing artificial intelligence usage, source code processing, and unauthorized commercialization
- Community continuity provisions addressing project abandonment and end-of-life scenarios
- Structured configuration validation, clause applicability, dependency management, and conflict resolution
- Framework versioning, policy traceability, and regression validation requirements
- Planned integration with a dedicated offline license configuration and generation application (TTVSLG)
- Currently in private conceptual development, pending implementation, professional legal review, and formal release

</details>


#### Other Future projects: 
- OniForge an Oxygen Not Included Production/Colony planner Desktop Companion Application
- RimWorld Modding Projects
- Factorio Modding Projects
- [REDACTED] a serious roleplay video game ecosystem, (Think like GTAV FiveM but game agnostic) 
- ThelianTech Studios future video game projects

---

### 📫 Contact Me

[![GitHub](https://img.shields.io/badge/GitHub-%23181717.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ThelianTech)  

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@theliantech)  

[![Twitch](https://img.shields.io/badge/Twitch-%239146FF.svg?style=for-the-badge&logo=twitch&logoColor=white)](https://www.twitch.tv/theliantech)  

![Discord](https://img.shields.io/badge/Discord-Coming%20Soon-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white)  

---
