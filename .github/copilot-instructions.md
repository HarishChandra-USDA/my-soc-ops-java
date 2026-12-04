# Soc Ops Workspace Instructions

## Required Development Checklist

Before completing a code change, work from `socops/` and complete:

- [ ] **Lint:** Run `.\mvnw spotless:check`. Use `.\mvnw spotless:apply` to automatically correct Java formatting and unused imports.
- [ ] **Build:** Run `.\mvnw clean package`.
- [ ] **Test:** Run `.\mvnw test` and add focused JUnit 5 tests for changed board rules.

## Conventions

- This is a Java 21 Spring Boot/Thymeleaf social-bingo application built with Maven.
- Keep HTTP code in `com.socops.web`, game logic in `com.socops.service`, domain records/enums in `com.socops.model`, and static prompts in `com.socops.data`. Keep controllers thin.
- Keep `BoardAssembler` pure and stateless; use immutable records and return updated board lists rather than mutating shared state.
- Keep browser state and interaction in `socops/src/main/resources/templates/game.html` unless backend work is required.
- Reuse utilities in `socops/src/main/resources/static/css/app.css`; preserve semantic, keyboard-accessible controls and labels.
- Follow `.github/instructions/frontend-design.instructions.md` and `.github/instructions/css-utilities.instructions.md` for UI work.
- Update `README.md` or the relevant `workshop/` guide when setup, commands, or visible behavior changes. Do not alter generated output or Maven wrapper files unless required.

## Design Guide

- Keep the app's visual language tactile and playful: a deep green chalkboard atmosphere, warm paper-cutout surfaces, and small sticker accents for actions and game feedback. Avoid generic dashboard cards or arcade/neon styling.
- Reuse the color and typography tokens in `socops/src/main/resources/static/css/app.css`. Prefer layered paper edges, restrained shadows, and subtle texture over adding decorative image assets or unrelated visual effects.
- Keep the bingo board as the active game's focal point. Preserve its square 5x5 layout, and make every prompt readable without clipping or overlap across desktop and narrow mobile widths.
- Keep controls semantic and keyboard accessible. Maintain visible focus, sufficient contrast, selected/free/winning distinctions, usable touch targets, and reduced-motion behavior; hide purely decorative marks from assistive technology.
- Keep visual changes in the shared stylesheet where possible. If markup changes are needed, preserve the IDs and tile state classes used by the game script, and do not change game behavior or API contracts as part of a visual update.
