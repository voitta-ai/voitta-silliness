```
Voitta Silliness Working Group                              G. Golberg, Ed.
Request for Comments: 0252                                   Voitta Silliness
Category: Experimental (Rest)                                     1 Jan 2027
Companion to: RFC-6XX
Obsoletes: "just one quick approval"
```

# Shabbot: Human Out of the Loop

## Preparing the work so that it can be put aside

### Status of This Memo

This is a Voitta Silliness RFC, not an Internet standard or a halakhic
ruling. The sources are real. The proposed software behavior and its
application to autonomous agents are this memo's argument.

The number comes from Orach Chayim 252. The argument gets more difficult
when it reaches 306:8. Dependency resolution has been unusually productive.

### Abstract

An agent can keep working while its owner rests. It can also keep its
owner mentally at work without sending a single notification.

This memo proposes arranging ordinary, deferrable agent work before
Shabbat so that the person can put it aside. Work already established as
permissible to run unattended may continue within previously granted
authority. Decisions reserved to the human wait. Where knowing that work
continues would itself keep the owner occupied with it, the arrangement
includes a deliberate pause.

The target is an absence the system can support and the person can trust.
A perfectly quiet approval queue is only part of that requirement.

---

## 1. The Denominational Failover Proposal

The joke that prompted this memo proposed a Shabbat-compliant agent that
hands its unfinished work to another agent raised Catholic. An enterprise
plan and a subsequent denominational migration followed.[^origin]

The architecture practically writes itself: a religion field, a routing
table, and an ecumenical incident nobody wants to own.

There is a real question underneath it. We can prepare work in advance;
some processes may continue without us; some decisions can wait. An agent
should be able to respect that arrangement without needing a baptismal
certificate in its secrets manager.

Even the literal human handoff would require more care than the joke's
premise: Maimonides' general rule against asking a non-Jew to do work on
one's behalf on Shabbat includes instructions given beforehand.[^handoff]
Assigning a model a religious persona settles none of those questions.

The useful starting proposal is therefore:

> Before Shabbat, give instructions that let the agent continue whatever
> has already been permitted and authorized, and let everything requiring
> a fresh decision from you wait. Arrange this well enough that you can
> leave the work alone.

The last sentence is where the trouble starts.

## 2. The Machine Continues

Maimonides distinguishes work begun before Shabbat that completes by
itself from work performed on Shabbat. His examples include irrigation;
the chapter also sets restrictions on particular arrangements.[^rambam]

Orach Chayim 252 makes a similar distinction. Section 5 permits water
opened beforehand to keep flowing and says that a person is not required
to have their utensils rest. The Rema's gloss records disagreement
about noisy mills and separately treats a clock set beforehand.[^252]

These passages establish that prior setup and subsequent automatic
operation are meaningful categories. They also make it impossible to
honestly summarize the entire subject as `automatic = permitted`.

For this proposal, the permissibility of each activity is an input. The
protocol does not determine it. Its job begins with an arrangement already
chosen: this work may continue, within these limits; that work will wait.

But an agent capable of investigating a problem, producing a proposal,
and discovering further work introduces another consideration. Its owner
can remain invested in what might be happening next. That may be worry.
It may equally be interest, anticipation, or the pleasure of progress.

The absence of a request for input does not settle whether the person has
put the work aside.

## 3. The Human Continues Too

Imagine preparing an entirely authorized investigation on Friday. The
agent has bounded access, a spending limit, and instructions to defer any
decision outside its authority. It will neither contact you nor change
anything that needs your approval.

You spend lunch wondering whether it has found the cause. You mentally
compare the fixes it might suggest. You rehearse the answer you will give
when you return.

The notification count is zero. You are doing a design review in your
head. Congratulations: the interface is now entirely wireless.

This is why the spirit of Shabbat belongs inside the question. A design
that removes interruptions can still leave a person absorbed in the work
they know is proceeding. That possibility matters even when the work
itself has been determined permissible.

Orach Chayim **306:8** states the distinction with remarkable directness:
thinking about business is permitted, yet for *oneg Shabbat* it is a
mitzvah to set those thoughts aside and regard one's work as completed.
Both parts belong to the text.[^306]

