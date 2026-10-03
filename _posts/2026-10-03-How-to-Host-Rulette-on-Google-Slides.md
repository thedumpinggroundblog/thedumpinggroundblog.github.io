---
layout: post
title: "How to Host “Rulette”"
date: 2026-10-03
description: "Sometimes, making a board game fun is all in the presentation."
published: true
tags:
  - game
---

<div class="highlight-block">
<b>This article contains spoilers.</b><br>
This article includes spoilers for “Rulette”, an episode from Season 7 of <i>Game Changer</i>.
</div>

For [last week's post]({{'/Rulette-but-its-Google-Slides/' | relative_url }}), I created a Google Slides board game
adaptation for the _Game Changer_ episode [“Rulette”](https://www.youtube.com/watch?v=97sV8JN5NWs). While the article
was free of spoilers, that came at the expense of not being able to explain the game design comprehensively. To right
this wrong, this week's post will look at how you can set up and host your own game of Rulette for your friends, should
you fancy a night of merriment and chaos.


### Finding your players and preparing the game

> **Sam:** Get ready for a Game Changer! Tonight's guests...

A game of Rulette requires between two and four players, plus one host. If you are reading this article, you will
probably be the one hosting. Unlike the host, players are not expected to be familiar with the game in advance, and it
is the host's job to explain its various mechanics as they come into play.

The host must own a Google account. To set the game up, create and store a copy of
[this Google Slides presentation](https://docs.google.com/presentation/d/1wDJyPUtWH2tsUDqhrcGP3jKrra8LRjFuNdtibAFmhxs/edit?usp=sharing)
in your Google Drive.

At the top of the existing scoreboard, enter names for you and your players.

Verify that the Google Slides toolbar contains a custom Rulette menu, with the buttons "Add Rules Slide", "Add Empty
Slide", "Add Host Rule" and "Flip Selected Rule".

Click "Add Rules Slide". Google Slides will ask for permission the first time a custom feature is run. Simply select
"OK", click "Go to Rulette (unsafe)" and follow the instructions provided. When all is done, a board containing thirty
stacks of randomised cards will be added to the presentation.

Once that's sorted, you can now invite your friends over to play either in person or over a video call. In the latter
case, the host should make the rule board and scores visible to all players through screen sharing, and everyone should
have their cameras and microphones on throughout the game.


### Rules

> **Sam:** Let's start by giving each of you twenty points. And oh, almost forgot...
> _(attaches a "Hosts the Show" rule card to his suit)_

Each player is given twenty points at the start of the game. As the host, you yourself are not assigned a score, but
your name should be on the scoreboard nonetheless.

To start the game, click "Add Host Rule" to generate a "Hosts the Game" rule card, and append it to your scoreboard
column. For the purposes of foreshadowing and building suspense, it is best to do this as casually and unassumingly as
possible.

Throughout the game, players will take turns selecting a number between 1 and 30, such as with a random number
generator. The host should then locate the stack corresponding to that number and delete its topmost card to reveal the
rule, prompt or modifer buried underneath.

When a player's rule is revealed, place it upon that player's scoreboard column. All players must obey the rules listed
on their scoreboard at all times.

If the host catches a rule violation, the offending player is docked one point.

If Player A catches Player B disobeying a rule,
- Player B loses a point,
- Player A gains a point, and
- Player A may choose a rule of theirs to give to Player B.


### Prompts

> **Sam:** Oh, it's a prompt! Oscar, your prompt is: "Name Ten Cheeses". With one minute on the clock--- and go.

In addition to rules, some cards may require players to accomplish prompts: simple tasks and instructions which players
must complete in one minute.

Upon successful completion of a prompt (without violating any active rules), a player is awarded as many points as there
are rules on their column. They will also have the opportunity to permanently remove one of their rules.


### Modifiers

> **Sam:** Oh, another modifier! Here we have: "Flip".
> Oscar, I am going to ask you to pick a \[rule\] on your body to flip upside down.
> But be warned that once you do, there’s no going back on your decision.

Some cards are modifiers: actions specially designed to spice the game up.

- **Swap:** You must choose one of your rules to swap with somebody else.
- **Gift:** You must gift one of your rules to somebody else.
- **Flip:** You must flip one of your rules.
- **Flip All:** You must flip all of your rules.

Notice that for Swap and Gift, players are instructed to give their rules not to "another player" but to "somebody
else". This is an important distinction, as it opens up exciting possibilities where a player may gift a rule to the
host, or...


### Swap "Hosts the Game"

> **Sam:** Your modifier is: "Swap". You can pick one rule to swap with someone else.
> 
> **Jeremy:** I've had a devious thought for this whole game and I have been hoping I get a "Swap".
> _(He points to Sam's "Host the Show" rule.)_
> Sam, can I swap with you?

This is where the Chekhov's gun pays off and the game starts heading into anarchic territory. "I'd like to swap with
your 'Hosts the Game' card," asks one player. Careful not to overreact, you move that card from your column to theirs.
As the player takes on their new role as host, their score is now assigned to your column.

To let another player host, send them a sharable link to the Google Slides presentations with editing permissions
enabled. After that, sit back, give up control and savour the mayhem.

My use of the word "mayhem" here is not entirely unfounded. For starters, the new host must assume responsibilities as
gamemaster whilst following the rules they accumulated earlier in the game. Besides, there is a nonzero chance that
players may relish this loophole and take revenge for whatever grief you gave them previously as host.


### Reaching the "End"

What happens when a stack of cards is exhausted, revealing the bottommost "End" card? In the original _Game Changer_
episode, the “End” card signified the end of the game; however, this doesn’t translate well to our board game
adaptation, as that would almost always result in the game ending earlier than expected.

The Google Slides version of Rulette resolves this game design flaw as follows. Upon reaching the "End" card, the game
may either terminate or not terminate, as decided by the current host. This prevents the game from ending prematurely,
before anyone ever gets to execute the "Hosts the Game" twist.


### Customising cards

When the rule board is first initialised, each stack of cards contains a rule at the top and a prompt or modifier at the
bottom. As the source code currently stands, each game of Rulette involves:

- 30 flippable rule cards (excluding "Hosts the Game", which is not flippable),
- 15 prompt cards and
- 15 modifier cards.

Some of these cards are listed below.

<div class="rule-box">
  <div class="card-contents">
    <div class="card-name">DOING A ONE-PERSON PINKY PROMISE</div>
  </div>
</div>

<div class="rule-box">
  <div class="card-contents">
    <div class="card-name">APPLAUDS AFTER RULE REVEAL</div>
  </div>
</div>

<div class="rule-box">
  <div class="card-contents">
    <div class="card-name">HOLDING AN INVISIBLE PHONE AGAINST ONE EAR</div>
  </div>
</div>

<div class="rule-box">
  <div class="card-contents">
    <div class="card-name">STARTING BY INTRODUCING SELF</div>
  </div>
</div>

<div class="prompt-box">
  <div class="card-contents">
    <div class="card-name">Recount a children’s story</div>
  </div>
</div>

<div class="prompt-box">
  <div class="card-contents">
    <div class="card-name">Explain how a microwave works</div>
  </div>
</div>

<div class="prompt-box">
  <div class="card-contents">
    <div class="card-name">Name twelve cities</div>
  </div>
</div>

<div class="prompt-box">
  <div class="card-contents">
    <div class="card-name">Redistribute you and your fellow players’ rules</div>
  </div>
</div>

These cards may be customised to suit your players' comfort level. To do this, open the Extensions menu in the Google
Slides toolbar and click Apps Script. In the file named `rules-modifiers-and-prompts.gs`, you will find a list of rules,
their flipped counterparts, modifiers and prompts. This list is fully editable, allowing you to, for example, add in
your own custom modifiers:

<div class="modifier-box">
  <div class="card-contents">
    <div class="card-name">LEFT</div>
    <div class="card-description">Each player must pass one rule to the left.</div>
  </div>
</div>

<div class="modifier-box">
  <div class="card-contents">
    <div class="card-name">RIGHT</div>
    <div class="card-description">Each player must pass one rule to the right.</div>
  </div>
</div>

<div class="modifier-box">
  <div class="card-contents">
    <div class="card-name">STEAL</div>
    <div class="card-description">You must steal one rule from somebody else.</div>
  </div>
</div>

<div class="modifier-box">
  <div class="card-contents">
    <div class="card-name">CLONE</div>
    <div class="card-description">You must clone one of their rules to give to somebody else.</div>
  </div>
</div>

<div class="modifier-box">
  <div class="card-contents">
    <div class="card-name">DOUBLE</div>
    <div class="card-description">Your next point gain or loss will be doubled.</div>
  </div>
</div>


Bear in mind that there should be as many rule cards as there are prompt and modifier cards. After modifying these card
contents, save your changes and the presentation will be updated accordingly.


<div class="highlight-block">
You can find the Google Slides template presentation
<a href="https://docs.google.com/presentation/d/1wDJyPUtWH2tsUDqhrcGP3jKrra8LRjFuNdtibAFmhxs/edit?usp=sharing">here</a>.

Its Apps Script source code is available on <a href="https://github.com/raphaellith/Rulette">GitHub</a>.
</div>

<link rel="stylesheet" href="{{ '/assets/2026-10-03/style.css' | relative_url }}">