# SKU.io Release Notes

This repository contains public release notes for SKU.io's inventory management platform. These release notes are automatically synchronized to [www.sku.io/release-notes](https://www.sku.io/release-notes) via our WordPress plugin.

## 📋 Contents

- **Release Notes**: Quarterly markdown files with detailed feature updates
- **Manifest**: JSON metadata file for WordPress plugin integration
- **History**: Complete version history of all platform updates

## 📁 File Structure

```
├── README.md                                    # This file
├── manifest.json                                # Metadata for WordPress integration
├── 2024-09-01_2024-12-31_release-notes.md      # Q4 2024 Release Notes
├── 2025-01-01_2025-03-31_release-notes.md      # Q1 2025 Release Notes
├── 2025-04-01_2025-06-30_release-notes.md      # Q2 2025 Release Notes
└── 2025-07-01_2025-09-30_release-notes.md      # Q3 2025 Release Notes
```

## 🔗 API Endpoints

### Manifest API
**URL**: `https://raw.githubusercontent.com/skuio/release-notes/main/manifest.json`

**Response Structure**:
```json
{
  "last_updated": "2025-11-21T15:30:00Z",
  "version": "1.0",
  "total_releases": 4,
  "release_notes": [
    {
      "id": "2025-q3",
      "title": "Q3 2025 Release Notes",
      "period": "July 1 - September 30, 2025",
      "file": "2025-07-01_2025-09-30_release-notes.md",
      "summary": "User experience transformation and operational excellence",
      "start_date": "2025-07-01",
      "end_date": "2025-09-30",
      "published_date": "2025-09-30T16:00:00Z",
      "url": "https://raw.githubusercontent.com/skuio/release-notes/main/2025-07-01_2025-09-30_release-notes.md"
    }
  ]
}
```

### Individual Release Notes
**URL Pattern**: `https://raw.githubusercontent.com/skuio/release-notes/main/{filename}.md`

**Examples**:
- https://raw.githubusercontent.com/skuio/release-notes/main/2025-07-01_2025-09-30_release-notes.md
- https://raw.githubusercontent.com/skuio/release-notes/main/2025-04-01_2025-06-30_release-notes.md

## 📖 Content Format

Release notes follow a structured format designed for both human readability and automated processing:

### Document Structure
- **TL;DR Summary**: Quick bullet points highlighting key improvements
- **Business Impact**: Value-focused descriptions of improvements
- **User Stories**: Role-based scenarios describing feature benefits
- **Feature Documentation**: Detailed implementation descriptions
- **System Improvements**: Performance and stability enhancements

### Markdown Features
- **Headers**: Organized hierarchical structure (H1-H6)
- **Lists**: Bulleted and numbered lists for easy scanning
- **Emphasis**: Bold and italic formatting for key information
- **Links**: Internal navigation and external references
- **Code**: Inline code snippets and code blocks where relevant

## 🔄 Update Process

Release notes are generated using AI-powered tools that analyze actual code changes, then manually reviewed and edited before publication. The publishing process ensures only finalized, public-ready content is made available.

### Publishing Schedule
- **Quarterly**: Major release notes covering 3-month periods
- **As-needed**: Critical updates and important feature releases
- **Manual approval**: All content is manually reviewed before publication

## 🎯 Integration

This repository is designed to integrate with:

- **WordPress Plugin**: Automatic synchronization to www.sku.io/release-notes
- **API Consumers**: JSON manifest for programmatic access
- **Documentation Systems**: Structured markdown for various display formats
- **Marketing Tools**: SEO-optimized content for feature promotion

## 📈 Usage Analytics

The manifest includes metadata to track:
- Publication dates and timing
- Content organization and structure
- Version history and changes
- Integration status and health

## 🔗 Related Resources

- **Main Website**: [www.sku.io](https://www.sku.io)
- **Release Notes Page**: [www.sku.io/release-notes](https://www.sku.io/release-notes)
- **Support Documentation**: [support.sku.io](https://support.sku.io)
- **Platform Status**: [status.sku.io](https://status.sku.io)

## 📞 Contact

For questions about specific features or release content:
- **Support**: support@sku.io
- **Sales**: sales@sku.io
- **General**: hello@sku.io

---

*This repository contains public information about SKU.io platform updates. For private development details, internal documentation, or sensitive information, please refer to internal repositories and documentation systems.*