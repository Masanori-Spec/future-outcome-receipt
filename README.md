# FutureOutcomeReceipt

[配布ZIPをダウンロード](./FutureOutcomeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline review of **already-completed, synchronous-only** Java CompletableFuture outcome changes. Refactoring a recovery handler into an observer or a composed stage can change whether a callback runs, whether a null is a normal value or failure, whether cancellation remains a cancelled future, or which exceptions are retained/wrapped/suppressed. Compare explicit observations and find the minimum permitted policy edit.

**No asynchronous processing is modeled or run.** No executor, application thread creation, thread pool, timeout, delayed task, external service, race, blocking input, pending future under test, arbitrary user callback/source or third-party dependency. Fixed local CompletableFuture instances are completed or cancelled before use; each returned stage must be already done before the probe calls join/get or a diagnostic handler. All test data is synthetic nullable small integers and standard exception types.

## Run

Python 3 standard library and OpenJDK **21.0.13.1** source-file launcher/compiler (verified Python 3.12.16/Linux). Unsupported Java, launch/timeout, not-done result, or native/model difference HOLD. Timeout is a tool transport guard, not a tested future timeout. Unzip to fresh paths:

    python3 -B future_outcome.py plan examples/01-cancel-vs-dependent-exception.json --out receipt.json --export replay
    python3 -B future_outcome.py check examples/01-cancel-vs-dependent-exception.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Plan/replay exit 0 certified, 3 HOLD, 2 invalid input/I/O. Check recomputes entire receipt including valid HOLD. No overwrite. Successful export includes standalone replay.py and FutureProbe.java, recipe, trace, observations, .final (normalized ASCII JSON outcome/value/raw/join/get errors, no appended LF), and .evidence.json. Standalone replay launches a new JVM. Use validated Python wrapper rather than unchecked direct native protocol.

## Important distinctions

- thenApply/thenCompose run only on normal completion, including normal null. exceptionally/exceptionallyCompose run only on exceptional/cancelled source. handle and whenComplete run for both; handle can replace the outcome with a normal value (including null), while whenComplete observes and normally preserves source outcome, subject to dependency exception wrapping.
- Direct cancellation is flagged cancelled, and join/get throw CancellationException directly. A following dependent may instead complete exceptionally with CompletionException whose cause is CancellationException, and isCancelled is false. Cancelled inner future returned by thenCompose/exceptionallyCompose likewise produces a dependent exceptional outcome, not necessarily direct cancellation.
- thenCompose/exceptionallyCompose callback returning an actual completed future with null value gives normal null; callback returning null **instead of a future** gives an exceptional dependent (NPE wrapped). A null callback reference itself is a synchronous NullPointerException when invoking the stage method, even if valid callback body would be skipped. Harness records that call exception, keeps previous future and proceeds with next site; not a claim uncaught errors continue.
- Callback body throw changes dependent outcome except whenComplete throwing on already failed/cancelled source. In that case source failure has priority, and observed JDK adds callback throw as suppressed to the original throwable; this suppression placement (outer wrapper vs underlying cause) is measured for the pin, not a universal CompletionStage suppression guarantee. Events serialize the input throwable before any callback-induced changes.
- join wraps an unwrapped failure in CompletionException (or exposes existing CompletionException); get uses checked ExecutionException and unwraps a CompletionException cause when present. Direct cancellation uses CancellationException. get may therefore omit an outer wrapper's suppressed failures while join observes them. No message/stack comparison.
- Diagnostic fixed handle callback on the already-done future captures raw value/throwable; it is a separate successful dependent used only for observation, not counted among operation events. Actual isDone/isCompletedExceptionally/isCancelled plus join and get checked at every stage. No actual external task runs, no completion timing or executor behavior tested.

## Contract v1

1..48 sequential sites, each old and 1..5 distinct choices; choice0 candidate. 1..6 independent fixtures, exactly kind/value/probes. kind success has value null or integer [-20,20]; kind failed_arg, failed_state, failed_wrapped, cancelled requires value null. These initialize completedFuture(value), failedFuture(IllegalArgumentException), failedFuture(IllegalStateException), failedFuture(CompletionException(IllegalArgumentException)), or a fresh future immediately cancel(false), respectively, before stage calls. Each probe is a distinct nonempty lowercase hex pattern of 1..8 bytes, max16.

Operation exactly op and arg (fixed modes):

| op | arg modes |
|---|---|
| thenApply | id, neg, zero, one, null, throw, null_callback |
| thenCompose | id, zero, null_value, failed, cancelled, null_stage, throw, null_callback |
| handle | id, zero, one, null, throw, null_callback |
| exceptionally | zero, one, null, throw, null_callback |
| exceptionallyCompose | zero, one, null_value, failed, cancelled, null_stage, throw, null_callback |
| whenComplete | observe, throw, null_callback |

id returns input value (failure handle receives null value too); neg negates nonnull input or returns null; zero/one return 0/1; null returns scalar null; null_value returns actual normally completed null future; failed returns already failed IllegalArgumentException future; cancelled returns immediately cancelled finite future; null_stage returns null future reference; throw throws new IllegalStateException in callback; null_callback passes null function/action reference; observe logs without throwing. No async overloads or arbitrary callbacks. Only the current stage is retained (prior snapshots are evidence copies, not retained future handles).

- Stage0 initial native outcome; later status ok for ordinary stage method return, call_exception for synchronous invocation failure. An exceptional or cancelled future is an expected outcome, not itself a tool failure. native_mismatch/unsupported_runtime/blocked refer to verification failures. operation stage name (null initial), outcome normal/exceptional/cancelled, done, completed_exceptionally, cancelled, value (nullable normal value, null also when exceptional). isDone checked true before reading.
- raw_error is actual Throwable descriptor via diagnostic handle; join_value/join_error, get_value/get_error are actual reads (not inferred solely from raw throwable). Throwable descriptor is recursively [simpleClassName,causeDescriptorOrNull,[suppressedDescriptorsInActualOrder]]; null if no exception. No arbitrary Throwable or subclass, messages, stack, identity equality, or cycles. call_exception is synchronous class only, call_error_count cumulative.
- step_events: [operation,mode,inputValueOrNull,inputThrowableDescriptorOrNull] arrays for actual method callback invocations at this stage; events cumulative ordered array; callback_count cumulative. On success-only callback no error input; on failure-only callback no value input. No diagnostic handler counted. Record descriptors at callback time, so later suppression mutation does not rewrite earlier evidence.
- output_hex/size/counts/count from canonical JSON with outcome/value/raw_error/join_error/get_error; size bytes, count nonoverlapping literal probe bytes (not semantic occurrences). Normalized marker diagnostic means local profile comparison matched, not process exit/stderr/time. To preserve synchronous call error or callback behavior, choose appropriate metrics; same normalized output alone does not assert identical history.
- Views1..60 id/fixture/stage/metric/target; old/candidate exact hard equality or soft secondary objective, >=1 hard. Metrics state/status/output_hex/size/counts/count/operation/outcome/done/completed_exceptionally/cancelled/value/raw_error/join_value/join_error/get_value/get_error/call_exception/call_error_count/step_events/events/callback_count/diagnostic. count requires declared probe.
- Objective fewest changed sites vs candidate, then changed views including soft, then lexicographic indices. Entire first feasible depth evaluated; any native mismatch encountered there or in references HOLD. Cap <=10,000 candidate vectors, incomplete proof HOLD. JSON <=6 MB. Certification means only explicit observations preserved in this bounded completed-stage domain, not general concurrent equivalence, absence of exceptions, or async correctness.

## Verify

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Official [Java SE21 CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html), [CompletionStage](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletionStage.html), [CompletionException](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletionException.html), [Future](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html). The JDK supplies actual methods; tool adds bounded completed-outcome/callback/throwable observation contracts, independent relation, exact minimum edit search. OptionalFallbackReceipt concerns Optional presence/fallback, not CompletableFuture completion/wrapping/cancellation. See VALIDATION.md and verification JSON. MIT and inherited notices; Java external, not bundled.
