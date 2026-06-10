<div align="center">

# 🌌 Vex Engine

**A modern, lightweight, and high-performance 3D game engine built with C++ and OpenGL.**

[![C++17](https://img.shields.io/badge/C++-17-blue.svg?style=for-the-badge&logo=c%2B%2B)](https://en.cppreference.com/w/cpp/17)
[![OpenGL](https://img.shields.io/badge/OpenGL-4.6-5586A4.svg?style=for-the-badge&logo=opengl)](https://www.opengl.org/)
[![CMake](https://img.shields.io/badge/CMake-Ready-064F8C.svg?style=for-the-badge&logo=cmake)](https://cmake.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

[Features](#-features) • [Getting Started](#%EF%B8%8F-getting-started) • [Architecture](#-architecture) • [Roadmap](#-roadmap) • [Contributing](#-contributing)

</div>

---

## 📖 About Vex Engine

**Vex Engine** is an aesthetically driven, coder-friendly game engine designed for developers who want bare-metal performance without sacrificing code readability. Built from the ground up with Modern OpenGL and C++, Vex provides a modular architecture that makes rendering, physics, and game logic intuitive and scalable.

Whether you're prototyping a fast-paced indie game, studying computer graphics, or building custom rendering pipelines, Vex Engine provides a robust and flexible foundation.

## ✨ Features

* **Modern Rendering Pipeline:** Built on OpenGL 4.x with GLSL. Supports custom shaders, deferred/forward rendering, and is primed for PBR (Physically Based Rendering).
* **Data-Driven Architecture:** Clean Entity-Component-System (ECS) design for optimal performance and cache coherency.
* **Modular Subsystems:** Renderer, Physics, Input, and UI are fully decoupled, meaning you only pay for what you use.
* **Developer-First Tools:** Built-in ImGui support for real-time engine tweaking, scene profiling, and debugging.
* **Asset Management:** Asynchronous loading for 3D models (Assimp), textures, and audio.

---

## 📸 Gallery

> *Tip: Drop some awesome GIFs or screenshots of your engine in action here!*

<div align="center">
  <table>
    <tr>
      <td><img src="https://via.placeholder.com/400x225/111111/444444?text=Gameplay+Screenshot+1" alt="Screenshot 1"/></td>
      <td><img src="https://via.placeholder.com/400x225/111111/444444?text=Editor+Screenshot+2" alt="Screenshot 2"/></td>
    </tr>
  </table>
</div>

---

## 🛠️ Getting Started

### Prerequisites

To build Vex Engine, you'll need the following installed on your system:
* **C++17 Compiler** (GCC, Clang, or MSVC)
* **CMake** (v3.15+)
* **Git**

### Core Dependencies
Vex Engine uses modern package management (or submodules) to keep setup frictionless:
* [GLFW](https://www.glfw.org/) - Windowing & Input
* [GLAD](https://glad.dav1d.de/) - OpenGL Function Loaders
* [GLM](https://github.com/g-truc/glm) - Mathematics
* [Dear ImGui](https://github.com/ocornut/imgui) - Debug UI

### Building from Source

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/vex-engine.git
   cd vex-engine
   git submodule update --init --recursive