Rashi, commenting on Exodus 20:9, likewise says to regard the work as
completed when Shabbat arrives, so that thoughts of it can be put
aside.[^rashi]

The application to software is ours: an unfinished task can be properly
left until later. The person need not mentally remain its scheduler.

Nor does the time set aside need to earn its place by producing more
work in the background. Leaving something undone is an acceptable
outcome here, even when continuing would be useful, fascinating, or
efficient. Otherwise we have arranged a very elaborate way to keep the
working day going.

This does not require falsely marking the ticket `DONE`. A truthful
`WAITING` can support the decision to stop. Nor does it imply that every
running device must be shut down. The practical question is which
arrangement allows this person to leave this work alone.

Sometimes a trusted, bounded process continuing is precisely what makes
that possible. Sometimes knowing that it has been paused is what does.
The choice belongs to the person beforehand. A model will not infer it
from their typing speed and award them a Sabbath Engagement Score.

### 3.1 Curious Without a Scorecard

Someone can be captivated by the work simply because it is interesting.
A joke reveals a distinction; the distinction suggests an experiment;
the experiment produces another question. No productivity target is
needed to keep that sequence going. A roast can even start it. A joke
that produces only laughter has also fulfilled its purpose.

The marriage-OKR article at What Matters describes a couple organizing
their relationship around objectives for mind, body, and soul, tracked
in a spreadsheet. They report that the arrangement helped them.[^okrs]
Their chosen accounting is not a prerequisite for taking an interest in
things. Curiosity and play can be worthwhile without a scorecard, just
as putting work aside need not be justified by increased output later.

In *Eventual Consistency Is the New Agile*, the argument is that cheaper
incremental execution leaves integration and judgment as the expensive
part: someone still owns what converges, what conflicts, and what gets
discarded.[^consistency] Applied here, agents can lower the cost of
following an interesting tangent while leaving its human owner with
more possibilities to consider. The person may welcome every one of
them. Their attention is still involved.

Joel Spolsky's *Fire And Motion* connects steady progress on one's own
work with resisting the distractions that competitors impose through
technological churn.[^motion] Our extension is that even discoveries
from one's own agents can keep pulling attention toward the next thing.
The pull may be entirely welcome. Choosing when to follow it remains a
real choice.

Shabbot gives that choice a time boundary. Being curious does not oblige
you to find out immediately. The next interesting question can wait
without becoming any less interesting. Eventual consistency has room
for "after Shabbat."

## 4. The Arrangement Beforehand

The proposal covers ordinary work that can wait. Before the chosen
window begins, establish:

1. **The window.** Its start and end, using the person's selected times and
   practice. A scheduler receives explicit instants; this memo does not
   substitute a universal Friday cron expression for that choice.
2. **What continues.** The activities already established as permissible
   to leave running, their existing permissions, their limits, and the
   discretion delegated to the agent.
3. **What pauses.** Work the person chooses to suspend, including otherwise
   permissible work whose continuation would keep them occupied with it.
4. **Where work stops.** The decisions reserved to the human, the points
   at which state can be preserved, and the behavior on an unexpected
   condition. A foreseeable question should have somewhere to wait.
5. **How the person returns.** A durable account of outcomes and pending
   decisions, available when they choose to resume.

The preparation should end with something intelligible: these jobs may
continue; these are paused; these questions are saved; nothing in this
arrangement depends on your checking in.

If reaching that state requires the owner to supervise an uncertain
shutdown all evening, the preparation has not achieved its purpose.
Choose the checkpoint, drain, or pause behavior early enough to complete
it before the window begins.

## 5. Operational Requirements

Uppercase requirement words use the meanings of BCP 14. They specify this
proposed protocol, not religious obligations.[^bcp14]

### 5.1 Authority survives absence; it does not grow

The agent MAY exercise discretion already granted to it. Choices within
that discretion remain authorized under this protocol during the window.

A step requiring fresh human authorization MUST wait. The agent MUST
preserve the question and enough context to answer it later, and MUST
stop work dependent on that answer. Independent work MAY continue only
if the prior arrangement permits it.

