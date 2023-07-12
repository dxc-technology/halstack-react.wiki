# Overview

You can contribute to the Halstack design system documentation in several ways:

* [Giving feedback](#giving-feedback)
  * [Discussions](#discussions)
  * [Issues](#issues)
* [Content guidelines](#content-guidelines)
* [Editing pages](#editing-pages)
* [Creating pages](#creating-pages)

## Giving feedback

Halstack Design System is free to use and contributors help us to make it awesome. To manage the feedback we have different channels depending on the nature of the topic, the following flow will help you to find the correct forum to provide your feedback:


![Feedback_flow](https://user-images.githubusercontent.com/44420072/143018131-01a29532-f1ca-4700-af86-0e23a2ce6197.png)

_Feedback process flow_

### Discussions

The GitHub discussions tab is the best method to provide your opinion about anything we have (or not!) on our design system. Consider using discussions if:

* You want to **share your ideas**.
* There is a **new component or variant** you would like us to have.
* There is a **missing feature** you want to add to an existing component.
* You have **any question** regarding design principles.

Whenever any of the above happens to you, feel free to open a new discussion [here](https://github.com/dxc-technology/halstack-react/discussions). We will be pleased to receive your feedback. 

In case it is the first time you use discussions, GitHub has [amazing documentation](https://docs.github.com/en/discussions) available.

Before submitting any comment, please read the [community guidelines](https://docs.github.com/en/github/site-policy/github-community-guidelines).

### Issues

We use GitHub issues as action items for our daily basis work, before opening a [new issue](https://github.com/dxc-technology/halstack-style-guide/issues/new/choose) consider the following:

* **Avoid duplicates**: Before opening a new issue please always check that the issue has not been already opened.
* **Use labels**: Labels help us organise the open issues, find a label that suits better to your feature/bug and add it.

Any issue should be created inside the current repository by following this [link](https://github.com/dxc-technology/halstack-react/issues/new/choose).

#### Bug report

Open a [bug report](https://github.com/dxc-technology/halstack-style-guide/issues/new?assignees=&labels=&template=bug_report.md) when there are:

* Typos in the documentation
* Incorrect or misleading information 
* Broken or outdated links

#### Feature request

All the enhancements, new components or feature requests are handled via [feature requests](https://github.com/dxc-technology/halstack-style-guide/issues/new?assignees=&labels=&template=feature_request.md). Every user of Halstack design system can use this method for requesting improvements.

* Proposed and accepted features are included by the core maintainers 
* Any feature can be crafted and submitted to this repo as a [pull request](#pull-requests).

If you have doubts about whether your request is fair or subject to debate, it is best to open a discussion. The team will open the corresponding issue if it turns out to be a legitimate feature.


## Content guidelines

The following guidelines are meant to help contributors to create and edit content from the Halstack design system:

* [Writing content](content.md)
* [Image usage](images.md)
* [Designing components](design.md)


## Editing pages

### From our documentation site

At the bottom of every of our [documentation pages](https://developer.dxc.com/design/guidelines/principles/overview), you will find two links:

* `Edit this page on GitHub` link that will redirect to the `README.md` file.
* `Report an issue on GitHub` link that will redirect to the GitHub action of creating an issue.


### Pull requests

To update any of our documentation pages you can follow the following procedures:

* **Standard**: fork our repository and then contribute. See how you can [create a pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) to propose changes you've made to a fork of the upstream repository.
* **Regular contributors**: depending on contribution and the expected release, the PR can be done to a release branch or a feature branch. Feature branches are created on demand.

:heavy_exclamation_mark: **Don't forget to check our contribution guidelines before submitting your pull request:**

[DXC Assure Digital Platform contribution guidelines](https://github.com/dxc-technology/halstack-style-guide/blob/3.2.0/CONTRIBUTING.md#contributing-via-github-pull-requests
).

## Creating pages

Our documentation is organized in following the structure:

```
guidelines  
|   catalog.json
|
└───components 
│   │
│   └───component_folder
│       │    miniature.png
│       │    README.md
│       │   
│       └─── images
|                image_example.png   
│          
└───principles
    │   color
    │   typography
    |   ...
 
```
Follow these steps when creating new content:

1. Create a new folder inside `guidelines/principles` or `guidelines/components`
2. This folder should contain a `README.md` file and a `images` folder
3. Only add the `miniature.png` file when adding a new component, no need for principles

Every component documentation or principle added should follow the same structure.

### Editing the catalog.json file

To update the content in our documentation site the `catalog.json` file needs to track the new additions:

```
{
  "principles": [  ],
  "components": [  ]
}
```

Inside the `principles` or `components` array add the following:

```
{
  "key": "overview",
  "name": "Overview"
}
```

* **key**: name of the folder placed inside `guidelines/principles` or `guidelines/components`
* **name**: this value will be displayed in [Developer Central](https://developer.dxc.com/design/guidelines/principles/overview) site navigation
