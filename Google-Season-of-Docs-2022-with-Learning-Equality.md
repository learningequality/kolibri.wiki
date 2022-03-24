
![Learning Equality logo](https://avatars0.githubusercontent.com/u/3926525?s=200&v=4)  
[Learning Equality](https://learningequality.org/) (LE) is a non-profit organization based in the United States that creates and supports tools to enable equitable access to high-quality educational opportunities, with an emphasis on supporting effective education technology interventions in low-connectivity contexts. Learning Equality’s work emerged out of the recognition that the same global populations that have the least access to quality education also have the least access to the growing wealth of learning resources available online.

We work closely to co-design the product with a core network of collaborators, including national NGOs, UN agencies, government, and corporate partners, while also taking a needs-based approach to its development through insights gathered from Kolibri’s global user community. Through its do-it-yourself adoption model and strategic collaborations, Kolibri has reached learners and educators in more than 205 countries and territories.

Launched in 2017, [Kolibri](https://learningequality.org/kolibri/) is an end-to-end suite of open-source tools, content, and DIY support materials, designed for offline-first teaching and learning. Centered around an offline learning platform that runs on a variety of low-cost and legacy devices, Kolibri Product Ecosystem also includes a curricular tool, a library of open educational materials, and a toolkit of resources to support training and implementation. These tools are available in a variety of languages, to better support learners and educators globally. 

After successful participation in the [first edition of GSoD in 2019](https://blog.learningequality.org/writing-and-learning-to-fly-with-kolibri-757e5eb3bec5), [two projects during the 2020 edition](https://twitter.com/LearnEQ/status/1375147125928046597), and [another in 2021](https://blog.learningequality.org/strings-things-helping-to-facilitate-the-work-of-kolibri-translators-82fe77fa06c2), this year we are again eager to welcome tech writing contributions through the Google Season of Docs program, to work on establishing a workflow for creating easily localizable video tutorials for Kolibri using the Text To Speech (TTS) technology.
![Google Season of Docs 2021](https://developers.google.com/season-of-docs/images/logo/SeasonofDocs_Logo_SecondaryGrey_300ppi.png)

# From script to video tutorial with localized voice-over using the text-to-speech technology

## Problem

Core to executing LE mission is the ability to support the varied learning needs of the underserved populations in their own local languages, which is why we take internationalization (i18n) so seriously, and have made our Kolibri platform available in 28 languages thus far. Alongside the learning platform, we offer the Kolibri Edtech Toolkit - a comprehensive collection of resources to support training and implementation in formal, informal, and non-formal learning environments, intended for anyone to be able to independently adapt and use for training in their contexts. This toolkit contains a set of video tutorials for the different account types that can be viewed on the [Kolibri demo site](https://kolibri-demo.learningequality.org/en/learn/#/topics/t/e6d268483a6145d6b0a12b11e32328fb/folders), accompanied by captions in 6 languages.

As the Kolibri learning platform develops through new versions and releases, many of these videos need to be re-recorded, and transcript and captions translated again to reflect the new features. This localization process requires time and resources even for making available the captions in only 6 languages over the same video in English. Our long term objective is to have video tutorials produced in all the languages Kolibri itself is localized into, with both the narration and the recorded UI, for the highest benefit and the best learning experience of the future users of Kolibri who are viewing them.

(TBD)

The **objective** of this GSoD project two-fold:
* produce a set of localized video tutorials in 2 languages (either French, Spanish, or Brazilian Portuguese)
* establish and document a workflow and best practices for the production of video tutorials for Kolibri, starting with a script in English, which once translated to target languages, is used to produce localized voice-overs.  

### Example of a script for a video tutorial  

[View the full script for 2 videos for Kolibri v0.15](https://docs.google.com/document/d/1cLUXPa5jKqV-dyqW258Hre25nUc7_gF-r-cRECS9TeA/edit?usp=sharing)

![Script for video tutorial](https://storage.googleapis.com/le-archives/script.png)


### Proof of concept: videos with TTS voice-over in English

For the latest v0.15 release of Kolibri, as a proof of concept we produced 2 videos using the TTS.

* [Implementation models using learner data syncing](https://kolibri-demo.learningequality.org/en/learn/#/topics/c/2601de2e39f34260b4ec3d1282acc2e9?last=TOPICS_TOPIC_SEARCH&topicId=dd006a1727ec4fb4aba22838eaf991c9) 
*  [Configure a Kolibri learn-only device for data syncing](https://kolibri-demo.learningequality.org/en/learn/#/topics/c/110fea62f4054457a42423b2a51168ab?last=TOPICS_TOPIC_SEARCH&topicId=dd006a1727ec4fb4aba22838eaf991c9)



## How would we measure success?

* From LE’s point of view, especially as it relates to efficiency in our video tutorial production processes, the measure of success for this project would be having an established and documented workflow that allows us to start from video script in English and ultimately results in localized video tutorials with voice-over in selected target languages.
* From the perspective of the completion of the GSoD project, we aim to have the [current video tutorials for v0.15](https://kolibri-demo.learningequality.org/en/learn/#/topics/t/e6d268483a6145d6b0a12b11e32328fb/folders) produced with voice-over in additional 2 languages (French, Spanish, or Brazilian Portuguese), and best practices documented internally for future releases.

## What skills would a technical writer need to work on this project?

* Fluent written and verbal communication skills in English (near native).
* Ideally reading comprehension of Spanish, French or Brazilian Portuguese.
* Experience with video tutorials recording and editing
* Familiarity with best practices for production of captions for videos
* Availability to learn how to use text-to-speech tools (LE to provide training).


## LE members supporting writers during the GSoD project

* Radina Matic - Main PoC and Project Coordinator
* Carine Diaz - LE Internalization Lead
* Laura Danfort - Global Community lead

## Contact info

If you are interested to know more about this project idea, Kolibri or Learning Equality, send an email to <radina@learningequality.org>, and we'll reply with the invite to the #season-of-docs channel we set up in our team Slack workspace!