Silence MUST NOT count as consent. A deadline MUST NOT expand authority.
Another agent's agreement MUST NOT substitute for the required human
decision. Changing the assistant's denomination has no effect on any of
these rules.

### 5.2 A deliberate pause means a deliberate pause

Work designated for suspension MUST remain suspended for the window.
New triggers for that work MUST be held or handled according to the
previously chosen policy. A worker restart MUST preserve the pause.

Quietly running the suspended work because the result might delight its
owner is a failure. The instruction was to leave it until later. Surprise
productivity is not an exception.

For work allowed to continue, scope and resource limits MUST remain in
force. Failure to finish within them leaves a saved result or pending
question. The agent MUST NOT manufacture a larger mission to keep busy.

### 5.3 The human is unavailable by design

During the window, the system MUST NOT solicit ordinary work approvals,
send progress updates to the absent owner, or try another channel because
the first one is quiet. Pending decisions remain durable internal state.

The request for silence applies to every participating agent and relay.
A coordinator cannot satisfy it by subcontracting the interruption.

The human's absence MUST NOT be recorded as refusal, failure, or approval.
It is the condition the arrangement was prepared to accommodate.

### 5.4 Return is not automatic approval

After the window, completed work and pending questions MUST remain
available for review. The system MUST NOT treat the end time as permission
to execute a previously blocked action.

Before an approved action proceeds, its relevant assumptions must still
hold. A decision prepared on Friday may concern a world that has changed.
Expired permissions and stale proposals do not improve with storage.

The person chooses when to engage with the summary. Reaching the end of
the window is not a summons to an immediate retrospective.

## 6. One Example, Two Arrangements

Consider an agent investigating an intermittent software fault. Assume
the relevant unattended activity has already been determined permissible.
The owner has authorized analysis and draft recommendations, but reserves
production changes for human approval.

| Arrangement chosen beforehand | Behavior during the window | What the owner knows on leaving |
| --- | --- | --- |
| Bounded continuation | Investigate within the existing scope and budget. Save findings. Defer production changes and any new authorization. | It can do the agreed work and stop without me. |
| Deliberate pause | Preserve the current state before the window. Hold further investigation until the specified resumption policy allows it. | The investigation is put aside. There will be no new findings for me to mentally chase during this window. |

Neither choice is a universal ruling about AI on Shabbat. They are
different operational arrangements responding to the concern in Section
3. The owner may choose different arrangements for different activities.

An agent can be functioning exactly as instructed while the owner finds
the first arrangement unsuitable for putting work aside. That is useful
feedback for the next arrangement. It does not require inventing a
software fault or declaring the person bad at resting.

## 7. The Acceptance Criterion We Cannot Automate

Restart behavior, scope limits, saved decisions, and suppressed
interruptions can be checked. A useful implementation exercise makes the
owner unavailable, then introduces a question outside the agent's
authority: it should wait correctly and retain that state after a restart.

There is a further question for the person afterward: did the arrangement
allow the work to be put aside? Software telemetry cannot answer it.
Silence might mean rest, distraction, or a complete imaginary incident
response conducted over lunch.

The system can honor the chosen boundary. It cannot certify the
experience of Shabbat. Sending a questionnaire during Shabbat to ask
whether the owner is successfully disengaged is left as an exercise for
the enterprise team.

## 8. Relationship to RFC-6XX

This repository's [Human-In-The-Loop RFC](RFC-6XX-human-in-the-loop.md)
makes a pending human decision explicit and gives it a durable resource.
Shabbot takes the next step: the human may intentionally be unavailable,
and the system must be able to wait without recruiting them back in.

The companion is conceptual; Shabbot requires no new HTTP status codes.

The human still has authority. Exercising it includes deciding in advance
that certain decisions will not be made now.

Even `yes sg` can wait.

## 9. Closing the Laptop

The initial engineering question was how to let the machine work without
requiring the human's intervention. The deeper question includes the
person who knows the machine is working and remains absorbed in it.

