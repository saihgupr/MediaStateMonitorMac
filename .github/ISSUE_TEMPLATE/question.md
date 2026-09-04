name: Question & Support
description: Ask a question or get help configuring MediaStateMonitor or Home Assistant
title: "[Question]: "
labels: ["question"]
body:
  - type: markdown
    attributes:
      value: |
        Need help setting up your Home Assistant sensor, long-lived access token, or running mediactl? Ask below!
  - type: textarea
    id: question
    attributes:
      label: Your Question
      description: What would you like help with?
      placeholder: How do I configure the sensor name in Home Assistant...
    validations:
      required: true
  - type: textarea
    id: context
    attributes:
      label: Current Setup / Context
      description: Details about your current setup or what you've already tried.
      value: |
        - MediaStateMonitor Version: 1.2
        - macOS Version:
        - Home Assistant URL format (e.g. http://homeassistant.local:8123):
