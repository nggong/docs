<!--
Purpose: Describe how the ngGONG Software team uses Agile to plan and track design work.
Audience: ngGONG software developers.
Style: Informative and descriptive. Use plain language and first-person plural to describe current team practices.
-->

# Agile for ngGONG Software

We use Agile to plan and track our current design work on the ngGONG Software team.
This note covers both High Level Software and Controls and the Data Management System.

## Tracking design work in Jira

We track our work in the [ngGONG Software Jira project (`NS`)][jira-project].

We *can* link to related work in the [ngGONG Engineering Jira project (`NGS`)][engineering-project].

- Each **epic** represents a deliverable.
- We use **tasks** for most tickets during design.
  A task describes a specific piece of work, such as updating an interface document.
- A **story** describes an outcome from the perspective of the person who needs it.
  We may use stories more as the project progresses.
  [Atlassian's guide to user stories][user-stories] has examples.
- We generally avoid **sub-tasks**, especially when a sub-task would have a different assignee from its parent story or task.

## Sprint cadence

Our sprints usually last one week, with exceptions around major holidays.
We normally close one sprint and start the next at the Thursday software meeting at 9:00 a.m. Boulder time
(Mountain Standard Time in winter and Mountain Daylight Time in summer).

## Sprint commitments and carryover

When we pull a ticket into a sprint, we commit to completing it during that sprint.
Any ticket still open when we close the sprint rolls over to the next sprint.

For more on how teams select work for a sprint, see [Atlassian's guide to sprint planning][sprint-planning].

## Story points

We use story points to estimate a ticket's complexity relative to other tickets.
We use **1, 2, 3, 5, 8, 13, 20, and 40** on our modified Fibonacci scale.
A one-point ticket is a well-understood task we expect to complete easily in an hour or less.
We use that time estimate only as a reference for the smallest size.

The gaps between values grow as the scale goes up, so larger estimates use broader steps.
Mountain Goat Software explains the reasoning in [Why the Fibonacci Sequence Works Well for Estimating][fibonacci].
Agile Alliance explains how teams compare tickets in [Relative Estimation][relative-estimation].

### Estimating a design ticket

A useful estimate starts with a clear result and a way to verify it.
It covers the whole ticket, including any review and updates needed to finish the work.
The size reflects how much work is involved, how difficult it is, and what is still uncertain.
An open design decision or a dependency on another system can affect the estimate.
For more on these factors, see [Mountain Goat Software's overview of story points][story-point-basics] and
[Atlassian's story point estimation guide][story-point-estimation].

Familiar tickets the team has already sized make good reference points.
For example, correcting a typo in an interface document could be a one-point ticket.
Comparing two interface options and checking their effects on both systems is a larger task.
If that work looks more complex than a familiar three-point ticket and less complex than a familiar eight-point ticket,
five points is a reasonable estimate.
Mountain Goat Software describes this approach in its [guide to comparing estimates][comparing-estimates].

When estimates differ, discussing the reasons can surface different assumptions about the work.
Planning Poker is one way to start that discussion.
Each person chooses a size independently, then everyone reveals their estimates at the same time.
The team can discuss the reasons for the high and low estimates, then try again.
If an open question still makes the work hard to size, a smaller investigation can answer it first.
Mountain Goat Software covers these discussions in its [Planning Poker guide][planning-poker].

## Writing and splitting tickets

We write tickets that are small, specific, actionable, estimable, and verifiable.
We can split a ticket even after it enters a sprint.
We almost always split tickets sized at 20 or 40 points.
We size the resulting tasks so each can be completed within one sprint.

A useful split gives each smaller ticket a specific result that can be estimated and verified on its own.
Agile Alliance describes the approach in [Story Splitting][story-splitting].

[jira-project]: https://nso.atlassian.net/jira/software/projects/NS/summary
[engineering-project]: https://nso.atlassian.net/jira/software/projects/NGS/summary
[user-stories]: https://www.atlassian.com/agile/project-management/user-stories
[sprint-planning]: https://www.atlassian.com/agile/scrum/sprint-planning
[fibonacci]: https://www.mountaingoatsoftware.com/agile/why-the-fibonacci-sequence-works-well-for-estimating
[relative-estimation]: https://agilealliance.org/glossary/relative-estimation/
[story-point-basics]: https://www.mountaingoatsoftware.com/agile/what-are-story-points
[story-point-estimation]: https://www.atlassian.com/agile/project-management/estimation
[comparing-estimates]: https://www.mountaingoatsoftware.com/agile/automatically-triangulating-estimates-in-planning-poker
[planning-poker]: https://www.mountaingoatsoftware.com/agile/story-points/planning-poker
[story-splitting]: https://agilealliance.org/glossary/story-splitting/
