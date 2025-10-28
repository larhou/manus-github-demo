# Manus GitHub Demo App

A demonstration application showcasing the seamless integration between **Manus.ai** and **GitHub**. This project illustrates how to create, develop, and deploy web applications from Manus.ai directly to GitHub repositories.

## 🚀 Features

- **AI-Powered Development**: Built entirely using Manus.ai's intelligent development environment
- **GitHub Integration**: Demonstrates GitHub CLI integration for repository management
- **Modern Tech Stack**: React 19 + Tailwind CSS 4 + shadcn/ui components
- **Responsive Design**: Mobile-first approach with beautiful gradient backgrounds
- **Version Control**: Full Git integration with automated deployment workflow

## 📋 What This Demo Shows

This application demonstrates the complete workflow of:

1. **Authentication**: GitHub CLI pre-configured and authenticated in Manus.ai
2. **Development**: Creating a full-featured web application with modern frameworks
3. **Repository Creation**: Using `gh repo create` to initialize a new GitHub repository
4. **Code Deployment**: Pushing code from Manus.ai workspace to GitHub

## 🛠️ Tech Stack

- **Frontend Framework**: React 19
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui
- **Icons**: Lucide React
- **Build Tool**: Vite
- **Package Manager**: pnpm

## 🎯 How It Works

### Step 1: Authenticate GitHub CLI
GitHub CLI is pre-configured in the Manus.ai environment and ready to use immediately.

```bash
gh auth status
```

### Step 2: Create Your Application
Build your web application using Manus.ai's development tools and templates.

### Step 3: Create GitHub Repository
Use GitHub CLI to create a new repository:

```bash
gh repo create manus-github-demo --public --description "Demo application" --confirm
```

### Step 4: Push Your Code
Initialize Git, commit changes, and push to GitHub:

```bash
cd /path/to/project
git remote add github https://github.com/username/repo-name.git
git push github master:main
```

## 🚦 Getting Started

### Prerequisites

- Node.js 22.x or higher
- pnpm package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/larhou/manus-github-demo.git

# Navigate to project directory
cd manus-github-demo

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

The application will be available at `http://localhost:3000`

### Build for Production

```bash
pnpm build
```

## 📁 Project Structure

```
manus-github-demo/
├── client/
│   ├── public/          # Static assets
│   └── src/
│       ├── components/  # Reusable UI components
│       ├── pages/       # Page components
│       ├── contexts/    # React contexts
│       ├── hooks/       # Custom hooks
│       └── lib/         # Utility functions
├── server/              # Server placeholder
├── shared/              # Shared constants
└── package.json
```

## 🎨 Design Highlights

- **Gradient Backgrounds**: Modern slate-based gradient for visual appeal
- **Card-Based Layout**: Clean, organized information presentation
- **Icon Integration**: Lucide React icons for consistent visual language
- **Responsive Grid**: Adaptive layout for all screen sizes
- **Glassmorphism**: Backdrop blur effects for modern UI aesthetics

## 📝 Key Commands

```bash
# Development
pnpm dev              # Start dev server
pnpm build            # Build for production
pnpm preview          # Preview production build

# GitHub CLI
gh auth status        # Check authentication
gh repo list          # List repositories
gh repo create        # Create new repository
gh repo view          # View repository details
```

## 🔗 Links

- **Repository**: [https://github.com/larhou/manus-github-demo](https://github.com/larhou/manus-github-demo)
- **Manus.ai**: [https://manus.ai](https://manus.ai)
- **GitHub CLI**: [https://cli.github.com](https://cli.github.com)

## 📄 License

This project is created for demonstration purposes.

## 🤝 Contributing

This is a demo project showcasing Manus.ai and GitHub integration. Feel free to fork and experiment!

## 💡 About Manus.ai

Manus.ai is an AI-powered development platform that enables rapid application development with intelligent code generation, integrated development tools, and seamless third-party integrations like GitHub.

---

**Built with ❤️ using Manus.ai • Powered by GitHub Integration**
