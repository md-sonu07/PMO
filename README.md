# Management Theory & MCQ App

A responsive, browser-based study application for management theory. The app presents management concepts in an easy-to-navigate topic view and includes topic-specific multiple-choice quizzes for practice.

## Features

- Study theory organized into clearly labeled topics
- Desktop topic sidebar and mobile off-canvas topic menu
- Topic-specific multiple-choice quizzes
- Randomized questions and answer options
- Immediate answer feedback and quiz scores
- Responsive interface for desktop and mobile screens
- Feedback and app information sections

## Topics

- Introduction & Nature
- Administration vs. Management
- Levels of Management
- Evolution: Classical Theory
- Evolution: Neoclassical Theory
- Evolution: Modern Theories
- Management Functions
- Planning
- Organization
- Key Organizing Concepts
- Staffing
- Directing
- Controlling
- Social Responsibility of Business

The project also includes Feedback & Report Issues and About This App sections.

## Tech Stack

- HTML5
- CSS
- JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (loaded via CDN)
- [Font Awesome](https://fontawesome.com/) (loaded via CDN)
- [Google Fonts - Inter](https://fonts.google.com/specimen/Inter)

No build system or package installation is required.

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/md-sonu07/PMO.git
   cd PMO
   ```

2. Open `index.html` directly in a browser, or serve the project locally:

   ```bash
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

## Project Structure

```text
PMO/
├── index.html  # Application layout, content, quiz data, and behavior
└── README.md   # Project documentation
```

## Internet/CDN Requirements

The application loads Tailwind CSS, Font Awesome, and Inter from external CDNs. An internet connection is needed for those styles and icons to display as intended. Core HTML, theory content, and quiz JavaScript are included in `index.html`.

## Author

**Md Sonu**

- GitHub: [md-sonu07](https://github.com/md-sonu07/)
- LinkedIn: [Md Sonu](https://www.linkedin.com/in/md-sonu-b369a632a/)

## License

No license file is currently included in this repository. All rights remain with the repository owner unless a license is added.
