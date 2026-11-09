# Ajai Selvaraj - Developer Portfolio

Official portfolio of **Ajai Selvaraj — Software Engineer & AI Systems Developer**.

Website: [https://ajaiselvaraj.me/](https://ajaiselvaraj.me/)

## Features

-   **Portrait Hero**: Three-column introduction with the original portrait, glass effects and gold halo.
-   **Smooth Scrolling**: Premium scroll experience with Lenis.
-   **Advanced Animations**: Scroll-triggered and hover animations powered by Framer Motion.
-   **Glassmorphism Design**: Modern UI with glass effects and subtle gradients.
-   **Responsive**: Fully optimized for all devices (Mobile, Tablet, Desktop).
-   **Custom Cursor**: Interactive cursor follower for a premium feel.
-   **SEO Optimized**: Semantic HTML and meta tags.

## Tech Stack

-   **Frontend**: React, TypeScript, Vite
-   **Styling**: Tailwind CSS
-   **Animations**: Framer Motion, GSAP
-   **3D**: Three.js, React Three Fiber, Dreis
-   **Scrolling**: Lenis
-   **Icons**: Lucide React

## Getting Started

### Prerequisites

-   Node.js (v18 or higher recommended)
-   npm or yarn

### Installation

1.  **Clone the repository** (if applicable) or download the source code.

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Run the development server**:
    ```bash
    npm run dev
    ```

4.  Open your browser and navigate to `http://localhost:5173`.

## Customization

-   **Personal Details**: Edit `src/components/Hero.tsx` and `src/components/About.tsx`.
-   **Projects**: Update `src/data/projectsData.ts`.
-   **Experience/Skills**: Modify `src/components/Skills.tsx`.
-   **Services**: Update `src/components/Services.tsx`.
-   **Contact Email**: Update the email in `src/components/Contact.tsx`.

## Deployment

### Existing production hosting

The canonical website is https://ajaiselvaraj.me/. Live response headers checked on 9 November 2026 identify Vercel. HTTP redirects to HTTPS; the www host timed out during verification. Check its domain redirect in the existing Vercel project before release.

Keep the current provider and DNS. The root CNAME records the domain for the repository's GitHub Pages history; no Pages workflow is tracked. Do not enable a second deployment or move CNAME as part of this SEO update.

Pushing a connected branch may trigger Vercel deployment. Push and deployment require the owner's explicit approval.

### Build for Production

To create a production build manually:

```bash
npm run build
```

The output will be in the `dist` folder.

## License

This project is open-source and available under the MIT License.

## Personal brand and search maintenance

- Keep the full name and designation consistent across GitHub, LinkedIn, Instagram and X. Set each profile website field and the GitHub repository About website to https://ajaiselvaraj.me/.
- Keep the existing Search Console verification token in index.html.
- After approved deployment, submit https://ajaiselvaraj.me/sitemap.xml in Google Search Console, inspect the homepage live, and request indexing. Check the rendered page and selected canonical.
- Validate the deployed JSON-LD with Google Rich Results Test and Schema.org Validator. Monitor Page indexing, Search performance and Image search over time.
- The sitemap contains only the homepage: section anchors and case-study dialogs are not separate indexable pages. Update lastmod only when published content actually changes.
- Metadata uses the existing professional JPG; the transparent PNG remains in the hero.
- Rankings, indexing, social-profile visibility and a Knowledge Panel are not guaranteed.

Validation commands: `npm run build`, `npm run lint`.
