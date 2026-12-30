# HoloGuide

**A holographic AI assistant designed to bring artificial intelligence into the physical world.**

HoloGuide is a portable, circular AI assistant that combines conversational artificial intelligence with a holographic-style visual interface. Rather than being limited to a single purpose, HoloGuide is designed to function as a general-purpose assistant capable of conversation, translation, navigation, planning, and more.

Its defining feature is its visual interaction system: a floating digital character displayed using a Pepper's Ghost optical illusion, giving the assistant a more interactive and expressive presence. Which is also the reason for it’s name.

## Vision

The goal of HoloGuide is to explore a different way of interacting with artificial intelligence. It’s also my first hardware project and I really wanted to make something special and also useful and to be honest I think Hologuide could even be a startup idea, I mean that is if everything works properly 

Instead of relying entirely on a conventional screen, HoloGuide combines voice-based interaction, visual feedback, and an animated character to create a more engaging assistant experience. 

The original plan was to make it a translation and navigation device that uses the Pepper’s Ghost optical illusion to create a holographic-like assistant. The new plan keeps the optical illusion but has more capabilities and also uses an AI model I’ll train myself.

## Core Capabilities

HoloGuide is being developed around several main capabilities:

- **AI Conversation:** Natural conversational interaction and general assistance.
- **Translation:** Support for multilingual communication. For the first version tho, we’ll have 5 languages 
- **Navigation:** Assistance with directions and navigation-related information.
- **Knowledge:** Answering questions and helping users understand different topics.
- **Reasoning:** Working through questions and problems.
- **Holographic Interaction:** An animated digital character that provides visual feedback and interaction.

Further details about each system can be found in its dedicated documentation.

## Hardware Design

HoloGuide features a circular enclosure with three visibly separate stacked layers:

1. **Bottom Layer — Stabilizer:** Provides the device with a stable physical foundation.
2. **Middle Layer — Electronics:** Houses the main computing hardware and supporting electronics.
3. **Top Layer — Projection:** Contains the display and optical components responsible for the holographic visual effect.

The holographic effect uses a Pepper's Ghost arrangement, reflecting a digital character from a display onto a transparent angled surface, that way it appears to float.

The main computing platform is a Raspberry Pi 4 (2GB), paired with a Waveshare 5-inch HDMI LCD.

## Software Architecture

HoloGuide's software is organized into separate systems to keep development and maintenance manageable.

Each major system has its own documentation:

| File | Description |
|---|---|
| `AI.md` | AI architecture and general assistant functionality |
| `PERSONALITY.md` | HoloGuide's personality and conversational behaviour |
| `INTERFACE.md` | User interface and holographic character interaction |
| `TRANSLATION.md` | Translation functionality |
| `NAVIGATION.md` | Navigation functionality |
| `HARDWARE.md` | Hardware architecture and technical specifications |

The README provides an overview of everything, while the separate files have more detailed information for each system 

## Project Status

HoloGuide is currently in its design and development stage. Its software architecture, hardware layout, and individual systems are being developed and refined.

## Project Goals

- Develop a functional general-purpose AI assistant.
- Create an interactive holographic-style visual interface.
- Integrate the software with the physical hardware.
- Build a portable and practical device.
- Explore new ways of combining artificial intelligence and physical interaction.

---

**HoloGuide — AI beyond the screen.**
