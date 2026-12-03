# 🛒 MiniShop – Mini E-commerce Website

## 1. Project Overview

MiniShop is a collaborative mini e-commerce website designed to provide a simple and user-friendly online shopping experience.

This project is developed by two developers to gain practical experience in web development, version control, GitHub collaboration and professional software development workflows.

**Project Status:** In Development

## 2. Project Objectives

- Develop a functional and responsive e-commerce website.
- Understand Git and GitHub fundamentals.
- Practise branch management and version control.
- Create and manage GitHub issues.
- Create, review and merge pull requests.
- Identify and resolve merge conflicts.
- Practise collaborative software development.
- Test and deploy a web application.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Website functionality |
| JSON | Product data management |
| LocalStorage | Shopping cart persistence |
| Git | Version control |
| GitHub | Repository and collaboration |
| GitHub Pages | Website deployment |
| VS Code | Development environment |

## 4. Planned Features

### Homepage
- [ ] Navigation bar
- [ ] Hero section
- [ ] Featured products
- [ ] Product categories
- [ ] Footer

### Product Management
- [ ] Product catalogue
- [ ] Product details page
- [ ] Product search
- [ ] Category filtering
- [ ] Price sorting

### Shopping Cart
- [ ] Add products to cart
- [ ] Remove products from cart
- [ ] Update product quantities
- [ ] Calculate total price
- [ ] Save cart using LocalStorage

### Checkout
- [ ] Customer information form
- [ ] Delivery information
- [ ] Form validation
- [ ] Order summary
- [ ] Order confirmation

### Additional Features
- [ ] Responsive design
- [ ] Error handling
- [ ] Website testing
- [ ] GitHub Pages deployment

**Note:** This is a learning project. Checkout will be simulated, and no real payments will be processed.

## 5. Project Structure

    mini-ecommerce/
    ├── index.html
    ├── products.html
    ├── product-details.html
    ├── cart.html
    ├── checkout.html
    ├── css/
    │   ├── style.css
    │   └── responsive.css
    ├── js/
    │   ├── products.js
    │   ├── cart.js
    │   ├── search.js
    │   └── checkout.js
    ├── data/
    │   └── products.json
    ├── images/
    ├── README.md
    └── .gitignore

## 6. Getting Started

### Prerequisites

- Git
- Visual Studio Code
- GitHub account
- Modern web browser
- Live Server extension for VS Code

### Installation

1. Clone the repository:

       git clone https://github.com/YOUR-USERNAME/mini-ecommerce.git

2. Navigate to the project directory:

       cd mini-ecommerce

3. Open the project in VS Code:

       code .

4. Open index.html using Live Server once the initial files have been created.

## 7. GitHub Development Workflow

All developers must follow the agreed development workflow.

1. Create a GitHub issue.
2. Assign the issue to a developer.
3. Update the local main branch.
4. Create a new branch.
5. Implement the assigned task.
6. Test the changes.
7. Commit and push the changes.
8. Create a pull request.
9. Request a code review.
10. Resolve review feedback.
11. Merge the approved pull request.
12. Close the associated issue.

## 8. Branch Naming Convention

| Branch Type | Example |
|---|---|
| Main | main |
| Feature | feature/2-homepage |
| Bug fix | fix/8-cart-calculation |
| Documentation | docs/10-update-readme |
| Refactoring | refactor/12-product-logic |
| Testing | test/15-checkout-validation |

Developers must not push directly to the main branch after the initial repository setup.

## 9. Commit Message Convention

| Prefix | Purpose |
|---|---|
| feat: | Introduce a new feature |
| fix: | Fix a bug |
| docs: | Update documentation |
| style: | Formatting changes |
| refactor: | Improve existing code |
| test: | Add or update tests |
| chore: | Maintenance and configuration |

Examples:

    feat: add product catalogue
    fix: resolve cart calculation error
    docs: update installation instructions
    refactor: improve product filtering logic
    test: add checkout validation tests

## 10. Issue Management

Every feature, improvement or bug must be recorded as a GitHub issue.

Each issue should contain:

- Issue title
- Description
- Acceptance criteria
- Assignee
- Relevant labels
- Priority

### Issue Labels

| Label | Purpose |
|---|---|
| enhancement | New feature or improvement |
| bug | Existing functionality error |
| documentation | Documentation updates |
| frontend | User interface development |
| testing | Testing activities |
| high-priority | Urgent development task |
| good first issue | Beginner-friendly task |
| help wanted | Requires assistance |

## 11. Pull Request Guidelines

Every pull request must include:

- Clear and descriptive title
- Summary of changes
- Related GitHub issue
- Testing information
- Screenshots for UI changes, where applicable
- Review request

Use the following keyword to automatically close the related issue when the pull request is merged into the default branch:

    Closes #ISSUE_NUMBER

Pull requests must be reviewed by the other developer before merging.

## 12. Code Review Checklist

- [ ] Code is readable and understandable.
- [ ] Changes meet the issue requirements.
- [ ] Functionality has been tested.
- [ ] No unnecessary files are included.
- [ ] No sensitive information is exposed.
- [ ] Naming conventions are followed.
- [ ] Existing functionality is not broken.
- [ ] Merge conflicts are resolved.

## 13. Team Responsibilities

| Responsibility | Developer 1 | Developer 2 |
|---|---|---|
| Homepage | Primary | Reviewer |
| Product catalogue | Reviewer | Primary |
| Product search | Primary | Reviewer |
| Category filtering | Reviewer | Primary |
| Shopping cart | Primary | Reviewer |
| Quantity management | Reviewer | Primary |
| Checkout interface | Primary | Reviewer |
| Form validation | Reviewer | Primary |
| Testing | Both | Both |
| Documentation | Both | Both |
| Deployment | Both | Both |

## 14. Development Roadmap

| Phase | Description | Status |
|---|---|---|
| Phase 1 | Repository and project setup | Pending |
| Phase 2 | Frontend development | Pending |
| Phase 3 | Product functionality | Pending |
| Phase 4 | Shopping cart | Pending |
| Phase 5 | Checkout functionality | Pending |
| Phase 6 | Testing and bug fixing | Pending |
| Phase 7 | Deployment and release | Pending |

## 15. Definition of Done

A development task is considered complete when:

- All acceptance criteria are satisfied.
- The functionality has been tested.
- The associated pull request has been reviewed and approved.
- Changes have been merged into the main branch.
- The associated GitHub issue has been closed.
- Relevant documentation has been updated.

## 16. Future Improvements

- React frontend
- Node.js and Express backend
- Database integration
- User authentication
- Admin dashboard
- Inventory management
- Order management
- REST API integration
- Automated testing
- CI/CD pipelines

## 17. Contributors

| Developer | GitHub Username |
|---|---|
| Developer 1 | To be updated |
| Developer 2 | To be updated |

## 18. License

Planned license: MIT License. See the LICENSE file once it has been added to the repository.

---

Built collaboratively for learning, improving development skills and understanding real-world software engineering practices.
