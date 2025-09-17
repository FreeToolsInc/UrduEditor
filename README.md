(cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF'
diff --git a/deploy/README.md b/deploy/README.md
--- a/deploy/README.md
+++ b/deploy/README.md
@@ -0,0 +1,234 @@
+# Urdu Text Editor - FreeToolsInc
+
+A professional-grade Urdu text editor web application designed for writers, students, teachers, and professionals who use the Urdu language. The app supports both Roman Urdu to Urdu character mapping and standard English typing, with automatic layout switching between RTL (Urdu) and LTR (English) modes.
+
+## 🚀 Features
+
+### Core Functionality
+- ✅ **Right-to-Left (RTL) layout** for Urdu text
+- ✅ **Left-to-Right (LTR) layout** for English text
+- ✅ **Language Toggle** - Switch between Urdu and English typing modes
+- ✅ **Real-time Roman Urdu → Urdu character mapping**
+- ✅ **Urdu Dictionary** with word suggestions and autocomplete
+- ✅ **Fully responsive** design for mobile and desktop
+- ✅ **Built with free and open-source technologies**
+
+### Smart Typing Features
+- **Language Toggle**: Clear toggle switch between Urdu and English modes
+- **Roman Urdu Mapping**: Comprehensive character mapping system
+- **Word Suggestions**: Context-aware Urdu word predictions
+- **Autocomplete**: Smart suggestions for partially typed words
+- **User History**: Learns from your typing patterns
+
+### Text Editor Features
+- **Rich Text Formatting**: Bold, italic, underline, strikethrough
+- **Font Controls**: Multiple Urdu fonts (Noto Nastaliq, Jameel Noori, Mehr)
+- **Text Alignment**: Right (Urdu), left (English), center, justify
+- **Lists**: Bullet and numbered lists
+- **Headers**: H1-H6 support
+- **Color Support**: Font and background colors
+
+### File Operations
+- **Open Files**: TXT, HTML, JSON support
+- **Save Files**: Manual save + auto-save (every 30s)
+- **Export Options**: PDF, DOCX, TXT, HTML
+- **Recent Files**: Quick access to recently opened files
+- **Local Storage**: Automatic backup to browser storage
+
+### Advanced Features
+- **Undo/Redo**: Deep history with 50+ undo steps
+- **Zoom Control**: 50% to 200% zoom with slider
+- **Document Statistics**: Live word count, character count, page count
+- **Search & Replace**: Urdu-aware search functionality
+- **Keyboard Shortcuts**: Full keyboard support
+- **Mobile Optimized**: Touch-friendly interface
+
+## 🛠️ Technical Stack
+
+- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
+- **Styling**: Tailwind CSS
+- **Fonts**: Google Fonts (Noto Nastaliq Urdu, Inter)
+- **Libraries**: 
+  - jsPDF for PDF export
+  - html-docx-js for DOCX export
+- **Storage**: LocalStorage for data persistence
+- **No Backend Required**: Fully client-side application
+
+## 📁 Project Structure
+
+```
+urdu-text-editor/
+├── index.html              # Main HTML file
+├── styles.css              # Custom CSS styles
+├── urdu-mapping.js         # Roman Urdu to Urdu character mapping
+├── urdu-dictionary.js      # Urdu dictionary and word suggestions
+├── editor.js               # Main text editor functionality
+├── app.js                  # Application controller and coordination
+└── README.md               # This file
+```
+
+## 🚀 Quick Start
+
+### Option 1: Direct File Opening
+1. Download all files to a folder
+2. Open `index.html` in any modern web browser
+3. Start typing in Urdu or English!
+
+### Option 2: Local Server (Recommended)
+1. Download all files to a folder
+2. Start a local web server:
+   ```bash
+   # Using Python 3
+   python -m http.server 8000
+   
+   # Using Node.js (if you have http-server installed)
+   npx http-server
+   
+   # Using PHP
+   php -S localhost:8000
+   ```
+3. Open `http://localhost:8000` in your browser
+
+### Option 3: Deploy to Web Server
+1. Upload all files to your web server
+2. Ensure the server supports HTML5 and modern JavaScript
+3. Access via your domain
+
+## 🎯 Usage Guide
+
+### Language Switching
+- Click the language toggle button in the header
+- Or use keyboard shortcut: `Alt + L`
+- The editor automatically switches between RTL (Urdu) and LTR (English) layouts
+
+### Roman Urdu Typing
+- Switch to Urdu mode
+- Type using Roman characters (e.g., "salam" becomes "سلام")
+- The system automatically converts Roman Urdu to Urdu characters
+- Get word suggestions as you type
+
+### Text Formatting
+- Use the toolbar buttons for bold, italic, underline, strikethrough
+- Select font family and size from dropdowns
+- Use alignment buttons for text alignment
+- Create bullet and numbered lists
+
+### File Operations
+- **New**: Create a new document (`Ctrl + N`)
+- **Open**: Open existing files (`Ctrl + O`)
+- **Save**: Save current document (`Ctrl + S`)
+- **Export**: Export to PDF or DOCX formats
+
+### Keyboard Shortcuts
+- `Ctrl + N`: New document
+- `Ctrl + O`: Open file
+- `Ctrl + S`: Save file
+- `Ctrl + Z`: Undo
+- `Ctrl + Y` or `Ctrl + Shift + Z`: Redo
+- `Ctrl + B`: Bold
+- `Ctrl + I`: Italic
+- `Ctrl + U`: Underline
+- `Alt + L`: Toggle language
+- `Ctrl + 1/2/3`: Zoom levels
+- `Ctrl + 0`: Reset zoom
+
+## 🔧 Customization
+
+### Adding New Urdu Words
+Edit `urdu-dictionary.js` and add new words to the `dictionary` object:
+
+```javascript
+'dictionary': {
+    'your_word': ['roman_equivalent', 'english_meaning'],
+    // ... existing words
+}
+```
+
+### Modifying Character Mapping
+Edit `urdu-mapping.js` and update the `mapping` object:
+
+```javascript
+'mapping': {
+    'your_key': 'urdu_character',
+    // ... existing mappings
+}
+```
+
+### Styling Changes
+Modify `styles.css` to customize the appearance:
+
+```css
+/* Custom styles */
+.urdu-text {
+    font-family: 'Your Custom Font', serif;
+    /* ... other styles */
+}
+```
+
+## 🌐 Browser Support
+
+- **Chrome**: 60+ (Recommended)
+- **Firefox**: 55+
+- **Safari**: 12+
+- **Edge**: 79+
+- **Mobile Browsers**: iOS Safari 12+, Chrome Mobile 60+
+
+## 📱 Mobile Features
+
+- Touch-optimized interface
+- Responsive design for all screen sizes
+- Mobile-friendly toolbar
+- Swipe gestures for navigation
+- Virtual keyboard support
+
+## 🔒 Privacy & Security
+
+- **No Data Collection**: All data stays in your browser
+- **Local Storage**: Files saved locally, not uploaded anywhere
+- **No Tracking**: No analytics or tracking scripts
+- **Offline Capable**: Works without internet connection
+
+## 🐛 Troubleshooting
+
+### Common Issues
+
+1. **Fonts not loading**: Ensure internet connection for Google Fonts
+2. **Export not working**: Check browser console for errors
+3. **Suggestions not showing**: Verify Urdu mode is enabled
+4. **Layout issues**: Clear browser cache and reload
+
+### Browser Console
+Open browser developer tools (F12) to see any error messages.
+
+## 🤝 Contributing
+
+This is an open-source project. Feel free to:
+- Report bugs
+- Suggest new features
+- Submit pull requests
+- Improve documentation
+
+## 📄 License
+
+This project is released under the MIT License. See LICENSE file for details.
+
+## 🙏 Acknowledgments
+
+- **Google Fonts** for Noto Nastaliq Urdu font
+- **Tailwind CSS** for utility-first CSS framework
+- **jsPDF** for PDF export functionality
+- **html-docx-js** for DOCX export functionality
+- **Urdu language community** for inspiration and feedback
+
+## 📞 Support
+
+For support, bug reports, or feature requests:
+- Create an issue on the project repository
+- Contact FreeToolsInc support
+- Check the documentation for common solutions
+
+---
+
+**FreeToolsInc** - Making Urdu text editing accessible and powerful for everyone.
+
+*Built with ❤️ for the Urdu language community*
EOF
)
