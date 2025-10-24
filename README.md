# Department of Design - IIT Guwahati

Official website for the Department of Design at Indian Institute of Technology Guwahati.

## Overview

This is a static institutional website showcasing the Department of Design's people, academic programs, research work, news, and events. The site features a modern, responsive design with smooth animations and an intuitive navigation structure.

## Features

### Public-Facing Pages
- **Homepage** - Dynamic hero carousel with latest news and event listings
- **About** - Department information and mission
- **People** - Organized listings of Faculty, Students, Staff, and Alumni
  - Detailed student pages for B.Des and M.Des programs
- **Academics** - Academic program information and curriculum details
- **Work** - Projects and publications showcase with categorized content
- **News & Events** - Latest announcements, achievements, and upcoming events

### Admin Interface
- People management dashboard with add/edit/delete functionality
- Search capabilities for easy content discovery
- Role-based organization (faculty, students, staff, alumni)

### Design Features
- Responsive design that works across all device sizes
- Smooth scroll animations using AOS library
- Sticky navigation with multi-color gradient accent
- Custom typography using Manrope font family
- Interactive carousels and tabbed interfaces

## Technologies Used

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Custom styling with modern features
- **JavaScript** - Interactive functionality
- **Bootstrap 4.2.1** - Responsive framework
- **jQuery 3.3.1** - DOM manipulation
- **AOS (Animate On Scroll)** - Scroll animations

### UI Components
- Ionicons - Icon library
- Google Fonts - Typography (Lato, Karla, Playfair Display)
- Custom Manrope font family (multiple weights)

### Hosting
- **Firebase Hosting** - Deployment platform
- Project ID: `iitg-dod`

## Project Structure

```
dod/
├── index.html              # Homepage
├── about.html              # About the department
├── academics.html          # Academic programs
├── people.html             # People directory
├── people2.html            # Alternative people layout
├── work.html               # Projects & publications
├── news.html               # News & events
├── newss.html              # Alternative news layout
├── admin.html              # Admin dashboard
│
├── css/                    # Stylesheets
│   ├── main.css           # Global styles, navbar, footer
│   ├── home.css           # Homepage styles
│   ├── people.css         # People page styles
│   ├── work.css           # Work page styles
│   ├── academics.css      # Academics page styles
│   ├── about.css          # About page styles
│   └── news.css           # News page styles
│
├── font/                   # Custom fonts
│   └── Manrope-*          # Font files (TTF, WOFF, WOFF2)
│
├── img/                    # Images and assets
│   ├── HomePage_Slide*.jpg # Hero carousel images
│   ├── iitg_logo.png.png  # IIT Guwahati logo
│   ├── logo.svg           # Department logo
│   └── ...                # Other UI assets
│
└── people/                 # Detailed people listings
    ├── people-students-bdes.html  # B.Des students
    └── people-students-mdes.html  # M.Des students
```

## Design System

### Colors
- Red: `#F95F5F`
- Green: `#114F3A`
- Blue: `#005599`
- Purple: `#992697`
- Maroon: `#800015`

### Typography
- **Headings**: Manrope (Regular, Semibold, Bold, Extrabold)
- **Body Text**: Inter UI

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Basic text editor or IDE for development
- Firebase CLI (optional, for deployment)

### Local Development

1. Clone the repository:
```bash
git clone <repository-url>
cd dod
```

2. Open the project in your preferred editor

3. Serve the files using a local web server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js:**
```bash
npx serve
```

**Using PHP:**
```bash
php -S localhost:8000
```

4. Open your browser and navigate to `http://localhost:8000`

### Project Setup

No build process or package installation is required. This is a static website that runs directly in the browser.

## Deployment

### Firebase Hosting

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase (if not already initialized):
```bash
firebase init hosting
```

4. Deploy:
```bash
firebase deploy
```

The site will be deployed to: `https://iitg-dod.web.app` or `https://iitg-dod.firebaseapp.com`

## Development Guidelines

### Adding New Content

**Adding a Person:**
1. Open `admin.html` in the browser
2. Use the admin interface to add new entries
3. Or manually edit the relevant HTML file

**Adding News/Events:**
1. Edit `news.html`
2. Add new entries following the existing structure
3. Update the homepage carousel if needed

**Adding Projects/Publications:**
1. Edit `work.html`
2. Add content in the appropriate tab section

### Modifying Styles

- Global styles: `css/main.css`
- Page-specific styles: `css/[pagename].css`
- Maintain consistent color scheme and typography

### Best Practices

- Keep HTML semantic and accessible
- Test responsiveness across different screen sizes
- Optimize images before adding them
- Maintain consistent naming conventions
- Comment complex JavaScript functionality

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

This is an institutional website for IIT Guwahati's Department of Design. For contributions or updates, please contact the department administration.

## Contact

**Department of Design**
Indian Institute of Technology Guwahati
Guwahati, Assam - 781039, India

For technical issues or updates to the website, please contact the department's web team.

## License

Copyright © Department of Design, IIT Guwahati. All rights reserved.

---

*Built with care for the Department of Design community*
