# Photo Gallery

A small server-rendered web app built with **Spring Boot 3 and Thymeleaf**: a home page, an image gallery with search, and a mock "AI image generation" page where users create images from a prompt, like them and leave comments.

## Features

- **Home page** with navigation.
- **Gallery** shown as a responsive CSS Grid, with server-side search by title (`/gallery?search=...`).
- **AI generation (mock):** enter a prompt and get a placeholder image labelled with it. No real AI API is called.
- **Likes and comments** on generated images, handled with plain HTML form posts, so the app works even with JavaScript turned off.

## Tech stack

Java 17 · Spring Boot 3.1 (Spring Web) · Thymeleaf · Maven · HTML/CSS

## Run it

Requirements: JDK 17 or newer and Maven.

```bash
git clone https://github.com/marlen07a/PhotoGallery.git
cd PhotoGallery
mvn spring-boot:run
```

Open http://localhost:8080.

## Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | Home page |
| GET | `/gallery?search=` | Gallery, optionally filtered |
| POST | `/ai/generate` | Create an image from `prompt` |
| POST | `/ai/like/{id}` | Like an image |
| POST | `/ai/comment/{id}` | Add a `comment` to an image |

## Design decisions and trade-offs

- **Monolith with server-side rendering.** Thymeleaf keeps the app in one Spring Boot project and needs almost no client-side JavaScript. A React SPA would feel faster but adds a second codebase.
- **In-memory storage instead of a database.** Images, likes and comments live in a Java list inside `ImageService`, which acts like a mock API. This kept setup simple, but all data is lost on restart. PostgreSQL would be the next step.
- **Mocked AI generation.** Placeholder images stand in for a real image-generation API.
- **No authentication.** Likes and comments are anonymous; a real app would need user accounts.

## Known limitations

- Data is not persisted between restarts.
- AI images are placeholders.
- Styling is minimal.

## Demo

Video walkthrough: [Google Drive](https://drive.google.com/file/d/1uqQpsA5hUjmasutnK3a3AvKbeD6d0XrV/view?usp=share_link)
