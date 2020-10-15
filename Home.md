# Introduction
What is SwiftLaTeX?
SwiftLaTeX is a Web-browser based editor to create PDF documents such as reports, term projects, slide decks in the typesetting system LaTeX. In contrast to other web-based editors, SwiftLaTeX is WYSIWYG, What-you-see-is-what-you-get. You edit directly in a representation of the print output. You can import a LaTeX document into SwiftLaTeX. You can start a new document with SwiftLaTeX, or you can use SwiftLaTeX for final copy-editing. Of course, you can edit the so-called LaTeX source code, which gives you more fine-grained control. SwiftLaTeX is collaborative; you can share your project with others and work on it at the same time. SwiftLaTeX stores your data in the cloud under your account; currently it supports Google Drive and DropBox.

# Basic Usage

## Create an account 
SwiftLaTeX server does not keep any user accounts and files.
Instead, we rely on existing cloud infrastructures, including open authentication (OAuth) and Cloud Storage to save your project info and files. 
To start using SwiftLaTeX, simply goto https://www.swiftlatex.com/signin and click the signin button. 
SwiftLaTeX currently supports Google Drive and DropBox.
Optionally, you may use the storage service hosted by our development team. We use passwordless login, where we will send a login link to you.

![Login](https://i.ibb.co/c8br9G0/www-swiftlatex-com-signin-1.png)

### Google Drive Permissions
SwiftLaTeX is designed to only access top-level directories "\swiftlatex_*" in your drive or shared with you, and make sure you have at any time full access to your projects in Google drive. SwiftLaTeX cannot see any files not created by SwiftLaTeX itself. 

### Dropbox Permission
SwiftLaTeX is designed to only access top-level directories "app folder/swiftlatex_*" in your drive or shared with you, and make sure you have at any time full access to your projects in Dropbox. SwiftLaTeX cannot see any files not created by SwiftLaTeX itself. 

## Create A New Project
SwiftLaTeX provides a project management interface, where you can
1. create an empty project, 
2. upload a zipped project,
3. import a template project.
4. download a project 
5. remove a project
6. rename a project

![Project](https://i.ibb.co/G700Brh/www-swiftlatex-com-project-1.png)


## Editing a project.
SwiftLaTeX has a powerful editor user interface.

![Project](https://i.ibb.co/hWD4XXV/www-swiftlatex-com-editor-p-r12-Pwk-Af-CN7q7-NKa-i-Pad-Pro.png)

### File Manager
On the leftmost column, we present a file manager. You can upload your project source files, images and fonts here.
The file manager also indicates which source files have been opened.

#### Select a main project file. 
For every project, we need a main file, which our LaTeX engine can use it as an entry point. 
For the main file, it should have an .tex suffix and locate in the top directory.
To select a file as a main file, right click the file and select `Set as an entrypoint`.

### Source Code Editing 
On the middle column, we present a source code editor. The editor supports a wide range of shortcut keys. 
1. Ctrl + A: Select all texts in a window.
2. Ctrl + C: Copy selected text.
3. Ctrl + V: Paste selected text.
4. Ctrl + Z: Undo previous action.
5. Ctrl + Y: Redo action.
6. Ctrl + F: Find/Replace

### WYSIWYG Editing
On the rightmost column, we present a WYSIWYG editor.
You click into a print-ready document and make the change you intend to do, and it is print-ready again. The true WYSIWYG feature of SwiftLaTeX is defined in our paper:

Elliott Wen and Gerald Weber. 2018. SwiftLaTeX: Exploring Web-based True WYSIWYG Editing for Digital Publishing. In Proceedings of the ACM Symposium on Document Engineering 2018 (DocEng '18). ACM, New York, NY, USA, Article 8, 10 pages. DOI: 10.1145/3209280.3209522 (Student Best Paper Award at DocEng 2018).

# Project Compilation

## Reference 
Our system may not build the bibtex when a user just starts the editing a project. Only after a few edit, the reference bib file will be detected and processed by our system. If the reference is important to you, you can trigger manual compilation by using the button on the status bar. 