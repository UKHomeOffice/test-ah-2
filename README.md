# Core Cloud Tenant Repository Template

Welcome! This repository serves as a **template** for creating tenant-specific repositories in our platform. Follow the steps below to initialize and customize your own repository using this template.

---

## 🚀 Getting Started

To create a new repository using this template:

1. Click the **"Use this template"** button at the top of this page.
2. Name your repository using the format agreed within your team
3. Set the visibility (preferably **Private**).
4. Click **"Create repository from template"**.

---

## 🔧 Post-Creation Customization

Once your repository is created, perform the following setup steps:

1. **Update `README.md`**  
   Replace this file with details specific to your tenant/project.

2. **Replace Placeholder Values**  
   Search for and replace all instances of `{{placeholder}}` with actual values (e.g., tenant names, URLs, IDs, etc.).

3. **Review `CODEOWNERS`**  
   Update the `CODEOWNERS` file to reflect the correct team members responsible for this repository.

4. **Set Repository Settings**  
   Configure these settings under **Settings > Branches**:
   - Enable branch protection rules (e.g., require PR reviews)
   - Configure required reviewers
   - Set merge policies (e.g., allow squash merges only)

## 🤝 Contribution Workflow

### Pull Requests
We recommend using our [Pull Request Template](.github/pull_request_template.md) when submitting changes. Please:

1. Reference the Ticket in your PR 
3. Keep PRs focused on a single change
4. Include clear descriptions and screenshots if applicable

### Issues
Please use our [Issue Templates](.github/ISSUE_TEMPLATE/) when reporting problems or requesting features:
- For bugs: Use "Bug Report" template
- For enhancements: Use "Feature Request" template
- Include as much relevant information as possible

## 🔄 Dependency Management with Dependabot

This repository includes Dependabot configuration to:
- Automatically check for dependency updates
- Create PRs for security updates (critical/high severity)
- Weekly version updates for other dependencies

To use Dependabot effectively:
1. Review Dependabot PRs promptly
2. Test dependency updates in a non-production environment first
3. Check the [Dependabot documentation](https://docs.github.com/en/code-security/dependabot) for more options

Configuration files:
- `.github/dependabot.yml` - Update frequency and package ecosystems
