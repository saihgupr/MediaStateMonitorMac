name: Bug Report
description: Report a bug, crash, or unexpected behavior in MediaStateMonitor
title: "[Bug]: "
labels: ["bug"]
body:
  - type: markdown
    attributes:
      value: |
        Thanks for taking the time to report an issue! Please provide as much detail as possible so we can diagnose and resolve it.
  - type: textarea
    id: description
    attributes:
      label: Bug Description
      description: A clear and concise description of what the bug is.
      placeholder: When I play media in Spotify, the menu bar icon does not update...
    validations:
      required: true
  - type: textarea
    id: reproduction
    attributes:
      label: Steps to Reproduce
      description: What steps are needed to trigger this issue?
      placeholder: |
        1. Open MediaStateMonitor
        2. Start playback in Music/Spotify/Browser
        3. Observe...
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Expected Behavior
      description: What did you expect to happen?
    validations:
      required: true
  - type: textarea
    id: environment
    attributes:
      label: Environment Info
      description: Your macOS version and hardware architecture.
      value: |
        - OS: macOS (e.g. macOS 15.0 Sequoia / macOS 14.5 Sonoma)
        - Architecture: Apple Silicon (M-series) / Intel
        - MediaStateMonitor Version: 1.2
        - Home Assistant Version (if applicable):
        - Active Media Apps (e.g. Spotify, Apple Music, Chrome, Safari, IINA):
    validations:
      required: true
  - type: textarea
    id: logs
    attributes:
      label: Relevant Logs or Screenshots
      description: Paste any console logs or drag and drop screenshots here.
