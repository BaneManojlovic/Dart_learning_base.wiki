Page built for exactly your situation: dart.dev/language (the Language Tour). Its own stated framing is that it assumes you already know how to program in another language, and walks through Dart's syntax feature by feature rather than through a beginner narrative. That's the one to use.

So concretely, in order:

1. **dartpad.dev** — open this first and leave it open. It's Dart in the browser, zero setup, instant run. Use it for everything in steps 2-3 instead of writing files — the whole point is to lower friction so you actually type code, not read it.
2. **dart.dev/language** — go through it once, but type every example into DartPad yourself rather than reading passively, and change something in each one (that's the "active" fix from last time). At your level this should take a few days, not two weeks.
3. **Effective Dart** (dart.dev's style/idiom guide) — read this right after, not instead of. It's short, and it's what stops your Dart from reading like translated Swift. Worth doing before you touch Flutter, so your habits start right.
4. **Async/Futures/Streams** — give this deliberate extra attention. It's the one area that's a real conceptual shift from Swift's structured concurrency/Combine, not just syntax. Write a few tiny DartPad scripts using Future.delayed, async/await with error handling, and Stream.periodic until it's second nature.
5. Then move to **docs.flutter.dev/codelabs** and the learning pathway at docs.flutter.dev/get-started/codelab for Flutter itself.