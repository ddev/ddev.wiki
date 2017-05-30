This is the official development roadmap for DRUD ddev.

## Planned Releases

### [v0.5](https://github.com/drud/ddev/milestone/5) (Config and Container Customizations)

The intention of this milestone is to lay the foundation work necessary for end-users to achieve parity with external infrastructure (e.g. staging, QA, and/or production environments). Scope wise, this ability doesn't mean DRUD Tech is looking to maintain responsibility for maintaining container definitions for every possible hosting provider. This is more of a working proof of concept with documentation for end-users to extend to meet their specific requirements. Key areas of focus for this milestone are as follows:

* Custom Container Support
* DRUD Maintained Solr Container
* Documentation on Extending

### [v0.6](https://github.com/drud/ddev/milestone/6) (Performance)

The intention of this milestone is ensure end-users have a positive experience with the overall real and perceived performance of ddev while performing typical day to day tasks. At a minimum, ddev's performance should be on par (or better) than alternative solutions. Out of the box, ddev's containers should be right sized in terms of resources allocation and app/service configurations based on community accepted best practices. Performance should be testable (automated and manually) to ensure that as ddev's feature set increases that performance is not accidentily and unnecessarily sacrificied. Summarizing our key areas of focus:

* PHP, Webserver, and Database Audit/Tuning
* Container Resource Audit and Tuning
* File System Review
* Competitor Performance Analysis
* Test (Automated and Manual) & Instructions
* Documentation (Our Results, What Drove Our Decisions, etc)

### [v0.7](https://github.com/drud/ddev/milestone/11) (Security)

The intention of this milestone is to help meet a stated goal of "making the right decision the easiest." Security is often ignored or sacrificed to a competing need (speed, budget, functionality, etc), and we want to ensure that we are putting in proper safeguards by default. To that end, this milestone will focus auditing our current security practices and address issues that arise. Summarizing our key areas of focus:

* Shared File Mount Permission Issues
* Ensure Containers Are Not Running as Root by Default
* Ensure Drupal/WordPress Content Folders Have Proper User/Group and Permissions
* General Audit and Recommendation for Additional Issues

### [v0.8](https://github.com/drud/ddev/milestone/10) (Minor Features & Bug Cleanup)

The intention of this milestone is to clean-up important loose ends prior to an official release. Along the way, we have identified edge cases, bugs, ideas, etc. that we felt were important enough to capture but not distract from the focus of the earlier milestones. This is an opportunity to complete these items before our official 1.0. Summarizing our key areas of focus:

* Address Prioritized Bugs and Feature Enhancements
* Documentation: Update Missing / Out of Date Information
* Decisions on pre/post hook functionality.
* Prototype of Provider Plugins

### [v0.9](https://github.com/drud/ddev/milestone/12) (Research and Architecture)

The intention of this milestone is to address larger issues that require a bit of research, prototypes, and architecture in order to inform future decisions and features for the roadmap. Areas of focus include:

* Removal of the nginx proxy front-end.
* Pre/Post hook functionality
* Nginx configurations per site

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
* [v0.4](https://github.com/drud/ddev/milestone/4) (Simplify Installation & Upgrade Processes). Release [available here](https://github.com/drud/ddev/releases/tag/v0.4).
