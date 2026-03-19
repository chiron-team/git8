# TEst

A modern, production-ready HTML project with best practices and optimal structure.

## Features

- Clean, semantic HTML5 structure
- Responsive design with mobile-first approach
- CSS organization with custom properties
- Performance optimized
- SEO-friendly meta tags
- Accessibility compliant
- Progressive Web App ready

## Project Structure

```
.
├── index.html              # Main HTML file
├── css/
│   ├── styles.css         # Main stylesheet
│   ├── reset.css          # CSS reset/normalize
│   └── variables.css      # CSS custom properties
├── js/
│   └── main.js            # Main JavaScript file
├── assets/
│   ├── images/            # Image assets
│   ├── fonts/             # Custom fonts
│   └── icons/             # Icon files
├── manifest.json          # PWA manifest
├── robots.txt             # Search engine directives
├── sitemap.xml            # Site map for SEO
├── .gitignore             # Git ignore rules
├── .editorconfig          # Editor configuration
└── README.md              # This file
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Running the Project

#### Option 1: Direct File Access
Simply open `index.html` in your web browser.

#### Option 2: Using Python (Recommended)
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then navigate to `http://localhost:8000`

#### Option 3: Using Node.js
```bash
# Install serve globally (one time)
npm install -g serve

# Run the server
serve .
```

#### Option 4: Using PHP
```bash
php -S localhost:8000
```

#### Option 5: Using VS Code
Install the "Live Server" extension and click "Go Live"

## Development

### Best Practices

- Use semantic HTML5 elements
- Maintain accessibility standards (WCAG 2.1)
- Keep CSS modular and organized
- Optimize images before adding to assets
- Test across multiple browsers and devices
- Validate HTML using W3C validator

### Code Style

- Use 2 spaces for indentation
- Use lowercase for HTML tags and attributes
- Use kebab-case for CSS classes
- Use camelCase for JavaScript variables
- Always close tags properly
- Include alt text for images

## Browser Support

- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Edge (latest 2 versions)

## Performance

- Minify CSS and JavaScript for production
- Optimize and compress images
- Use lazy loading for images
- Implement caching strategies
- Consider using a CDN for assets

## SEO

- Update meta tags in index.html
- Customize robots.txt for your needs
- Generate and update sitemap.xml
- Use semantic HTML for better indexing
- Implement structured data where appropriate

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
