# Authentication Form with Glass Morphism

A modern, responsive authentication form built with React and Tailwind CSS featuring glass morphism design and smooth animations.

## ✨ Features

- **Glass Morphism Design** - Beautiful translucent UI with backdrop blur effects
- **Responsive Layout** - Works seamlessly across all device sizes
- **Interactive Animations** - Smooth hover effects and transitions
- **Social Login Options** - Google, Apple, and Facebook login buttons
- **Toggle Forms** - Switch between Sign In and Sign Up modes
- **Custom Color Palette** - Dark blue and yellow theme
- **Modern Typography** - Prompt font family for clean aesthetics

## 🚀 Technologies Used

- **React 19** - Modern React with hooks
- **Tailwind CSS 4** - Utility-first CSS framework
- **Vite** - Fast build tool and development server
- **Boxicons** - Icon library for social media icons
- **ESLint** - Code linting and formatting

## 🎨 Design Features

- Custom blue gradient background (`#000814`, `#001d3d`, `#003566`)
- Yellow accent colors (`#ffc300`, `#ffd60a`, `#ffe345`)
- Animated floating orbs with pulse effects
- Glass morphism card with backdrop blur
- Smooth form transitions and hover states

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/avijit-wd/auth-form-tw.git
cd auth-form-tw
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173) in your browser

## 🛠️ Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🎯 Project Structure

```
auth-form-tw/
├── src/
│   ├── components/
│   │   └── SignInSignUp.jsx    # Main authentication component
│   ├── App.jsx                 # Root component
│   ├── main.jsx               # Entry point
│   └── index.css              # Global styles and Tailwind config
├── index.html                 # HTML template
├── package.json               # Dependencies and scripts
├── vite.config.js            # Vite configuration
└── eslint.config.js          # ESLint configuration
```

## 🌟 Key Components

### SignInSignUp Component
- Toggleable Sign In/Sign Up forms
- Glass morphism design with custom styling
- Social login integration
- Responsive form validation ready
- Smooth animations and transitions

## 🎨 Customization

The project uses custom Tailwind theme colors defined in `src/index.css`:

```css
@theme {
  --blue-950: #000814;
  --blue-900: #001d3d;
  --blue-800: #003566;
  --yellow-500: #ffc300;
  --yellow-400: #ffd60a;
  --yellow-300: #ffe345;
}
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Design inspiration from modern glass morphism trends
- Icons provided by [Boxicons](https://boxicons.com/)
- Fonts by [Google Fonts](https://fonts.google.com/)