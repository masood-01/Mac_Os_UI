# macOS Portfolio

A beautiful, interactive macOS-themed portfolio website built with React and Vite. This project mimics the look and feel of macOS with draggable windows, a dock, and interactive components showcasing your projects and profile.

## Features

- **macOS-Like Interface** - Authentic macOS desktop experience with window management
- **Draggable Windows** - Move and interact with windows using `react-rnd`
- **Multiple Apps**:
  - 📝 **Notes** - Display markdown notes
  - 🎵 **Spotify** - Music integration showcase
  - 💻 **CLI** - Interactive terminal emulator
  - 📄 **Resume** - Professional resume viewer
  - 🐙 **Github** - GitHub profile integration
- **Interactive Dock** - Quick access to open applications
- **Navigation Bar** - Responsive navbar with desktop folders
- **Syntax Highlighting** - Beautiful code display with React Syntax Highlighter
- **Responsive Design** - Works on various screen sizes
- **SCSS Styling** - Modern, maintainable styles

## Tech Stack

- **React** 19.2.0 - UI library
- **Vite** 7.3.1 - Build tool and dev server
- **SCSS** - CSS preprocessing
- **react-rnd** 10.5.2 - Draggable and resizable components
- **react-markdown** - Markdown rendering
- **react-syntax-highlighter** - Code highlighting
- **react-console-emulator** - Terminal emulation

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd mac-os
```

2. Install dependencies:
```bash
npm install
```

### Development

Start the development server with hot module replacement:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build

Create an optimized production build:
```bash
npm run build
```

### Preview

Preview the production build locally:
```bash
npm run preview
```

### Linting

Run ESLint to check code quality:
```bash
npm run lint
```

## Project Structure

```
src/
├── App.jsx                 # Main application component
├── Cli.jsx                 # CLI emulator component
├── Spotify.jsx             # Spotify integration
├── app.scss                # Main styles
├── Components/
│   ├── Datetime.jsx        # Date/time display
│   ├── DesktopFolders.jsx  # Desktop folder view
│   ├── Dock.jsx            # Dock navigation
│   ├── Navbar.jsx          # Top navigation bar
│   └── Windows/
│       ├── Macwindow.jsx   # Base window component
│       ├── FileManager.jsx # File manager window
│       ├── Github.jsx      # GitHub profile window
│       ├── Notes.jsx       # Notes window
│       └── Resume.jsx      # Resume window
└── assets/
    └── github.json         # GitHub data
```

## Usage

### Opening Applications

Click the dock icons to open/close different applications. Each application opens in a draggable window that can be moved and resized.

### Customization

- **Edit content**: Modify files in the `Components/Windows/` directory
- **Change colors**: Update SCSS files to customize the color scheme
- **Add new windows**: Create new components in `Components/Windows/` and add them to the state management in `App.jsx`

## Browser Support

Modern browsers supporting ES2020+ (Chrome, Firefox, Safari, Edge)

## License

[Add your license here]

## Author

[Your Name]

## Acknowledgments

- Inspired by macOS design philosophy
- Built with React and modern tooling
- Community libraries: react-rnd, react-markdown, react-syntax-highlighter
