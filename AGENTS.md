# Contributor guidance

This project follows an operator-provided, authorized local policy bundle. Before making any change, retrieve the exact approved policy revision and task contract supplied at task intake. If either cannot be retrieved, or its pin does not match the authorized value, fail closed: stop and report the blocker.

Keep changes within the approved task scope. Run `npm test`, `npm run typecheck`, and `npm run build` as applicable, and report results honestly. Open a pull request for review; never push directly to `main`.
