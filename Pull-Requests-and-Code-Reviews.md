Many of the the points described in this page are taken from an amazing article series written by Michael Lynch.
We highly recommend giving these a read:
- [How to make your code reviewer fall in love with you](https://mtlynch.io/code-review-love/) (~15-minute read)
- [How to Do Code Reviews Like a Human (Part One)](https://mtlynch.io/human-code-reviews-1/) (~18-minute read)
- [How to Do Code Reviews Like a Human (Part Two)](https://mtlynch.io/human-code-reviews-2/) (~15-minute read)

# Pull requests
Pull requests help us write better code by providing a place to discuss code changes.
Please help the reviewer as much as possible in understanding your changes.

Make sure you've considered the following, before requesting a review.

## I've reviewed my own code
The best way to help your reviewer in understanding your changes is by standing in their shoos: 
> "Imagine reading the code for the first time." - Michael Lynch

It really helps to do this self-review on GitHub in the pull request view, to see exactly what the reviewer would. 
This also gives you a fresh look over your changes compared to the comfort of your local IDE.

## I've written a clear changelist description
The PR description should “summarize any background knowledge the reader needs”. It provides **context** to the commits.

The commit messages should “explain **what** the change achieves, [..] and **why** you’re making this change”.

Consider this separation as different levels of abstraction.
This helps the reviewer understand what changes you've made, why you've made them and how they fit in the bigger picture.
It's also great documentation and stays close to the code in our version control.

> "For a deeper dive into writing excellent changelist descriptions, see [“How to Write a Git Commit Message”](https://chris.beams.io/posts/git-commit/) by Chris Beams and [“My favourite Git commit”](https://dhwthompson.com/2019/my-favourite-git-commit) by David Thompson." - Michael Lynch

## I've narrowly scoped my changes
> "The smaller and simpler the change, the easier it is for the reviewer to keep all the context in their head" - Michael Lynch

- Split up your changes in small commits
- Split up many commits into multiple PRs
- Inform your reviewer about your usage of small commits, to help them navigate

## I've separated structural from behavioral changes

> "Whitespace-only changes are easy to review. Two-line changes are easy to review. Two-line functional changes lost in a sea of whitespace changes are tedious and maddening." - Michael Lynch

Separating these different types of changes helps you narrow the scope of your changes.
It also helps the reviewer by more clearly describing your intent for the changes.

Examples:
- move/rename a file and make changes to it
- move a code body and make changes to it
- (1) test behavior, (2) refactor code, (3) change behavior

Try to split commits to help find functional changes:
- `test(x): verify that foo does x`
- `refactor(x): move foo to bar`
- `refactor(x): rename foo to baz`
- `fix(x): make baz do y`

# Code reviews
Critical reviews are necessary to end up with a high quality product, but they can be a medium for volatile debates, lead to frustration or even have negative emotional effects on everyone involved.
We want to make code reviews a positive experience.

> "Code reviews are an opportunity to share knowledge and make informed engineering decisions.
> [..]
> a good code reviewer not only finds bugs but provides conscientious feedback to help their teammates improve." - Michael Lynch

## Minimize lag
Please try to minimize the time between rounds of review.
The longer you wait to respond to comments, the more time others have to spend to get back into the topic.

## Settle style arguments with a style guide
We try to settle style arguments as a team. These are generally discussed during a team meeting.
You can find our style choices in our [Code-Style](https://github.com/camunda-cloud/zeebe/wiki/Code-Style) guide.
We try to automate these rules if we can. 
If your style argument is not yet covered, just pick one option now and raise the topic at the next team meeting.

## Tie notes to principles, not opinions
Explain both your suggested change and the reason for the change.
In the best case, the reason should be based on principles (e.g. Don’t Repeat Yourself, Single Responsibility Principle).
Try to stay objective to have a constructive discussion.

## Aim to bring the code up a letter grade or two
Rather than overwhelming the author with too many comments, focus on scoping the change set into a smaller pull request.
Changes can be postponed to another small pull request.

> "Not perfect, but good enough" - Michael Lynch

## How should I review a new feature?

(All, when applicable)

1. Understand Goal of the Feature from a User's perspective
2. Try to use the feature like a user would
3. Start with the testcases and maybe even write an additional test
4. Try to understand general Idea behind implementation
5. Verify:
    * Are testcases missing
    * Did we accidentally break existing behavior/api?
    * Do I think that maybe performance could degrade (if applicable)
6. Rule of thumb
    * "Small changes" that you are sure make sense: just do them and let the other person know
    * "Bigger changes" discuss and verify
    