This is the official development roadmap for DRUD ddev.

## Planned Releases

### [v0.4](https://github.com/drud/ddev/milestone/4) (Simplify Installation & Upgrade Processes)

The intention of this milestone is to make it easy for end-users to get up running quickly. Also, the work to date has largely focused on macOS users and we need a strategy to broaden the scope of this product to include the other major OSs, notably Windows and Linux. To achieve this, we are focusing on the following:

* Simplified installation script and instructions for macOS
* Decisions on Linux and Windows support
* Upgrade notifications and instructions

### [v0.5](https://github.com/drud/ddev/milestone/5) (Config and Container Customizations)

The intention of this milestone is to lay the foundation work necessary for end-users to achieve parity with external infrastructure (e.g. staging, QA, and/or production environments). Scope wise, this ability doesn't mean DRUD Tech is looking to maintain responsibility for maintaining container definitions for every possible hosting provider. This is more of a working proof of concept with documentation for end-users to extend to meet their specific requirements. Key areas of focus for this milestone are as follows:

* Custom Container Support
* DRUD Maintained Solr Container
* Documentation on Extending

### [v0.6](https://github.com/drud/ddev/milestone/6) (Performance, Security, and Bugs)

The intention of this milestone is to clean-up important loose ends prior to an official release. This includes performance audit to address any quick wins and a security audit to make sure we're adhering to best practices. There are also many bugs and enhancements that were filed but not yet prioritized, which we would like to complete at this time. Summarizing our key areas of focus:

* Performance Audits and Follow-up Tuning
* Security Audits and Follow-up Corrections
* Addressing Final Punchlist Pre-1.0

### [v1.0](https://github.com/drud/ddev/milestone/8) (Official Release)

The intention behind this release is more symbolic from the development side as we turn our attention more towards community outreach and adoption before taking on the next development legs surrounding provider plugin implementation (to work with external hosting providers) and a GUI (to improve overall end-user experience). Areas of focus here are as follows:

* Updates to the GitHub ddev project page
* End-user documentation (clean-up and enhancements)
* End-user tutorials, howtos, screencasts, etc.
* Contributor license agreement
* Community and governance documentation complete
* Improved Windows support and documentation
* Expanding automated tests to include Fedora and Debian.

## Future Releases

* v1.1 (Private Plugin Strategy & Support). The architectural decisions on how these will be implemented. Example provided.
* v1.2 (Provider Plugins). Creation of two hosting provider plugins, one for Pantheon and one for DRUD Hosting.
* v2.0 (GUI). Creation of a downloadable app to wrap the CLI for a more end-user friendly experience.

## Previous Releases

* [v0.1](https://github.com/drud/ddev/milestone/2) (Base Drupal and WordPress Support). Release [available here](https://github.com/drud/ddev/releases/tag/v0.1).
* [v0.2](https://github.com/drud/ddev/milestone/2) (Base Import Functionality). Release [available here](https://github.com/drud/ddev/releases/tag/v0.2).
* [v0.3](https://github.com/drud/ddev/milestone/3) (Build Out Local Dev Tools). Release [available here](https://github.com/drud/ddev/releases/tag/v0.3).