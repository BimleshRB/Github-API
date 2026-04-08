# 🔍 DevFinder

DevFinder is a sleek and modern web application that allows you to search for any GitHub user and retrieve their profile information instantly. Built with a focus on clean UI and smooth user experience.

![DevFinder Mockup](./public/mockup.png)

## ✨ Features

- 👤 **Instant Search**: Find any GitHub user by their username.
- 🌓 **Mode Toggle**: Seamless switching between Light and Dark themes.
- 📊 **Quick Stats**: At-a-glance view of Repos, Followers, and Following.
- 📍 **Detailed Info**: Displays bio, location, blog, Twitter, and company.
- 📱 **Fully Responsive**: Optimized for all devices from mobile to desktop.
- ⚡ **Optimized Data Fetching**: Powered by TanStack Query for caching and efficient requests.

## 🚀 Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/) (App Router)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Data Fetching**: [TanStack Query](https://tanstack.com/query/latest)
- **Icons**: [React Icons](https://react-icons.github.io/react-icons/)
- **Date Formatting**: [dateformat](https://www.npmjs.com/package/dateformat)

## 🛠️ Getting Started

### Prerequisites

- Node.js 18.x or later
- npm or yarn

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/BimleshRB/Github-API.git
   cd Github-API
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open the app:**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the result.

## 📝 GitHub API Note

This project uses the public GitHub API. Please note that the public API has rate limits:
- Up to 60 requests per hour for unauthenticated requests.
- For higher limits, you would need to implement an OAuth token (optional).

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
