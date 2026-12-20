# Kalyani Jadhav | Portfolio

Personal portfolio website of **Kalyani Pandit Jadhav**, a Computer Engineering student and Java Full Stack Developer. It presents her skills, experience, projects, achievements, education and contact details in a single responsive page.

**Live site:** https://kalyani-jadhav-dev.github.io

## Highlights

- Hero section with a typing role line, animated background and a round profile photo with a rotating ring
- Counters, scroll-reveal animations, hover effects and a scroll progress bar
- Sections for Skills, Experience, Projects, Achievements, Education and Contact
- Featured project with a live demo link: **MediQueue** (deployed on Render)
- Fully responsive for mobile, tablet and desktop
- Automatic light and dark theme based on the visitor's device settings
- Respects the "reduce motion" accessibility setting
- Single file: HTML, CSS and JavaScript with the photo embedded, no build step and no dependencies

## Featured Projects

| Project | Stack | Link |
| --- | --- | --- |
| MediQueue – Smart Hospital Queue Management | Java, Spring Boot, MySQL, Render | [Live demo](https://mediqueue-1-intj.onrender.com) |
| SchemeSetu – Government Scheme Assistant | Spring Boot, Gemini API | – |
| AgriAssist AI Chatbot (Flowzint Hackathon) | Java, Spring Boot, AI | – |

## Tech Used

- HTML5 and CSS3 (custom properties, grid, flexbox, keyframe animations)
- Vanilla JavaScript (IntersectionObserver, requestAnimationFrame)
- Google Fonts: Bricolage Grotesque and Source Sans 3

## Project Structure

```
.
├── index.html   # the complete portfolio (rename from kalyani-portfolio.html)
└── README.md
```

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/kalyani-jadhav-dev/kalyani-jadhav-dev.github.io.git
   ```
2. Open the folder in VS Code.
3. Open `index.html` in a browser, or use the Live Server extension for auto-reload.

No installation is needed. An internet connection is only required to load the Google Fonts.

## Deploy on GitHub Pages

1. Create a repository named `kalyani-jadhav-dev.github.io`.
2. Upload `index.html` and `README.md` to the `main` branch.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is available at `https://kalyani-jadhav-dev.github.io`.

## Customize

- **Text and links:** open `index.html` and search (`Ctrl + F`) for the text you want to change, such as a project title or a link.
- **Colors:** edit the CSS variables at the top of the `<style>` block (`--accent`, `--navy`, `--bg`, and so on).
- **Photo:** the image is stored as a base64 string in the `<img src="data:image/jpeg;base64,...">` tag. To replace it, convert a new photo to base64 or change `src` to a normal file path such as `photo.jpg`.
- **Typing role line:** edit the `words` array in the script at the bottom of the file.

## Contact

- Email: kalyanijadhav654@gmail.com
- LinkedIn: https://www.linkedin.com/in/kalyani-jadhav-42b591389
- GitHub: https://github.com/kalyani-jadhav-dev
- LeetCode: https://leetcode.com/u/Kalyani-jadhav1/

© 2026 Kalyani Pandit Jadhav
