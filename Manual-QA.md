# Manual QA Guide

## Workflow

1. Go to https://github.com/orgs/haskell/projects/3/ and pick a ticket in the "Waiting" column;
2. Assign yourself to it and follow the instructions **QA Notes** section on your local copy of the `cabal` command-line tool;
3. Move the ticket to the "Testing" column;
4. Signal any problem you encounter while following the instructions to the author of the PR or the ticket.
   You may encounter problems because the author has not been precise enough, or because some things
   were implicitly assumed (global configuration, presence of other tools, etc);
5. Once you can confidently reproduce the instructions without problems, move the item to the "Testing Approved" column;

Rinse, and repeat.