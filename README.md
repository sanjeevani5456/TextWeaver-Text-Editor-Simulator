Text Editor Simulator: Data Structures in Action
A high-performance desktop text editor built to demonstrate the practical application of fundamental data structures. This project bridges the gap between theoretical algorithms and real-world software features like real-time editing, multi-level undo/redo, and intelligent autocomplete.

🚀 Features
•	Real-time Editing: Instant character insertion and deletion.
•	Undo/Redo History: Seamlessly navigate through your edit history.
•	Intelligent Autocomplete: Prefix-based word suggestions that learn from your typing.
•	Word Statistics: Live frequency analysis and usage metrics.
•	Line Indexing: Dynamic line numbering and fast vertical navigation.
•	Search & Replace: Document-wide find and replace-all functionality.

🛠️ Data Structures Used
Doubly Linked List (CharBuffer): Manages character storage and cursor-based edits with O(1) complexity.
Stack (ArrayDeque): Maintains a linear history for Undo and Redo operations with O(1) complexity.
Trie (Prefix Tree) (Trie): Provides fast, prefix-based word suggestions for autocomplete with O(L) complexity.
Hash Table (HashMap): Handles real-time word frequency tracking and statistics with O(1) complexity.
Array / List (ArrayList): Enables efficient line-to-offset mapping for document navigation with O(1) complexity.

🏗️ Architecture
The project follows a modular architecture:
•	UI Layer: Java Swing-based interface for user interaction.
•	Engine Layer: Orchestrates logic between the UI and data models.
•	Model Layer: Encapsulates the core data structures and action records.

💻 Getting Started
Prerequisites
•	Java Development Kit (JDK) 11 or higher.
•	An IDE (Eclipse, IntelliJ IDEA, or VS Code).

Installation
1	Clone the repository:
git clone https://github.com/yourusername/TextEditorSimulator.git
2	Import the project into your preferred IDE.
3	Run Main.java located in the src/texteditor/ directory.

📄 License
This project is for educational purposes as part of the SY CSE Data Structures - II course.


Developed by [Your Name] | DES Pune University
