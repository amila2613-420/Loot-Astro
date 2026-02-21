# LootDrop - Gaming Storefront

A premium gaming items storefront built with Astro and Tailwind CSS.

## Project Structure

- `/src/pages/index.astro`: Main landing page
- `/src/layouts/BaseLayout.astro`: Global layout
- `/src/components/*`: Reusable UI components
- `/src/styles/global.css`: Global styles and Tailwind directives

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Build for production:**
   ```bash
   npm run build
   ```

## Deployment on Cloudflare Pages

1. Push this repository to GitHub/GitLab.
2. Log in to the Cloudflare Dashboard and go to **Pages**.
3. Click **Create a project** > **Connect to Git**.
4. Select your repository.
5. Configure the build settings:
   - **Framework preset:** Astro
   - **Build command:** `npm run build`
   - **Output directory:** `dist`
6. Click **Save and Deploy**.

## Tech Stack

- **Framework:** Astro 5.0
- **Styling:** Tailwind CSS
- **Icons:** Lucide React (via lucide-astro)
