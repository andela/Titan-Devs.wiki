### Table of Content
***
1. [Branch Naming](#branch-naming)
2. [Commit Message](#commit-message)
    1. [Message Header](#message-header)
    2. [Message Body](#message-body)
    3. [Message Footer](#message-footer)
    4. [Message Example](#message-example)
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

### Commit Message
***
### Structure of Pull Request(PR)
### PR Naming:
The PR title should be named using the following format:

```#[PIVOTAL_TRACKER_STORY_ID] Short story description```

Example

```#111504508 Create tests for sign up functionality```

### PR Description Template

The description of the PR should contain the following headings and corresponding content in Markdown format.

``` #### What does this PR do?
#### Description of Task to be completed?
#### How should this be manually tested?
#### Any background context you want to provide?
#### What are the relevant pivotal tracker stories?
#### Screenshots (if appropriate)
#### Questions:

