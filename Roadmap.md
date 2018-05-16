This is the official development roadmap for DRUD ddev.

## Planned Releases


### [v1.0.0](https://github.com/drud/ddev/milestone/8) (Official Release & Semantic Versioning Commitment)

The intention here is to officially transition into semver releases and workflow. To that end, here are high-level items that need decisions on because changing them will likely result in a backwards incompatible change that we’d need to wait for another major release (3.0.0) to support.

* CMS Database configuration file decision (e.g. settings.php, wp-config.php, etc.)
* Docker compose management decision for 2.0.0
* Documentation and README.md accuracy.
* Windows support decisions, particularly with BC implications

### 1.1.0 Usage Statistics

The intention here is to get a better sense of overall usage as well as (optionally and with user permission) additional information that helps us more explicitly understand what features are used with regularity and what features are basically being ignored. This can help us inform decisions along the way as well as open up additional opportunities to provide data and feedback to end-users and customers as part of their own process improvements.

* Ensure our user data privacy policy is explicitly published in the repository and in our documentation.
* Generate, review, and approve our overall usage statistic strategy.
* Basic statistics: overall daily usage with anonymized data. 
* Advanced statistics: generate issues and assign to future milestones

### 1.2.0 CMS Support

The intention here is to expand beyond Drupal and WordPress and make it easy to add official support to other PHP based CMSs. This will initially expand to TYPO3, Backdrop, and a generic PHP starting point while also providing documentation and starting points for other communities to follow suit.
Refactor app support to allow this to be more consistent.

* TYPO3
* Backdrop
* PHP App (Base case w/progressive enhancement?)
* Documentation on adding a new CMS
* Performance evaluation and recommendations for file heavy CMS’s.
* Documentation and tutorials for headless/de-coupled Drupal implementation.

### 1.3.0 Configuration and Flexibility

The intention here is to address areas where end-users want/need to configure different ranging from ports to environment variables. This could potentially be an unbounded set, so a lot of thought and care must be put into balancing this flexibility with our ability to support and ensure reliability and consistency.

* Identification of additional end-user needs
* Templates
* Ngrok support
* Documentation describing our overall posture on flexibility versus stability

### 1.4.0 Provider Support Strategy

The intention here is to expand our support beyond our initial release of Pantheon and ensure a more consistent interface so that it becomes easy to support and maintain connections to other popular CI/CD and hosting PaaS offerings. 

* Container Strategy for CMS, Hosting Provider, and/or Service Combinations
* Refactor Interface
* Database / File targeting
* DRUD hosting support.
* Documentation on adding a new hosting provider

### 1.5.0 Documentation Refactor

This is a long overdue need. While the current documentation is indeed accurate and incrementally maintained, there are areas for improvement in terms of consistent in voice, the addition of examples (video and text), etc. Additionally, we need to pick an appropriate structure for housing ddev and ddev-ui documentation beside each other.

* Readme.md
* Read the Docs
* Prep for GUI
* Prep for ongoing changes

### 1.6.0 Upgrade Path Strategy

While this has not been a problem to date, we assume there will be a point in time where the user is large enough and people are dependent upon ddev for their day to day operations. To that end, we need to ensure that our release and upgrade paths strategies are both tenable for end-users/customers as well as our timelines. 
* Improvements to our release notes, particularly for major releases.
* Strategy for config.yml versioning and noting to end-users when updates are necessary.
* Clarification on who maintains control over ddev, docker, and database connection files and configuration.
* Newsletter and social media announcements.

### 1.7.0 End to End Integration Review and Fixes

In preparation for an official 2.0.0 release, the intention here is to address any issues with features not integrating well together, addressing bugs, completing a security audit, etc.

### 2.0.0 GUI w/Packaging, Upgrades, etc

The official release of ddev 2.0.0 alongside ddev-ui.

## Previous Releases

