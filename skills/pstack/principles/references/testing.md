# Testing

Judge the test against two changes:

1. Break a promised result, omit an effect, or perform it twice. Would the test fail?
2. Reorganize the internals without changing observable behavior. Would the test still pass?

If not, drive the behavior through the consumer's interface. Derive the expected result from the contract, not the implementation or a fixture the test just built.

An external call can be behavior. If an empty cart must never charge, assert that the payment service received no charge. Pair it with a payable cart that produces one charge so the test proves it can detect the effect. Which private helper calculated the total is not part of that contract.

## Test-driven development

When the user or project requires test-first work, write a test for one observable outcome. Confirm it fails for the expected reason, implement that behavior, then refactor while it stays green.
