# <Feature Name>

Builds on: <the overview sections this feature builds on>. Related: <other design docs>. Link them instead of restating them. Omit Builds on when there is no overview, and Related when there are no related docs.

## Summary

One to three sentences: what the feature is and what it adds to the product.

## Goals

What end users should feel, decide, or be able to do. Tie each to a goal the overview states, where it applies.

## <End User> Experience

Name the heading after the project's end users (Player Experience, Customer Experience). A short second-person walkthrough of a typical moment with the feature: "You spend your last coins on an upgrade and notice your teammate falling behind..." Cover the main loop once; edge cases go in Rules. When different kinds of end users experience the feature differently, write one walkthrough for each.

## Rules

One behavior per bullet, grouped by topic.

### <Topic>

- <rule>

### Edge Cases

The situations where this feature's rules could go either way, such as an action interrupted by a state change, a limit reached, a different number of participants, a participant leaving, or who else sees or is affected by the action.

## Properties

| Property | Default | Effect when raised |
|----------|---------|--------------------|
| `<PlainName>` | <value> | <effect the end user notices> |

## System Interactions

One bullet per system the feature affects or depends on, named as the overview names it: the dependency and its effect, including on balance or cost.
