# VulkanCpp

A proof-of-concept 3D rendering engine written in C++ using Vulkan. Most of the development was put in around 2022/2023 after dropping out of school, but was later patched out of it's broken state, into it's current form in early 2026. So please note that it's probably awfully out-of-date by current standards.

VulkanCpp is a personal learning project focused on understanding the fundamentals of Vulkan and the inner workings of a rendering engine. Rather than building a fully featured engine, the project focuses on the core concepts required to get a rendering pipeline up and running.

## Overview

The engine currently renders two triangles (as a square shape) with rainbow-colored vertices. While the visual output is intentionally simple, the project serves as a foundation for exploring how Vulkan works behind the scenes.

The main goal is to understand the process of turning data into pixels on the screen, from initializing Vulkan to submitting rendering commands to the GPU.

## Project Goals

- Learn the fundamentals of Vulkan and low-level graphics programming.
- Understand the core components of a 3D rendering engine.
- Explore how the CPU and GPU work together to produce a rendered image.
- Build a practical understanding of graphics pipelines, buffers, and rendering commands.
- Experiment with Vulkan without relying on an existing game engine.

## Current State

VulkanCpp is an early-stage proof of concept.

At its current stage, the engine can render two triangles (as a square shape) with rainbow colors. It is not intended to be a complete or production-ready rendering engine.

The focus is on learning and understanding the underlying technology rather than implementing a large set of rendering features.

## Technologies

VulkanCpp is built using C++ and the Vulkan graphics API, with supporting libraries and tools for window management, shader compilation, and process handling.

### Core Technologies

| Technology | Purpose |
|---|---|
| [C++](https://en.cppreference.com/w/) | The primary programming language used to develop the rendering engine. |
| [Vulkan](https://www.vulkan.org/) | The low-level graphics API used to communicate with the GPU and render graphics. |
| [Vulkan SDK](https://vulkan.lunarg.com/) | Provides the Vulkan development tools, headers, libraries, and validation layers required for development. |
| [GLFW](https://www.glfw.org/) | Handles window creation, window management, and user input. |
| [GLSL](https://www.khronos.org/opengles/sdk/docs/manglsl/docbook4/) | The shading language used to write the GPU shaders. |
| [SPIR-V](https://www.khronos.org/spir/) | The intermediate shader representation used by Vulkan to execute compiled shaders on the GPU. |

### Supporting Libraries and Tools

| Technology | Purpose |
|---|---|
| [Boost.Process](https://www.boost.org/) | Used to launch and manage external processes, such as shader compilation tools. |
| [glslc](https://github.com/google/shaderc) | Compiles GLSL shaders into SPIR-V bytecode for use with Vulkan. |
| [Visual Studio](https://visualstudio.microsoft.com/) | The development environment used to write, build, and debug the project. |

### Development Environment

- **Operating System:** Windows
- **Architecture:** x64
- **Build Configurations:** Debug, Release, and Distro

The engine is developed using the Vulkan SDK and a C++ development environment. The project is intended as a learning resource and proof of concept rather than a production-ready rendering engine.
