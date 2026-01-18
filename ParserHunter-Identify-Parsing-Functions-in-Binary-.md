# ParserHunter: Identify Parsing Functions in Binary Code

**Website:** [https://doi.org/10.5281/zenodo.18212650](https://doi.org/10.5281/zenodo.18212650)

**Authors:** Scapin, Marco, PINELLI, Fabio, GALLETTA, LETTERIO

**Status:** maintained

**Input formats:** -

**Used for:** finding complexity bounds, verification of neural networks

### Description
Parsing and validation functions are crucial because they process untrusted data, e.g., user inputs. Due to their complexity, these&nbsp;functions are highly susceptible to bugs, making them a primary target for security audits. However, identifying such functions&nbsp;within a binary is time-intensive and challenging, given the numerous functions typically present and the lack of source code or&nbsp;supporting documentation. This paper presents an AI-based methodology for identifying functions with parser-like behavior and&nbsp;complex processing logic within a binary. Our methodology analyzes each binary by identifying its functions, extracting their&nbsp;Control Flow Graphs (CFGs), and enriching them with features derived from an embedding model that captures both structural&nbsp;and semantic aspects of their behavior. These annotated CFGs are the input to a Graph Neural Network trained to identify parsing&nbsp;functions. We implement this methodology in the tool ParserHunter, which allows users to train the model on labeled data, query&nbsp;the model with unseen binaries, and accommodate a symbolic execution phase on the processed binary through a user interface.&nbsp;Our experiments on ten real-world projects from GitHub show that our tool effectively identifies parsers in binaries.


---
*Last updated: 2026-01-10*