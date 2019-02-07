### Table of Contents
***
1. [Branch Naming](#branch-naming)
2. [Commit Message](#commit-message)
    1. [Detailed Commits](#detailed-commit)
        1. [Message Header](#message-header)
        2. [Message Body](#message-body)
        3. [Message Footer](#message-footer)
        4. [Message Example](#message-example)
    2. [Atomic Commits](#atomic-commit)
3. [Pull Request](#pull-request)
4. [Pivotal Tracker Story](#pivotal-tracker-story)
5. [Repo Readme](#repo-readme)

### Branch Naming
***
Branches created should be named using the following format:

```
{story type}-{story summary}-{pivotal tracker id}
```

`story type` - Indicates the context of the branch and should be one of:

- ft == Feature
- bg == Bug
- ch == Chore

`story summary` - Short 2-3 words summary about what the branch contains

`pivotal tracker id` - The Id of the pivotal tracker story associated with the commit

**Example**

```
ft-resources-rest-endpoints-111504508
```

### Commit Messages
#### Detailed Commit
***
A detailed commit message consists of a **header**, a **body** and a **footer**, separated by a blank line.

Any line of the commit message cannot be longer than **100 characters!** This allows the message to be easier to read on github as well as in various git tools.
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
These rules are adopted from [the AngularJS commit convention](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/).

#### Message Header
***
The message header is a single line that contains a succinct description of the change containing a **type**, an optional **scope** and a **subject**.

#####`<type>`
This describes the kind of change that this commit is providing.
* feat (feature)
* fix (bug fix)
* docs (documentation)
* style (formatting, missing semi colons, …)
* refactor
* test (when adding missing tests)
* chore (maintain)

#####`<scope>`
Scope can be anything specifying place of the commit change. For example **events**, **kafka**, **userModel**, **authorization**, **authentication**, **loginPage**, etc...

#####`<subject>`
This is a very short description of the change.
* use imperative, present tense: “change” not “changed” nor “changes”
* don't capitalize first letter
* no dot (.) at the end

#### Message Body
***
* just as in `subject` use imperative, present tense: “change” not “changed” nor “changes”
* includes motivation for the change and contrasts with previous behavior

http://365git.tumblr.com/post/3308646748/writing-git-commit-messages

http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

#### Message Footer
***
Finished, fixed or delivered stories should be listed on a separate line in the footer prefixed with "Finishes", "Fixes" , or "Delivers" keyword like this:
```
[(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]
```

#### Message Example
***
```
feat(kafka): implement exactly once delivery

- ensure every event published to kafka is delivered exactly once
- implement error handling for failed delivery

[Delivers #130635935]
```
***
#### Atomic Commit

Atomic commits should be made with the format:

```
[story-type #[pivotal-tracker-id]] Description of task that has been implemented.
```

`story-type` - Indicates the context of the branch. Should be one of:

- Feature
- Bug
- Chore

**Example**

```
[Feature #111504652] Add status code assertion in tests
```
### Structure of Pull Request(PR)
### PR Naming:
The PR title should be named using the following format:

```#[PIVOTAL_TRACKER_STORY_ID] Short story description```

Example

```#111504508 Create tests for sign up functionality```

### PR Description Template

The description of the PR should contain the following headings and corresponding content in Markdown format.

``` 
#### What does this PR do?
#### Description of Task to be completed?
#### How should this be manually tested?
#### Any background context you want to provide?
#### What are the relevant pivotal tracker stories?
#### Screenshots (if appropriate)
#### Questions:
```

### Repos Readme 
***

Repo Name [codeclimate badge] [testing badge] [travis badge] [code coverage badge] [hound ci badge]

1 sentence tag line

#### Description

3-5 sentences describing the code and what it's purpose is

#### Documentation

List of endpoints exposed by the service

#### Code style

The code style used for this project 

#### Setup

Step by step instructions on how to get the code setup locally. This may include:

#### Dependencies

List of libraries, tools, etc needed (e.g. yarn, node.js, python, etc)

#### Getting Started

List of steps to get started (e.g. clone repo, submodule, .env file, etc)

#### Testing

Step by step instructions on how to run the tests so that the developer can be sure they've set up the code correctly

#### Contribute

Any instructions needed to help others contribute to this repository

#### Deployment

Step by step instructions so that the developer can understand how code gets updated

### Credit
- [Andela Team](https://andela.com)