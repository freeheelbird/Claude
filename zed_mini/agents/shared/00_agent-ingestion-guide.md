# Agent ingestion guide

## Goal

Give an assistant enough structure to answer ZED Mini questions without re-reading the entire research pack every time.

## Domains

The pack has five main domains:
- Windows-only
- Unity
- AI capabilities
- Robotics
- Oculus / VR passthrough

## Retrieval order

1. Match the user intent to a domain.
2. Read the domain note in `docs/`.
3. Check the matching skill file for the target assistant platform.
4. Use source-priority rules before making a recommendation.

## Caution rules

- A public GitHub repo can be useful without being the best current onboarding path.
- A support article can be official without being a complete modern certification matrix.
- Older SDK version references should be treated as compatibility clues, not current default recommendations.
