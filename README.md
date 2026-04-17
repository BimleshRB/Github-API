<div align="center">
  <img src="./public/mockup.png" alt="DevFinder Banner" width="800">
  <h1>🔍 DevFinder</h1>
  <p><b>A sleek, modern GitHub user search application built with Next.js 14.</b></p>

  [![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-blue?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
  [![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-red?style=for-the-badge&logo=react-query)](https://tanstack.com/query/latest)
</div>

---

## ✨ Overview

**DevFinder** is a professional web application that allows you to search for any GitHub user and retrieve their profile information instantly. It features a clean, responsive UI with both light and dark modes, providing a seamless experience across all devices.

## 🚀 Key Features

- 🔍 **Instant Search**: Quickly find any GitHub user by their username.
- 🌓 **Dynamic Theme**: Seamless switching between Light and Dark modes.
- 📊 **Real-time Stats**: View repositories, followers, and following counts at a glance.
- 📍 **Personal Details**: Displays bio, location, blog, Twitter, and company information.
- 📱 **Mobile First**: Fully responsive design optimized for all screen sizes.
- ⚡ **Performance Optimized**: Uses TanStack Query for efficient data fetching and caching.

## 🛠️ Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/) (App Router)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **State Management**: [TanStack Query (React Query)](https://tanstack.com/query/latest)
- **Icons**: [React Icons](https://react-icons.github.io/react-icons/)
- **Date Utilities**: [dateformat](https://www.npmjs.com/package/dateformat)
- **Language**: [TypeScript](https://www.typescriptlang.org/)

## 📂 Project Structure

```text
.
├── public/              # Static assets and images
├── src/
│   ├── app/             # Next.js App Router components
│   │   ├── components/  # Reusable UI components
│   │   ├── layout.tsx   # Root layout with providers
│   │   └── page.tsx     # Main search page logic
│   └── globals.css      # Tailwind and global styles
├── next.config.js       # Next.js configuration
├── tailwind.config.ts   # Tailwind CSS configuration
└── tsconfig.json        # TypeScript configuration
```

## 🚥 Getting Started

### Prerequisites

- **Node.js**: v18.x or later
- **npm** or **yarn**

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

4. **Explore the app:**
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📝 GitHub API Limits

This project uses the public GitHub REST API. 
- **Unauthenticated requests**: 60 requests per hour.
- **Authenticated requests**: See [GitHub Documentation](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting) for details.

## 🤝 Contributing

Contributions are welcome! If you'd like to improve DevFinder, please follow these steps:
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License.

---
<div align="center">
  Made with ❤️ by <a href="https://github.com/BimleshRB">BimleshRB</a>
</div>
