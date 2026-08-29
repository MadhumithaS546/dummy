# ==== Secrets / env ====
.env
*.env
!.env.example

# ==== Python / FastAPI backend ====
backend/venv/
backend/__pycache__/
backend/**/__pycache__/
*.py[cod]
*.egg-info/
.mypy_cache/
.pytest_cache/
.ruff_cache/

# ==== Flutter frontend ====
frontend/.dart_tool/
frontend/.flutter-plugins
frontend/.flutter-plugins-dependencies
frontend/.packages
frontend/build/
frontend/.pub-cache/
frontend/.pub/
frontend/ios/Pods/
frontend/ios/.symlinks/
frontend/ios/Flutter/Flutter.framework
frontend/ios/Flutter/Flutter.podspec
frontend/android/.gradle/
frontend/android/local.properties
frontend/web/*.js.map

# ==== IDE / OS ====
.vscode/
.idea/
*.iml
.DS_Store
Thumbs.db

# ==== Local media / uploads ====
backend/static/avatars/*
!backend/static/avatars/.gitkeep

# ==== Logs ====
*.log
