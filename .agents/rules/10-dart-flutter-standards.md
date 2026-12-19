# Dart and Flutter standards

- **Stack (ADR-0014):** Flutter stable, Dart 3, Riverpod for state, go_router for navigation, Drift on SQLite for storage, shelf + shelf_router for the desktop sync host. Look up current stable versions yourself; pin exact versions; record them in `docs/DEPENDENCIES.md`.
- **Layering:** UI (widgets) calls providers; providers call repositories; repositories call DAOs. Widgets never touch the database or HTTP directly.
- **Shared code lives in `packages/`:** models, Drift schema, repositories, sync protocol types, date parser. Apps contain only UI, platform glue, and wiring.
- **Immutability:** use immutable data classes (Dart records or sealed classes; code generation only if it clearly pays for itself). No mutable global state.
- **Async:** no work on the UI thread that can block over ~8 ms. Heavy work (FTS rebuild, export, hashing, transcription) runs in an isolate.
- **Errors:** repositories return typed results or throw typed exceptions; the UI maps them to friendly messages. No silent `catch`.
- **Lints:** `flutter analyze` must be clean with the project's lint set. Format with `dart format`.
- **Naming:** files `snake_case.dart`; one public class per file where practical; feature code grouped by feature (`features/notes/...`), not by layer across the whole app.
- **Platform code:** keep Kotlin/native glue tiny and behind a Dart interface so it can be faked in tests.
- **Dependencies:** add one only when it removes real work; check maintenance status and licence; note why in `docs/DEPENDENCIES.md`.
- **Comments:** explain *why*, not *what*. Link the ADR or feature file for non-obvious decisions.
