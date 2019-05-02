
![Learning Equality logo](https://avatars0.githubusercontent.com/u/3926525?s=200&v=4) Learning Equality is committed to enabling every person in the world to achieve a quality basic education, through supporting the creation and distribution of open educational resources, and facilitating their use inside and outside of classrooms around the world. Through this work, we aim to build a new, open, and fundamentally human-centered educational model, in order to promote human flourishing.

We are eager to welcome tech writing collaborators through the **Google Season of Docs** program to help us with our documentation needs! ![Google Season of Docs 2019](https://developers.google.com/season-of-docs/images/logo/SeasonofDocs_Logo_SecondaryGrey_300ppi.png)

### Ideas we invite tech writers to work with us on:

[- Kolibri hardware and installation tutorials](#kolibri-hardware-and-installation-tutorials)

[- Kolibri Content Workflows](#kolibri-content-workflows)

[- Kolibri Hardware Grant Program user stories](#kolibri-hardware-grant-program)
***
If you are interested to know more about these project ideas, Kolibri or Learning Equality, send an email to radina@learningequality.org, and we'll reply with the invite to the #season-of-docs channel we set up in our team Slack workspace!
***

# Kolibri hardware and installation tutorials

_The goal is to combine existing documentation from the Kolibri hardware guide, the Kolibri networking guide, and the Kolibri installation guide into a series of easy-to-follow tutorials for setting up a Kolibri facility (one or more devices connected and configured to work together in a physical learning center or school)._ 

## Background

Current user docs and hardware recommendations provide excellent information, but are not structured in the way useful for users who need more hand holding and step-by-step tutorials with screenshots.

We have been very diligent in producing and updating the [Kolibri user documentation](https://kolibri.readthedocs.io/) with every release, we link it on [our website](https://learningequality.org/documentation/) and refer to it on [our community forums](https://community.learningequality.org/), but our existing docs are fundamentally a _**reference-type resources**_, most often used to point to a resource or an option when asked for it by a partner or a user.

## Needs

We've recently started including more detailed step-by-step tutorial on how to install [Kolibri on Raspberry Pi](https://kolibri.readthedocs.io/en/latest/install/tutorials/rpi.html), and we feel the need to include more similarly structured tutorials. An example of a three-step workflow for setting up a Kolibri facility is:

1. Hardware setup: Starting from the existing [Kolibri Hardware Guide](https://learningequality.org/r/hardware-guide) and examples of [Hardware Configurations for Kolibri](https://learningequality.org/r/hardware) elaborate a more comprehensive tutorial and on how to set up a classroom computer lab recommended for successful Kolibri implementation. Include the information about required and recommended network hardware/devices (routers and/or WiFi access points).

2. Network setup: Elaborate the step-by-step tutorial for setting up and configuring the facility or classroom network necessary for using Kolibri. You can start from the existing [network information](https://kolibri.readthedocs.io/en/latest/manage.html#about-ip-addresses) and [troubleshoot sections](https://kolibri.readthedocs.io/en/latest/manage.html#troubleshoot-network-issues) in the Kolibri user guide, and add other resources as needed.

3. Software setup: Final step is the step-by-step installation tutorial (with more details and screenshots than in the existing Kolibri user guide), for all the supported platforms (Windows, Linux, macOS).

Nice to have would be that each of the tutorials is presented as both text/graphic version AND through the video steps (see this [nice example](http://pinet.org.uk/articles/installation/hardware.html)).

Multiple tutorials can be developed based around different user profiles: setting (school setting vs. informal learning space), technical expertise (technical vs. non-technical users), and implementation details. In each case the idea is to give users detailed instructions for the steps they need to follow to set up and use Kolibri for their specific use case.

## Mentors

[Radina Matic](https://github.com/radinamatic), [Laura Danforth](https://www.linkedin.com/in/laura-danforth/)

## Skills

* Fluent written and verbal communication skills in English
* Ability to read, write, and organize technical documentation and user stories
* Talent in showing ideas through diagrams, illustrations, workflows steps, concept maps
* Experience with a screen capture programs
* Good independent research and exploration skills

Nice to have:
* Experience with RST and Markdown
* Familiarity with version control systems such as Git

***


# Kolibri Content Workflows

_The goal is to produce a detailed explanation of the content workflow in Kolibri ecosystem. The result should be a comprehensive guide for "typical" users that includes step by step instructions for uploading content, curating/remixing channels on Studio, and importing and using the content in Kolibri._

## Background

Current documentation for [ricecooker](https://ricecooker.readthedocs.io/), [Studio](https://kolibri-studio.readthedocs.io/), and [Kolibri](https://kolibri.readthedocs.io/) do not provide a good enough "overview" of the ecosystem, and the steps involved in getting content from "My Documents" to a Kolibri lesson. Due to the number of moving pieces, our partners and users do not have a good understanding of all the components in the Kolibri platform and their purpose.

## Needs

The most pressing need are the examples of end-to-end Kolibri platform workflows. We often provide step-by-step instructions for content partners via technical "explainer" emails, but it would be better to have an official tutorial that explain the [multiple workflows](https://docs.google.com/document/d/1e9S7njnhX8mEzOaQbgv__rjsYQlxSutSJyYoqLnim2c/edit#heading=h.etulruksiu4i) possible for bringing content into Kolibri:

[INSTALL-IMPORT Workflow](https://docs.google.com/document/d/1e9S7njnhX8mEzOaQbgv__rjsYQlxSutSJyYoqLnim2c/edit#heading=h.xx51pgchbqye) (simplest)

[CHEF-EDIT-PUBLISH-IMPORT Workflow](https://docs.google.com/document/d/1e9S7njnhX8mEzOaQbgv__rjsYQlxSutSJyYoqLnim2c/edit#heading=h.yskvncsjm10o) (most complex)

* Using the four-step process explained within the above document as a "script", produce something more visually appealing like a tutorial consisting of screenshots, screencast, hands-on-demo videos, diagrams and animations, etc.
* The focus of the tutorials is to explain steps "holistically," i.e. as meta-docs that combine links to relevant pieces of [ricecooker](https://ricecooker.readthedocs.io/), [Studio](https://kolibri-studio.readthedocs.io/), and [Kolibri](https://kolibri.readthedocs.io/), and Toolkit.

We want  to have tutorials that talk about the Kolibri platform as an end-to-end process targeted at specific user journeys. We know users are weary of reading the written documentation, so instead we want to use new media + tutorial/walkthrough format information architecture, to guide users through the complex multi-step processes needed to use Kolibri effectively.

Video tutorials should be in easily digestible chunks, or with provided navigable chapters, and link to existing docs (Studio, Kolibri, Toolkit).

Voice over is not a requirement, but nice to have. Alternatively, videos should be accompanied by timed captions in text format, that we can translate into the same languages as Kolibri UI.

This end-to-end tutorial approach is meant to guide the users into specific journeys we want them to take to benefit fully from the Kolibri ecosystem (using existing channels, adapting existing content to their users needs, and uploading their own content). Happy, informed users also mean less support and hand-holding by the LE support team.

## Resources
[Draft video tutorials about content workflows](http://35.196.115.213/learn/#/topics/t/a692de7c7fb65b30a0774e6abea512ab)

## Mentors
[Ivan Savov](https://github.com/ivanistheone?tab=repositories), [Radina Matic](https://github.com/radinamatic)

## Skills
* Fluent written and verbal communication skills in English
* Ability to read, write, and organize technical documentation and user stories
* Capability to present ideas through diagrams, illustrations, workflow steps, concept maps
* Experience with screen capture, video recording and editing

Nice to have:
* Good voice over ability is a plus, but not essential 

***


# Kolibri Hardware Grant Program Stories
_Produce detailed use case stories of the organizations participating in KHGP._

## Background
Supported by funding from Google.org, the [Kolibri Hardware Grants Program](https://learningequality.org/hardware_grant/) provides organizations with a grant for the purchase of necessary hardware to implement Kolibri in formal schools, educational facilities, and non-formal learning settings to reach both school-aged and adult learners. Our goal is to learn more about the many ways that Kolibri can be used to bring education to learners around the world who need it most. Grantees receive personalized support to test and pilot Kolibri in their programs in addition to the hardware, which may also be used for other programming needs.

## Needs
We currently have 2 interns that started documenting the use case stories for KHGP, and the technical writer assigned to this project will continue and build up on their work.  
 
Select 5-10 grantees (the most representative and edge cases) and elaborate stories that cover:

* context (region, educational settings, challenges...)
* grantee org (background, structure...)
* chosen hardware model
* project timeline
* challenges encountered & adopted solutions/workarounds
* (preliminary) results and impact

Format as a report with illustrations/graphs (when available and approved).

[Example report](https://drive.google.com/drive/folders/0BziX9-4A2RIIaThMeFRiS21RWDg) from 60 Million Girls about their project in Sierra Leone.

## Mentors
[Richard Tibbles](https://github.com/rtibbles), [Laura Danforth](https://www.linkedin.com/in/laura-danforth/)

## Skills
* Fluent written and verbal communication skills in English
* Communication and interpersonal skills necessary to establish and maintaining contact with organizations participating in the KHGP project
* Ability to read, write, and organize technical documentation and user stories
* Good research and exploration skills


![Kolibri use cases: rural schools, orphanages, refugee camps...](https://learningequality.org/static/img/kickstarter/about/kolibri-use-cases.png)

Contact: radina@learningequality.org, ivan@learningequality.org