* [v0.1](https://github.com/drud/ddev/milestone/2) (Base Drupal and WordPress Support). Release [available here](https://github.com/drud/ddev/releases/tag/v0.1).
* [v0.2](https://github.com/drud/ddev/milestone/2) (Base Import Functionality). Release [available here](https://github.com/drud/ddev/releases/tag/v0.2).
* [v0.3](https://github.com/drud/ddev/milestone/3) (Build Out Local Dev Tools). Release [available here](https://github.com/drud/ddev/releases/tag/v0.3).
* [v0.4](https://github.com/drud/ddev/milestone/4) (Simplify Installation & Upgrade Processes). Release [available here](https://github.com/drud/ddev/releases/tag/v0.4).
* [v0.5](https://github.com/drud/ddev/milestone/5) (Config and Container Customizations). Release [available here](https://github.com/drud/ddev/releases/tag/v0.5).
* [v0.6](https://github.com/drud/ddev/milestone/6) (Performance and Security). Release [available here](https://github.com/drud/ddev/releases/tag/v0.6).
* [v0.7](https://github.com/drud/ddev/milestone/10) (Minor Features & Bug Cleanup). Release [available here](https://github.com/drud/ddev/releases/tag/v0.7).
* [v0.8](https://github.com/drud/ddev/milestone/12) (Research and Architecture). Release [available here](https://github.com/drud/ddev/releases/tag/v0.8).
* [v0.9](https://github.com/drud/ddev/milestone/13) (Provider Plugins & Pre/Post Hooks). Release [available here](https://github.com/drud/ddev/releases/tag/v0.9).
* [v0.9.1](https://github.com/drud/ddev/milestone/14) (Bug Fixes and Feature Enhancements). Release [available here](https://github.com/drud/ddev/releases/tag/v0.9.1).
* [v0.9.2](https://github.com/drud/ddev/milestone/18) (Bug Fixes and Feature Enhancements). Release [available here](https://github.com/drud/ddev/releases/tag/v0.9.2).
* [v0.9.3](https://github.com/drud/ddev/milestone/19) (Bug Fixes and Feature Enhancements). Release [available here](https://github.com/drud/ddev/releases/tag/v0.9.3).
* [v0.10.0](https://github.com/drud/ddev/milestone/17) (SSL and JSON Output). Release [available here](https://github.com/drud/ddev/releases/tag/v0.10.0).
* [v0.11.0](https://github.com/drud/ddev/milestone/21) (Refactor, PHP version spec, Show domain). Release [available here](https://github.com/drud/ddev/releases/tag/v0.11.0).
* [v0.12.0](https://github.com/drud/ddev/milestone/22) (TYPO3 & Drupal6 support, configuration of router ports). Release [available here](https://github.com/drud/ddev/releases/tag/v0.12.0).
* [v0.13.0](https://github.com/drud/ddev/milestone/23) (Backdrop support). Release [available here](https://github.com/drud/ddev/releases/tag/v0.13.0).
* [v0.14.0](https://github.com/drud/ddev/milestone/24) (Bugfixes, separate nginx configs). Release [available here](https://github.com/drud/ddev/releases/tag/v0.14.0).
* [v0.15.0](https://github.com/drud/ddev/milestone/25) (Config override, improved logs, faster startup, Docroot detection). Release [available here](https://github.com/drud/ddev/releases/tag/v0.15.0).
* [v0.15.1](https://github.com/drud/ddev/milestone/27) (Minor release, Docker Edge compatibility). Release [available here](https://github.com/drud/ddev/releases/tag/v0.15.1).
* [v0.16.0](https://github.com/drud/ddev/milestone/26) (Performance). Release [available here](https://github.com/drud/ddev/releases/tag/v0.16.0).
* [v0.17.0](https://github.com/drud/ddev/milestone/28) (Multiple project hostnames, bug fixes). Release [available here](https://github.com/drud/ddev/releases/tag/v0.17.0).
* [v0.18.0](https://github.com/drud/ddev/milestone/29) (XDebug & Windows improvements, Upgrade Paths). Release [available here](https://github.com/drud/ddev/releases/tag/v0.18.0).