# Personal Portfolio Website

A modern, responsive personal portfolio website template built with React.js. This project serves as a dynamic showcase for your skills, projects, and professional journey, designed to be easily customizable.

## Badges

![Build Status](https://github.com/nidhibansal3105/myPortfolio/workflows/CI/badge.svg) ![License](https://img.shields.io/badge/License-MIT-blue.svg) ![npm version](https://img.shields.io/badge/npm-v0.1.0-blue.svg) ![Code Coverage](https://img.shields.io/badge/coverage-XX%25-orange.svg)

## Table of Contents

- [Personal Portfolio Website](#personal-portfolio-website)

  - [Badges](#badges)

  - [Table of Contents](#table-of-contents)

  - [Key Features](#key-features)

  - [Architecture Overview](#architecture-overview)

  - [Tech Stack](#tech-stack)

  - [Getting Started](#getting-started)

    - [Prerequisites](#prerequisites)

    - [Installation](#installation)

  - [Configuration](#configuration)

  - [Usage](#usage)

  - [Project Structure](#project-structure)

  - [Scripts](#scripts)

  - [Roadmap](#roadmap)

  - [Contributing](#contributing)

  - [Testing](#testing)

  - [License](#license)

  - [Acknowledgements](#acknowledgements)

## Key Features

-   **Multi-Page Layout**: Navigate through Home, About, Projects, and Resume sections.

-   **Fully Responsive Design**: Optimized for various screen sizes, from mobile to desktop.

-   **Dynamic Typing Effect**: Engaging introduction with a typewriter animation.

-   **Interactive GitHub Calendar**: Displays your coding activity directly on the portfolio.

-   **Integrated PDF Viewer**: Seamlessly view and download your resume.

-   **Customizable Theming**: Easily adjust colors and styles using React-Bootstrap and CSS.

-   **Particle Backgrounds**: Visually appealing animated backgrounds.

## Architecture Overview

This project is a Single-Page Application (SPA) built entirely with React.js and managed by Create React App (`react-scripts`). It follows a component-based architecture, where UI elements and sections are encapsulated into reusable React components (e.g., `Home`, `About`, `Projects`, `Resume`). Navigation between different sections is handled client-side using `react-router-dom`.

The application is designed to be static, meaning it does not require a dedicated backend server for its core functionality. All content, including project details and personal information, is managed directly within the React components. This makes it ideal for deployment on static hosting platforms like Vercel or Netlify.

## Tech Stack


| Area | Tool | Version |
|---|---|---|
|---|---|---|
| Frontend Framework | React.js | 17.0.2 |
| Routing | React Router DOM | 6.2.2 |
|---|---|---|
| UI Library | React Bootstrap | 2.2.1 |
| Styling | CSS3 | N/A |
|---|---|---|
| Build Tool | Create React App (react-scripts) | 5.0.0 |
| Icons | React Icons | 4.8.0 |
|---|---|---|
| PDF Viewer | React-PDF | 5.7.1 |
| GitHub Activity | React GitHub Calendar | 3.2.2 |
|---|---|---|
| Animations | React-TSParticles, Typewriter-Effect, React-Parallax-Tilt | ^1.42.2, ^2.18.2, ^1.7.42 |
| Deployment | Vercel | N/A |
|---|---|---|

## Getting Started

Follow these instructions to set up the project locally for development and testing.

### Prerequisites

Ensure you have the following installed on your machine:

-   [Node.js](https://nodejs.org/en/) (LTS version recommended)

-   [npm](https://www.npmjs.com/get-npm) (comes with Node.js) or [Yarn](https://yarnpkg.com/getting-started/install) or [pnpm](https://pnpm.io/installation)

-   [Git](https://git-scm.com/downloads)

### Installation

1.  **Clone the repository**:

```bash

    git clone https://github.com/nidhibansal3105/myPortfolio.git
    cd myPortfolio

```

2.  **Install dependencies**:

```bash

    npm install
    # or yarn install
    # or pnpm install

```

## Configuration

This project currently does not use explicit environment variables. However, to personalize the portfolio, you will need to modify the hardcoded values within the source code.


| ENV | Description | Example |
|---|---|---|
|---|---|---|
| `REACT_APP_GITHUB_USERNAME` | GitHub username for the activity calendar. | `your-github-username` |
| `REACT_APP_RESUME_PDF_PATH` | Path to your resume PDF file in `src/Assets/`. | `./Assets/Your_Resume.pdf` |
|---|---|---|
| `REACT_APP_YOUR_NAME` | Your name to display on the home page. | `NIDHI BANSAL` |
| `REACT_APP_YOUR_ROLES` | Roles for the typewriter effect. | `Software Developer, Freelancer` |
|---|---|---|

* *To personalize:**

1.  **Update your name and roles**: Modify `src/components/Home/Home.js` and `src/components/Home/Type.js`.
2.  **Update GitHub username**: Change the `username` prop in `src/components/About/Github.js`.
3.  **Replace resume PDF**: Place your resume PDF in `src/Assets/` and update the import path in `src/components/Resume/ResumeNew.js`.
4.  **Update project details**: Modify `src/components/Projects/Projects.js` with your own projects.
5.  **Update social links**: Edit `src/components/Footer.js` and `src/components/Home/Home2.js` with your social media profiles.
6.  **Update About section**: Personalize `src/components/About/AboutCard.js`.

## Usage

To run the application in development mode:

```bash

npm start

# or yarn start

# or pnpm start

```

This command runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser. The page will automatically reload if you make edits.

To build the application for production:

```bash

npm run build

# or yarn build

# or pnpm build

```

This command builds the app for production to the `build` folder. It correctly bundles React in production mode and optimizes the build for the best performance. The build is minified and the filenames include the hashes. Your app is ready to be deployed!

## Project Structure

```

myPortfolio/
├── public/
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
├── src/
│   ├── Assets/
│   │   ├── about.png
│   │   ├── avatar.svg
│   │   ├── home-main.svg
│   │   ├── logo.png
│   │   ├── Projects/
│   │   │   ├── bitsOfCode.png
│   │   │   ├── chatify.png
│   │   │   ├── codeEditor.png
│   │   │   ├── emotion.png
│   │   │   ├── leaf.png
│   │   │   └── suicide.png
│   │   └── Soumyajit_Behera-BIT_MESRA.pdf
│   ├── components/
│   │   ├── About/
│   │   │   ├── About.js
│   │   │   ├── AboutCard.js
│   │   │   ├── Github.js
│   │   │   ├── Techstack.js
│   │   │   └── Toolstack.js
│   │   ├── Footer.js
│   │   ├── Home/
│   │   │   ├── Home.js
│   │   │   ├── Home2.js
│   │   │   └── Type.js
│   │   ├── Navbar.js
│   │   ├── Particle.js
│   │   ├── Pre.js
│   │   ├── Projects/
│   │   │   ├── ProjectCards.js
│   │   │   └── Projects.js
│   │   ├── Resume/
│   │   │


