# Best Family Party

![Family](public/Family1.png)
![Family](public/Family2.png)
A modern family celebration planning website built with Astro and TailwindCSS. Discover inspiration and ideas for weddings, birthdays, gender reveals, anniversaries, and other family gatherings.

## ✨ Features

- **Responsive Design**: Optimized for all devices with TailwindCSS
- **Content Management**: Markdown-based blog posts organized by categories
- **SEO Optimized**: Meta tags and structured data for better search visibility
- **Fast Performance**: Built with Astro for lightning-fast loading
- **Modern UI**: Beautiful gradient designs and smooth animations

## 🚀 Project Structure

```text
/
├── public/
│   ├── favicon.svg
│   └── manifest.json
├── src/
│   ├── components/
│   │   ├── BlogCard.astro
│   │   ├── CategoryCard.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   └── Hero.astro
│   ├── content/
│   │   └── posts/           # Blog posts in Markdown
│   ├── layouts/
│   │   ├── BaseLayout.astro
│   │   └── Layout.astro
│   └── pages/
│       ├── [...slug].astro  # Dynamic routes for content
│       ├── about.astro
│       ├── blog.astro
│       ├── contact.astro
│       └── index.astro
└── package.json
```

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 📝 Content Categories

The website features content organized into the following categories:

- **Weddings**: Wedding planning tips, decoration ideas, and themes
- **Birthdays**: Birthday party ideas for all ages with creative decorations
- **Gender Reveals**: Creative and memorable gender reveal party concepts
- **Anniversaries**: Romantic anniversary celebration ideas and elegant themes

## 🚀 Getting Started

1. Clone the repository
2. Install dependencies: `npm install`
3. Start the development server: `npm run dev`
4. Open [http://localhost:4321](http://localhost:4321) in your browser

## 📚 Tech Stack

- **Framework**: [Astro](https://astro.build)
- **Styling**: [TailwindCSS](https://tailwindcss.com)
- **Typography**: [@tailwindcss/typography](https://tailwindcss.com/docs/typography-plugin)
- **Content**: Markdown with frontmatter
- **Deployment**: Ready for static hosting

## 👀 Want to learn more?

Feel free to check [Astro documentation](https://docs.astro.build) to learn more about the framework powering this website.
