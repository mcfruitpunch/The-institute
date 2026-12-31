# Universal Experience Design

**Status:** Foundational requirement; detailed testing and validation plan to be developed.

## 1. Purpose

Accessibility is a property of the entire Institute—not a separate department, optional mode, or post-launch remediation effort.

The product must support people with diverse visual, auditory, motor, speech, cognitive, neurological, and sensory access needs, including people with multiple and changing needs.

No single design can guarantee usability for every individual. The goal is to remove avoidable barriers, provide equivalent alternatives, support customization, and involve disabled people in design and validation.

## 2. Foundational requirements

- No core capability may require only one sensory channel or input method.
- Immersive 3D interaction must always have a practical non-immersive alternative.
- Voice must never be the only way to communicate or operate a feature.
- Visual information must have appropriate semantic and nonvisual alternatives.
- Audio information must have captions, transcripts, or equivalent alternatives.
- Time limits must be adjustable or avoidable unless genuinely essential.
- Motion, sound, animation, and sensory effects must be configurable and nonessential.
- Users must be able to pause, resume, undo, and recover from mistakes.
- Accessibility preferences should persist across devices and departments with user control.
- Third-party integrations must expose accessibility limitations before a user depends on them.

## 3. Perception and communication

### Vision

Support semantic screen-reader output, keyboard access, magnification, scalable typography, high contrast, color-independent meaning, focus visibility, and audio description for meaningful visual content.

### Hearing

Support synchronized captions, transcripts, visual notifications, text alternatives, and adjustable audio. Do not make audio-only instructions or alerts mandatory.

### Speech and communication

Support text input, AAC-compatible interaction, configurable communication pacing, and alternatives to spoken commands. Do not assume speech is available, fluent, or preferred.

### Motor interaction

Support keyboard-only operation, switch access, touch alternatives, large targets, adjustable timing, reduced precision requirements, and assistive input devices. Avoid drag-only interactions and gestures that require fine motor control.

## 4. Cognitive and sensory access

Support plain language, adjustable information density, clear step-by-step workflows, predictable navigation, explicit state, persistent context, easy undo, and configurable reminders.

Allow users to reduce visual complexity, animation, motion, sound, brightness, and notification frequency. Avoid unexpected audio, flashing content, and unnecessary time pressure.

Do not infer a diagnosis from interaction patterns. Accessibility preferences should be user-directed and changeable.

## 5. Personalization

Provide user-controlled profiles or presets for common interaction preferences while allowing individual adjustment. Profiles are convenience configurations, not assumptions about a person's abilities.

Users should be able to:

- Change input and output modality at any time.
- Adjust information density and language complexity.
- Configure captions, transcripts, and audio descriptions.
- Choose reduced-motion and low-stimulation presentation.
- Change specialist voice, appearance, and communication style.
- Set processing and response pacing.
- Save different configurations for different contexts.
- Export or clear accessibility preferences.

## 6. Specialist and AI behavior

Specialists and the concierge must respect user-selected communication preferences. They should not pressure users to switch modalities, treat disability as lack of competence, or infer personal medical information.

When an integration or task is inaccessible, the system should explain the barrier and offer an alternative where possible. It must not falsely claim that a task is accessible or completed.

## 7. Standards and validation

Target WCAG 2.2 AA for applicable web content and interfaces. Use platform accessibility APIs and relevant standards for native applications and assistive technology integrations.

Standards conformance is a baseline, not a substitute for testing with disabled people.

Validation should include:

- Automated accessibility checks.
- Manual keyboard and screen-reader testing.
- Caption and transcript quality review.
- Magnification and high-contrast testing.
- Switch and alternative-input testing.
- Reduced-motion and sensory-load testing.
- Usability studies with people with different disabilities.
- Testing of combinations of access needs.
- Testing across devices, browsers, and supported assistive technologies.

Recruit and compensate disabled participants as design partners and evaluators. Include them early, not only during final acceptance testing.

## 8. Accessibility acceptance criteria for a feature

A feature is not ready for release until its review records:

1. Supported input and output modalities.
2. Keyboard and assistive technology behavior.
3. Visual, auditory, motor, cognitive, and sensory considerations.
4. Alternatives for any modality-specific limitation.
5. Known barriers and affected users.
6. Results from relevant manual and user testing.
7. A plan and owner for unresolved issues.

## 9. Open questions

- Which accessibility profiles should be offered by default?
- Which assistive technology combinations will be included in the first test matrix?
- How will accessibility metadata be represented in tool and department interfaces?
- How will third-party capabilities be assessed before inclusion in the Exchange?
- What is the escalation path when a user reports an inaccessible workflow?
- How will accessibility regression testing be maintained across releases?
