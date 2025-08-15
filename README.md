# Court Reserve API Documentation

This repository contains the comprehensive documentation for the Court Reserve API, built with [Mintlify](https://mintlify.com).

## 🚀 Getting Started

### Prerequisites

- Node.js 16+
- npm or yarn
- Mintlify CLI

### Installation

1. Install the Mintlify CLI:

```bash
npm i -g mintlify
```

2. Clone this repository:

```bash
git clone <repository-url>
cd cr-docs
```

3. Start the development server:

```bash
mintlify dev
```

The documentation will be available at `http://localhost:3000`.

## 📁 Project Structure

```
cr-docs/
├── mint.json                 # Mintlify configuration
├── openapi.json             # OpenAPI specification
├── introduction.mdx         # Homepage content
├── quickstart.mdx           # Quick start guide
├── authentication.mdx       # Authentication guide
├── essentials/              # Essential concepts
│   ├── common-patterns.mdx
│   ├── error-handling.mdx
│   └── rate-limits.mdx
├── api-reference/           # API endpoint documentation
│   ├── introduction.mdx
│   ├── membership-types/
│   ├── members/
│   ├── families/
│   ├── events/
│   ├── reservations/
│   ├── reports/
│   └── website/
├── guides/                  # Practical guides
│   ├── member-management.mdx
│   ├── event-management.mdx
│   ├── reservation-management.mdx
│   └── reporting-analytics.mdx
├── images/                  # Static images
└── logo/                   # Logo assets
```

## 🛠️ Development

### Adding New Content

1. **API Endpoints**: Add new endpoint documentation in the appropriate `api-reference/` subdirectory
2. **Guides**: Create new guide files in the `guides/` directory
3. **Navigation**: Update `mint.json` to include new pages in the navigation

### Content Guidelines

- Use clear, descriptive titles
- Include practical code examples in multiple languages
- Add parameter descriptions and response examples
- Follow the established MDX structure and components

### Available Components

The documentation uses Mintlify's built-in components:

- `<Card>` and `<CardGroup>` for feature highlights
- `<CodeGroup>` for multi-language code examples
- `<ParamField>` and `<ResponseField>` for API documentation
- `<Warning>`, `<Note>`, `<Tip>` for callouts
- `<Steps>` for sequential instructions
- `<Tabs>` and `<Tab>` for tabbed content

## 📝 Writing Guidelines

### Code Examples

Always provide examples in multiple languages:

````mdx
<CodeGroup>
```bash cURL
curl -X GET "https://api.courtreserve.com/api/v1/member/get" \
  -H "Authorization: Basic {credentials}"
````

```javascript JavaScript
const response = await fetch("https://api.courtreserve.com/api/v1/member/get", {
  headers: { Authorization: `Basic ${credentials}` },
});
```

```python Python
response = requests.get('https://api.courtreserve.com/api/v1/member/get',
                       headers={'Authorization': f'Basic {credentials}'})
```

</CodeGroup>
```

### API Documentation

Follow this structure for API endpoints:

```mdx
---
title: "Endpoint Name"
api: "METHOD https://api.courtreserve.com/endpoint"
description: "Brief description of what the endpoint does"
---

## Overview

Detailed explanation...

## Parameters

<ParamField query="param" type="string" required>
  Parameter description
</ParamField>

## Response

<ResponseField name="field" type="string">
  Response field description
</ResponseField>

## Examples

<CodeGroup>...code examples...</CodeGroup>
```

## 🚀 Deployment

### Mintlify Hosting

1. Connect your repository to Mintlify
2. Configure your custom domain (optional)
3. Deploy automatically on push to main branch

### Self-Hosting

1. Build the static site:

```bash
mintlify build
```

2. Deploy the generated files to your hosting provider

## 🔧 Configuration

Key configuration options in `mint.json`:

- **Navigation**: Define the documentation structure
- **Branding**: Colors, logos, and styling
- **API Settings**: Base URL and authentication
- **Integrations**: Analytics, support widgets, etc.

## 📊 Analytics

The documentation includes analytics integration. Configure your analytics provider in `mint.json`:

```json
{
  "analytics": {
    "ga4": {
      "measurementId": "G-XXXXXXXXXX"
    }
  }
}
```

## 🆘 Support

- **Technical Issues**: Open an issue in this repository
- **API Questions**: Contact api-support@courtreserve.com
- **Documentation Feedback**: Create a pull request or issue

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally with `mintlify dev`
5. Submit a pull request

### Content Standards

- Use clear, concise language
- Include practical examples
- Test all code snippets
- Follow the established style guide
- Update navigation in `mint.json` when adding new pages

## 📄 License

This documentation is proprietary to Court Reserve. All rights reserved.

---

Built with ❤️ using [Mintlify](https://mintlify.com)
