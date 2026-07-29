# Contributing to CasaBot

Thank you for your interest in contributing to CasaBot — an open-source AI-powered real estate companion designed to help users track listings, analyze markets, and receive intelligent property alerts.

We welcome contributions of all kinds, including code, documentation, bug reports, feature suggestions, and improvements to data ingestion or AI analysis.

---

## How to Contribute

1. Fork the repository
2. Create a new branch for your feature or fix:
   - Example: `feature/market-analysis-improvement`
3. Make your changes with clear, focused commits
4. Ensure your code follows the project structure and style
5. Submit a pull request with a detailed explanation of your changes

---

## Types of Contributions

We especially welcome contributions in the following areas:

- New listing data sources (MLS integrations, public APIs, etc.)
- Improvements to matching accuracy
- Market analytics enhancements (pricing trends, DOM calculations, etc.)
- AI prompt tuning for real estate Q&A
- Frontend dashboard improvements (charts, UX, filters)
- Performance optimizations for ingestion pipelines
- Documentation improvements

---

## Code Guidelines

- Write clean, readable Python and TypeScript code
- Keep functions modular and reusable
- Avoid tightly coupling AI logic with data ingestion logic
- Use environment variables for all sensitive configuration
- Ensure database queries are optimized for large listing datasets
- Add comments where logic is non-obvious

---

## Testing

Before submitting a pull request:

- Ensure the application runs locally via Docker or development setup
- Test listing ingestion and matching logic
- Validate API endpoints using sample requests
- Confirm no breaking changes to existing workflows

---

## License & Notice Requirements

CasaBot is released under the **GNU Affero General Public License v3.0 or later (AGPL-3.0+)**.   
By contributing to this project, you agree that your contributions will also be released under this license.

Please note the following:

- All contributions must comply with the **AGPL-3.0+** terms.  
- Under **Section 7** of the license, all redistributions, forks, and derivative works must preserve attribution to:  
  **Roxanne Ardary** and **[roxanneardary.com](https://www.roxanneardary.com/)**.  
- CasaBot specificiations are free to use with attribution. A Specification Branding License can be negotiated upon request. [https://roxanneardary.com/casabot/](https://roxanneardary.com/casabot/)  
- The project's `notice.md` file tracks attribution requirements and contributor acknowledgments. Any updates that add contributors or modify attribution must also update `notice.md`.
- When submitting a pull request, ensure all new files maintain proper attribution where applicable.
- Network-deployed versions of CasaBot must remain fully AGPL-3.0+ compliant, including source availability for modifications as required by the license.

For full legal details, refer to the AGPL-3.0+ license and the repository `notice.md`.

---

## Pull Request Checklist

Before submitting your PR, please confirm:

- [ ] Code builds and runs locally
- [ ] Changes are clearly documented
- [ ] No sensitive data or secrets are included
- [ ] Attribution requirements are preserved where applicable
- [ ] Documentation is updated if needed

---

## Communication

Use GitLab issues to:
- Report bugs
- Request features
- Discuss improvements
- Ask implementation questions

---

## Thank You

Your contributions help make CasaBot a more powerful, transparent, and useful tool for home buyers everywhere.

**Open Arsenal Hub**  
[https://gitlab.com/Roxanne_Ardary/open-arsenal-specs](https://gitlab.com/Roxanne_Ardary/open-arsenal-specs) 