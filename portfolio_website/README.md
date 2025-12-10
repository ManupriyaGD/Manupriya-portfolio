# Manupriya G D - Personal Portfolio Website

A modern, responsive personal portfolio website built with Python Flask backend and HTML/CSS/JavaScript frontend.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Contact Form**: Functional contact form that saves messages to SQLite database
- **Multiple Pages**: Home, About, Skills, Projects, Certifications, and Contact
- **Fast Loading**: Optimized for performance
- **SEO Friendly**: Proper meta tags and semantic HTML

## Tech Stack

### Backend
- Python 3.7+
- Flask 2.3.3
- SQLite Database

### Frontend
- HTML5
- CSS3 (with Flexbox and Grid)
- JavaScript (ES6+)
- Font Awesome Icons

## Project Structure

```
portfolio_website/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── contacts.db           # SQLite database (created automatically)
├── README.md             # This file
├── static/
│   ├── css/
│   │   └── style.css     # Main stylesheet
│   ├── js/
│   │   └── script.js     # JavaScript functionality
│   └── images/           # Image assets (add your photos here)
└── templates/
    ├── base.html         # Base template
    ├── index.html        # Home page
    ├── about.html        # About page
    ├── skills.html       # Skills page
    ├── projects.html     # Projects page
    ├── certifications.html # Certifications page
    └── contact.html      # Contact page
```

## Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Step 1: Navigate to Project Directory
```bash
cd portfolio_website
```

### Step 2: Create Virtual Environment (Recommended)
```bash
python -m venv venv
```

### Step 3: Activate Virtual Environment
**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 5: Run the Application
```bash
python app.py
```

### Step 6: Open in Browser
Open your web browser and go to: `http://127.0.0.1:5000`

## Usage

1. **Home Page**: Introduction and quick overview
2. **About Page**: Personal information and career objective
3. **Skills Page**: Technical skills and expertise
4. **Projects Page**: Showcase of development projects
5. **Certifications Page**: Training and certifications
6. **Contact Page**: Contact form and information

## Customization

### Adding Your Photo
1. Add your photo to `static/images/` folder
2. Update the image references in HTML templates

### Modifying Content
- Edit HTML templates in the `templates/` folder
- Update personal information in the templates
- Modify styling in `static/css/style.css`

### Database
- Contact form submissions are stored in `contacts.db`
- To view messages, you can use any SQLite browser or add an admin panel

## Deployment Options

### Local Development
- Use the built-in Flask development server (already configured)

### Production Deployment
- **Heroku**: Add `Procfile` and deploy
- **PythonAnywhere**: Upload files and configure WSGI
- **DigitalOcean**: Use App Platform or Droplets
- **AWS**: Use Elastic Beanstalk or EC2

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance Features

- Optimized CSS and JavaScript
- Responsive images
- Smooth scrolling animations
- Fast loading times
- Mobile-first design

## Security Features

- Form validation (client and server-side)
- SQL injection protection
- XSS protection
- CSRF protection (Flask built-in)

## Contributing

This is a personal portfolio project. Feel free to fork and customize for your own use.

## License

This project is open source and available under the MIT License.

## Contact

- **Name**: Manupriya G D
- **Email**: manupriyagd@gmail.com
- **Phone**: +91 6360715442
- **LinkedIn**: https://www.linkedin.com/in/manupriya-g-d-374a03262

---

**Note**: Remember to update the secret key in `app.py` before deploying to production!