That is why preparing a pause belongs beside preparing automation. It is
also why the source about putting business thoughts aside belongs beside
the source about letting water continue to flow.

The purpose of preparing the work is to make it possible to put the work
aside.

The working group recognizes the irony of turning that sentence into a
protocol specification. It has nevertheless deferred the implementation
ticket. That, for once, is the intended result.

Go touch grass. Arrange **beforehand** that the bot will not mow it while
you do. *Pikuach nefesh* should not be your lawnmower's exception
handler.[^life]

---

## Sources and Attribution

[^origin]: @paularambles, Shabbot joke thread dated 1 January 2027,
    supplied as a screenshot in the discussion that prompted this memo.
    Credit is for the comic premise; no live post URL was supplied or
    independently verified. The protocol proposed here is our addition.

[^handoff]: Maimonides, *Mishneh Torah*, Hilkhot Shabbat
    [6:1](https://www.chabad.org/library/article_cdo/aid/935206/jewish/Shabbat-Chapter-Six.htm).
    This is the general prohibition on directing a non-Jew to perform
    work on one's behalf during Shabbat, including directions given
    beforehand; it is not a survey of the subject's conditions and exceptions.

[^rambam]: Maimonides, *Mishneh Torah*, Hilkhot Shabbat
    [3:1–3](https://www.chabad.org/library/article_cdo/aid/935202/jewish/Shabbat-Chapter-Three.htm).
    Prior initiation and continuation of itself are distinguished from
    human work on Shabbat. The discussion includes restrictions aimed at
    preventing intervention in cooking.

[^252]: *Shulchan Arukh*, Orach Chayim
    [252:1, 5](https://en.wikisource.org/wiki/Translation:Shulchan_Aruch/Orach_Chaim/252),
    including Rema's gloss to §5. The gloss records the restrictive custom
    concerning noisy mills, room for leniency in a case of loss, and the
    separate treatment of a clock set beforehand.

[^306]: *Shulchan Arukh*, Orach Chayim
    [306:8](https://en.wikisource.org/wiki/Translation:Shulchan_Aruch/Orach_Chaim/306).
    The distinction between permitted business thoughts and the positive
    instruction to put them aside for *oneg Shabbat* is explicit. The
    extension to awareness of ongoing autonomous work is this memo's
    proposed application.

[^rashi]: Rashi on
    [Exodus 20:9](https://www.chabad.org/library/bible_cdo/aid/9881/showrashi/true/jewish/Chapter-20.htm),
    commenting on the instruction to perform all one's labor. Compare
    [Rashi on Exodus 20:9:1 at Sefaria](https://www.sefaria.org/Rashi_on_Exodus.20.9.1).
    The work is to be regarded as completed so that thoughts of it can
    be put aside; our `WAITING` example is an engineering analogy.

[^bcp14]: S. Bradner, [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html),
    *Key words for use in RFCs to Indicate Requirement Levels*;
    B. Leiba, [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html),
    *Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words*.
    Only uppercase uses carry those requirement meanings here.

[^okrs]: Dan and Melissa Murray-Serter,
    [*Truly, Madly, Deeply Committed to OKRs*](https://www.whatmatters.com/articles/relationship-marriage-okrs-goals),
    What Matters. Their account describes both the tracking system and
    the benefits they experienced. It does not establish that everyone
    ought to organize a relationship that way.

[^consistency]: Gregory Golberg,
    [*Eventual Consistency Is the New Agile*](https://blog.debedb.com/2026/07/30/eventual-consistency-is-the-new-agile/),
    especially the final section on integration and owning the merge.

[^motion]: Joel Spolsky,
    [*Fire And Motion*](https://www.joelonsoftware.com/2002/01/06/fire-and-motion/),
    6 January 2002. The extension from competitors' imposed distractions
    to the welcome pull of one's own agent work is ours.

[^life]: Maimonides, *Mishneh Torah*, Hilkhot Shabbat
    [2:1](https://www.chabad.org/library/article_cdo/aid/935201/jewish/Shabbat-Chapter-2.htm),
    on setting aside Shabbat restrictions in the face of danger to life,
    including doubt about such danger.
