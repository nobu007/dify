# Repository relations
Repository: dify

## langgenius/dify
- Status: confirmed
- Relationship: source/copy（上流がsource、本forkがcopy）
- Responsibility: 製品開発・運用・発火は上流が所管。本repoはfork側の管理文書だけを持つ。
- Canonical sources: langgenius/dify（製品正本）、dify:AUTOMATION.md（fork側の運用宣言）
- Change rule: 上流が変わったときにfork側を同期するかはowner指示で決める（AUTOMATION.md「発火・運用の正本は上流」）。上流へpush・PR・issueをしない（LOOP.md 禁止事項）。
- Evidence: dify:AUTOMATION.md sha256:053e400446df7d011f870af28c71f0e47aa75d070f93ba1fa0f5530428f229ac
- Evidence: dify:README.md sha256:81a960f6d59aeffa60a319dfe84ebb6d2372679d7343c4a0a60cf86d7faf8146
- Observation: AUTOMATION.md に「本repoは https://github.com/langgenius/dify のlocal clone(上流oss)」「fleet運用対象外」と明記されている。
- Follow-up: [ ] ownerがfork固有の目的を指示した時点で、langgenius/dify との責務境界を本memoへ追記する。
