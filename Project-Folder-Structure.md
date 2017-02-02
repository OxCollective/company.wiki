# Project Folder Structure

```
[Client-Name]
  ├─ _Brand-Assets
  │   ├─ Logos
  │   ├─ Images
  │   ├─ Fonts
  │   └─ Misc
  │
  ├─ [Project-Name]
  │   ├─ Design
  │   │   ├─ Audio-Design
  │   │   ├─ Visual-Design
  │   │   │   ├─ Mood-Boards
  │   │   │   └─ Comps
  │   │   │
  │   │   └─ UX
  │   │       ├─ User-Flows
  │   │       ├─ Sitemap
  │   │       └─ Wireframes
  │   │
  │   ├─ Project-Assets
  │   │   ├─ From-Client
  │   │   ├─ Fonts
  │   │   └─ Docs
  │   │
  │   ├─ Docs
  │   │   └─ Meeting-Notes
  │   │
  │   └─ Deliverables
  │       ├─ Exported-Assets
  │       ├─ Source-Files
  │       │   ├─ Audio-Design
  │       │   └─ Visual-Design
  │       │      └─ Mock-Ups
  │       │
  │       ├─ HTML
  │       └─ Assets
  │           └─ Fonts
  │
  └─ Presentations
      └─ YYYY-MM-DD
```

## How It Works

### Overall

* Avoid using spaces; use dashes for folders with compound names
* Avoid adding subfolders to your project
* If new folders are needed, make sure to reflect it on this doc

### Client

* Name the root folder with `Ox-` + the client's name
* If the project is internal, use Ox-Internal

### Brand Assets

* Save here any assets that are global to this client
* Keep only the latest version of everything
* Misc folder is for unusual items

### Project

* Name this folder describing the specific project
* Use a concise description, examples:
  * `Festival-Tracker-for-iOS`
  * `Ecommerce-Website`
  * `Brand-Manual`

### Project Assets

* Use this for random files pertaining to only this project
* Save client documents **unmodified** (source) to the folder. Subfolders can be created here as necessary.

### Docs

* Save any markdown/PDF/text files here
* Most text documents should be on Google Docs
* Use the Meeting Notes folder for possible markdown files with that information


### Deliverables

* This is the folder that goes out to clients and developers
* Files here should always be the latest version
* Always include source files, fonts and vector assets (as required)