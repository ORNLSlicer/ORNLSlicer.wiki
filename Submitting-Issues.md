# General Guidelines
All bugs and wishlist items should be listed in our issue tracker.  Further, anything you are currently working on should be assigned to you in our issue tracker.  That is, any major feature, significant bug (one that causes a crash), or refactor must have an associated issue.  Small changes can be lumped with already existing issues, for example: minor cleanup, comments, and small bugs found in the process of pursuing larger issues.  Code changes without associated issues in the tracker will not be accepted.  You are welcome to open, assign, and close your own issues with the caveat that someone knows what you are working on.  Don't simply make up your own issues/work.

Additionally, because most individuals have read/write permissions, manipulation of issues is permitted.  This is due to the settings provided by Git and there is nothing to be done about it.  That means, you could close someone else's issue.  The simple rule is you do not alter an issue opened by another individual.  You can obviously comment, but for example, closing another individual's issue without their consent is unacceptable.  Coordinate with the individual if possible to get the issue closed.

# Required Format
All issues must follow the format shown below.  If you are unfamiliar with wiki markup, click edit at the top of the page to see how to generate the format below. An issue template is provided when you go to the Issues page.  (Spoiler: the headings are done with ##)
***
## Expected Behavior
Self-Explanatory.

## Actual Behavior
Self-Explanatory

## Possible Solution
Self-Explanatory

## Steps to Reproduce the Problem
Self-Explanatory.  Ideally, bullet or numbered list.

## Specifications
Platform, machine specs, anything else you think might be relevant.
***

# Labels
Your issue will also require labels. There are numerous labels in the issue tracker.  They are broken down into a number of categories.  You should include at least three labels.  One from the identifier, priority, and issue type category.  Any labels beyond that are optional and case dependent.  The labels are currently divided as follows:

* **Identifier**: at least one that describes what the issue is related to from the following:
  * cmake
  * core-gcode
  * core-geometry
  * core-graphics
  * core-slicing
  * core-threading
  * core-ui
  * distribution
* **Priority**: one that describes the relative priority
  * low-priority
  * mid-priority
  * high-priority
* **Issue Type**: at least one that describes the type of issue
  * bug
  * feature
  * wishlist
* **Other**: these can be added on a case-by-case basis if you feel it applies
  * help-wanted
  * hotfix
  * invalid
  * needs-information
  * needs-review
  * on-hold
  * work-in-progress

If you are unsure of which label to pick, all labels have additional descriptions in the issue tracker.
