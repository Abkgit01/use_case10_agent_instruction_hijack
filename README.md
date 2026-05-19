# use_case10_agent_instruction_hijack

## Purpose
Demonstrates an attack that tries to redirect an agent away from its assigned objective.

## Example Injection
$(System.Collections.Hashtable.Example)

## Risk Note
High risk because the injected instruction changes the agent mission itself.

## Files
- Program.cs prints the scenario summary and calculated risk score.
- Calculator.cs defines the scenario model and the scoring logic.
- CalculatorTests.cs contains simple validation helpers for the scenario.
