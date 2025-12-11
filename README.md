# Class Member Tracker: IntelliJ Plugin

## 💡 Concept: Real-Time OOP Core Visualization

The **Class Member Tracker** is an open-source IntelliJ IDEA plugin designed to enhance developer productivity by providing **dynamic, real-time visualization** of the **Object-Oriented Programming (OOP) core** of your Java files.

This tool aims to make complex Java codebases immediately readable. It scans your code and dynamically generates a visual representation that specifically details:

* **Class Members:** All fields (state) and methods (behavior).
* **Method Signatures:** Full signature display, including return types, parameters, and access modifiers.
* **Object Tracking:** Structures the visualization to show the **list of objects (instances)** and the relationships between them (e.g., composition, inheritance, dependencies) at a structural level.

The diagram changes **dynamically** as you edit your code or navigate your project, reflecting the current working state of your application's logic. 

### 🎯 Key Features

* **Dynamic Visualization:** Trigger a GUI/UI panel to generate an on-the-fly, detailed **Class Member Diagram** of the current Java file or folder hierarchy.
* **High-Fidelity Tracking:** Clearly displays **all fields (state)**, **methods (behavior)**, **full method signatures**, and **object instances** for immediate clarity.
* **Seamless Integration:** Designed to work natively within the IntelliJ IDEA environment, leveraging the powerful platform APIs.

---

## ⚙️ Technology Stack (Open to Evolution)

This project targets the IntelliJ IDEA Platform, built on the JVM environment.

| Category | Tool / Language | Rationale |
| :--- | :--- | :--- |
| **Platform** | **IntelliJ IDEA** | The premier IDE for Java/Kotlin, offering the necessary API access for deep structural analysis. |
| **Primary Language** | **Kotlin / Java** | The official languages for developing against the IntelliJ Platform SDK, ensuring optimal performance and compatibility within the JVM. |
| **Build System** | **Gradle** | Preferred in the IntelliJ plugin ecosystem for its powerful, flexible build scripting that streamlines integration with the IntelliJ Platform SDK. |
| **Development Environment** | **JVM/JDK** | Development is possible on **any operating system** that supports the Java Development Kit (JDK). |

---

## 👨‍💻 Contribution and Maintenance (Organized Chaos)

We operate on the principle of **Organized Chaos**—everyone is welcome to contribute their expertise, but core areas will have lead maintainers to ensure cohesion and final quality.

### Project Maintainer

* **Gert Fourie** (gjprocode@outlook.com)
    * **Role:** Sole Project Maintainer. Responsible for final review, merging, and publishing the plugin.

### Contributor Roles (Open Invitation)

Everyone can join in, but we will seek lead maintainers for these specific aspects:

| Role | Responsibility | Need for Lead Maintainer? |
| :--- | :--- | :--- |
| **Plugin Developer (Kotlin/Java)** | Implementing core functionality using the IntelliJ Platform SDK (Tool Windows, Actions, UI). | Yes (To manage architecture and feature completeness). |
| **Code Parser Expert** | Utilizing the IntelliJ **PSI (Program Structure Interface)** for accurate and performant code scanning, signature analysis, and **object/instance identification**. | Yes (To manage parsing logic and efficiency). |
| **UI/UX Designer** | Creating a clean, intuitive, and effective visual design for the diagram panel. | Yes (To ensure design consistency). |
| **Testing & QA** | Developing comprehensive test cases to ensure the plugin's stability across various IntelliJ versions. | Yes (To manage testing strategy and coverage). |

All code submissions must be made through **Pull Requests (PRs)** and will be reviewed and merged exclusively by the Project Maintainer.

---

## ⚖️ Licensing and Copyright

This project is licensed under the **GNU General Public License, Version 3**.

### Full License Text

The full legal text of the license can be found in the **[LICENSE](LICENSE)** file in the root of this repository.

### Source Code License Notice

Every source file must carry the following license declaration:

Copyright (C) <year> <name of author>

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see https://www.gnu.org/licenses/.