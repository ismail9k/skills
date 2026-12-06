# Architecture

<One sentence: what kind of system this is. Reasons are in [decisions](decisions.md).>

## Overview
<The whole system in a paragraph, or a small diagram: what runs where, and what talks to what.>

## Main parts
| Part | What it does | Where it lives |
| --- | --- | --- |
| <name> | <its one job> | <path> |

## How data moves
<One or two real flows from start to end, naming the files they pass through. Where data is stored, and what must never be lost.>

## Outside services
| Service | Used for | Configured in |
| --- | --- | --- |
| <name> | <what breaks without it> | <file, or the environment variable's name> |
