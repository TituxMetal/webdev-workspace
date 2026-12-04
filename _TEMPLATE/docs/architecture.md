# Architecture

> **Template.** Replace every `{…}`, then delete this line.

This page records **this product's** architecture. It is not a template to copy
from another project. State the constraints first; the shape follows.

## Product constraints

{The constraints that justify the shape. Example: sessions and invites are server
state, so the web cannot hold them. A simple React app may have no server at all;
say so.}

## Modules and boundaries

{The product's vocabulary modules, and what each one owns. For a simple frontend,
these are features, not layers.}

## Dependency direction

{Which module may import which. If the project has no layers, say so: features
import shared; pages compose features.}

## Data flow and server/client split

{Where the data lives, who owns it, and how it reaches the UI.}

## Test seams

{The public seams the tests exercise: domain functions, HTTP in-process, component
behaviour, browser. Name only the seams this project actually has.}

## Deviations from the selected stack profiles

{What this project does differently from its `STACKS/<technology>.md` profiles,
and why. If there are none, write "none".}

## Decisions

{Link the ADRs for decisions that are expensive to undo.}
