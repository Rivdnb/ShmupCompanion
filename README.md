# ShmupCompanion
## About
- Web app for storing notes related to a specific genre of games
- Stack: C#, ASP.NET, SQLITE, EF Core, Blazor, REST API via HTTP
- Goals 
  - Learning new software dev frameworks/techniques
  - Personal use: storing strategies for difficult shmups


## What I'm learning while building this project:
- Implementing a basic REST API (HTTP requests/Controllers/Routing/Services)
- Storing and managing data via a SQLITE database & EF Core CRUD operations
- Seperating front-end & back-end, while learning how they should communicate with each other (API requests, DTO's)
- Basic Blazor-pages: Razor components

- Implementing a text editor for notes
	- Handling image uploads (physical storage, linking images to notes in database)
	- Auto-saving of note content
		- Asynchronous handling of saving (prevent overlapping saves etc.)
	- Managing image storage/lifetime
		- Parsing HTML content with AngleSharp to find active images in notes
		- Automatically flag inactive images, periodically removing them when inactive after a fixed period of time.

- Git fundamentals
- Debugging via traces, breakpoints and logging

## What I want to implement and learn next:
- Writing unit tests instead of manually testing
- A proper UI, moving away from the template CSS
- Eventually hosting the web-app, so it's accessible on the web
