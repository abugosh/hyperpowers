---
name: testing-anti-patterns
description: Use when writing or changing tests, adding mocks - prevents testing mock behavior, production pollution with test-only methods, and mocking without understanding dependencies
---

<skill_overview>
Tests must verify real behavior, not mock behavior; mocks are tools to isolate, not things to test.
</skill_overview>

<rigidity_level>
LOW FREEDOM - The three laws are absolute. They bind whoever writes a test, and they are what a reviewer holds a test to.
</rigidity_level>

<when_to_use>
- Before adding a mock, an assertion on a mock, or a production method only tests would call
- When a test is failing and mocking something looks like the way out
- When reviewing whether tests can actually fail
</when_to_use>

<the_iron_laws>
## Law 1: Never test mock behavior

Before any assertion that touches a mock, ask whether it checks the component or the mock. If the mock, delete the assertion, or unmock the component and assert what it does.

```rust
// ❌ Passes even if RequestHandler does nothing
assert!(handler.service().is_mock());

// ✅ Fails when the handler breaks
let handler = RequestHandler::new(Box::new(TestApiService::new()));  // real implementation or full fake
assert_eq!(handler.process_request("data").status, StatusCode::OK);
```

The same defect in other clothes: `expect(component.database).toBe(mockDb)`, `assert_eq!(service.database().connection_string(), "mock://test")`, an assertion on a `*-mock` test ID.

## Law 2: Never add test-only methods to production

Before adding a method to a production class, ask whether only tests would call it. If so, put it in the test utilities. Ask too whether the class owns that resource's lifecycle; if not, it is the wrong class for the method.

Signs: `reset()`, `clear()`, or `cleanup()` with only test callers; a method added "for testing". Someone will eventually call it in production.

```rust
// ❌ In production code, called only by tests
impl Connection { pub fn reset(&mut self) { self.pool.clear_all(); } }

// ✅ In tests/test_utils.rs
pub fn cleanup_connection(conn: &Connection) { /* clear test data */ }
```

## Law 3: Never mock without understanding

Before mocking a method, name the side effects of the real one and whether this test depends on any of them. If it does, mock lower, at the slow or external operation, or use a double that keeps the behavior. If you cannot say what the test depends on, run it against the real implementation first, watch what has to happen, then add the least mocking at the right level.

```rust
// ❌ The mock swallows the config write that duplicate detection reads
let mut config = MockConfigManager::new();
config.expect_add_server().returning(|_| Ok(()));
config.add_server(&server).unwrap();
assert!(config.add_server(&server).is_err());  // can never pass

// ✅ Only the slow file I/O is mocked; duplicate detection is real
let config = ConfigManager::new_with_fs(MockFileSystem::new());
config.add_server(&server).unwrap();
assert!(config.add_server(&server).is_err());
```

"I'll mock this to be safe" and "this might be slow, better mock it" both mean the dependency is not understood yet.
</the_iron_laws>

<additional_anti_patterns>
**Incomplete mocks.** A mocked response carries every field the real API returns, checked against the real schema, not only the fields this test reads. Downstream code consumes the rest.

**Over-complex mocks.** Mock setup longer than the test logic, everything mocked to get to green, or a test that breaks when the mock changes: consider an integration test with real components, which is often simpler.
</additional_anti_patterns>

<verification_checklist>
- [ ] No assertion checks that a mock exists or how it is configured (`is_mock()`, `is MockType`)
- [ ] No production method exists only for tests
- [ ] Every mock has a reason you can state, sits at the lowest level that works, and keeps the side effects the test depends on
- [ ] Mocked responses match the real schema completely
- [ ] Mock setup is no longer than the test logic
- [ ] The test was seen failing against real code before anything was mocked (hyperpowers:test-driven-development)
</verification_checklist>

<integration>
**Requires:** hyperpowers:test-driven-development.

**Preloaded by:** the reviewer and code-reviewer agents. **Used by:** hyperpowers:test-driven-development when writing the failing test.
</integration>
