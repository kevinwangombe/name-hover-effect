# Bouncing Letters Name Hover Effect

A simple and engaging HTML/CSS/JavaScript project that creates an interactive bouncing letter animation effect when hovering over a name.

## 🎯 Features

- **Bouncing Animation**: Each letter animates with a playful bounce effect on hover
- **Color Change**: Letters change from green to white on hover for enhanced visual feedback
- **Responsive Design**: Clean layout with centered positioning
- **Smooth Animations**: CSS keyframe animations with precise timing control


## 🛠️ Technologies Used

- **HTML5**: Semantic structure
- **CSS3**: Animations, keyframes, and styling
- **JavaScript**: Event handling for hover interactions

## 🎨 Design Details

- **Background**: Solid black (#000000)
- **Text Color**: 
  - Default: Green (#318D45)
  - Hover: Light gray (whitesmoke)
- **Font**: Sans-serif, 110px size
- **Animation**: Custom bounce effect with scale transformations

## 🔧 Animation Keyframes

The bounce animation includes:
- **40-45%**: Vertical squash effect (scale: 1.75, 0.65)
- **70%**: Moderate bounce (scale: 1.25, 0.75)
- **90%**: Subtle bounce (scale: 1.15, 0.85)
- **Default**: Normal scale (1, 1)

## 🚀 How to Use

1. Clone or download the project files
2. Ensure all files maintain the same directory structure
3. Open `index.html` in any modern web browser
4. Hover over any letter in "Kevin Wang'ombe" to see the animation

## ✨ Customization

To modify the name or text:
1. Edit the `<span>` elements in `index.html`
2. Adjust letter spacing or font size in `style.css`
3. Modify animation parameters in the `@keyframes bounce` section

To change colors:
1. Update the `color` property in `h1` selector for default color
2. Update the `color` property in `.bouncing-letters span:hover` for hover color
3. Change `background-color` in `body` selector for background

## 📝 Notes

- The animation triggers individually on each letter
- Animation duration: 1 second per hover
- Linear timing function for consistent speed
- Animation plays only once per hover event

## 🌐 Browser Compatibility

Compatible with all modern browsers that support:
- CSS3 Animations
- CSS3 Transforms
- JavaScript ES6+

## 📄 License

This project is open-source and available for personal and educational use.

## 👨‍💻 Author

Created as a demonstration of CSS animations and interactive web effects.

---

*Feel free to modify and experiment with different animation values to create your own unique effects!*
