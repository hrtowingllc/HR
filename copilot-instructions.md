# Copilot Instructions for HOOK'er Recovery & Towing LLC Website

## Project Overview
- This project is a static website for HOOK'er Recovery & Towing LLC.
- The color scheme is blue and chrome, with a bold, block "HR" logo (HR Towing).
- Services: roadside assistance, towing, shipping containers (on request), and small shed transport.
- Address: Von Ormy 78073. Service area: San Antonio and surrounding area.

## Architecture & Structure
- Use a simple, maintainable structure: HTML, CSS, and optionally JavaScript (no backend required).
- All content should be in English and easy to update.
- Place all website files in the project root or a `public/` directory if needed.
- Use semantic HTML5 for structure and accessibility.
- Use CSS variables for primary (blue) and accent (chrome/silver) colors.
- Logo: Render "HR" as a single block element, styled with chrome effect and blue outline.

## Developer Workflows
- No build step required; site should run as static files.
- To preview, open `index.html` in a browser.
- No external dependencies unless required for visual effects (prefer pure CSS/JS).
- If using images or icons, use SVG or PNG. Place in an `assets/` folder.

## Project-Specific Conventions
- Use consistent blue (#1976d2 or similar) and chrome/silver (#b0b0b0 or gradient) throughout.
- Navigation should be simple: Home, Services, Contact.
- List services clearly with icons or visual separation.
- Address and service area must be prominent on the homepage.
- Add a call-to-action (CTA) for requesting shipping containers or shed transport.

## Key Files & Directories
- `index.html`: Main entry point, contains all primary content.
- `style.css`: All custom styles, including color scheme and logo effects.
- `assets/`: (Optional) For images, icons, or SVGs.
- `.github/copilot-instructions.md`: This file.

## Example Patterns
- Example service listing:
  ```html
  <section class="services">
    <div class="service">
      <h3>Roadside Assistance</h3>
      <p>Fast, reliable help when you need it most.</p>
    </div>
    <!-- ...other services... -->
  </section>
  ```
- Example color usage in CSS:
  ```css
  :root {
    --primary-blue: #1976d2;
    --chrome: linear-gradient(90deg, #b0b0b0 0%, #e0e0e0 100%);
  }
  body { background: var(--primary-blue); }
  .logo-hr { background: var(--chrome); color: var(--primary-blue); }
  ```

## Integration Points
- No backend or API integration required.
- If adding forms, use `mailto:` or a simple form handler service.

---

**For AI agents:**
- Follow the above conventions and structure for all new features or updates.
- Reference this file and `README.md` for project-specific guidance.
- Ask for clarification if requirements are ambiguous or missing.
