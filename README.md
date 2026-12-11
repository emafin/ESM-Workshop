# ESM-Workshop

Workshop materials on designing, running and analysing experience sampling (ESM/EMA) studies, using the PIEL Survey app and multilevel models in jamovi and R/lmer.

This hands-on workshop for postgraduate researchers in psychology covers the full experience sampling (ESM/EMA) workflow. It starts with the types of research questions ESM can answer, then moves to study and questionnaire design, ethics, and participant briefing. Participants then build and test their own surveys with the free PIEL Survey app, writing a control file, scheduling surveys, and practising different question types. The workshop ends with preparing ESM data and analysing it with multilevel models in jamovi (GAMLj3), working through three example models on real data. Content is adapted from the _Open Handbook of Experience Sampling Methodology_ (Myin-Germeys & Kuppens, 2026).

## Licence

Unless otherwise stated, the materials in this repository (slides, guide and code) are licensed under a [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt them for any purpose, provided you give appropriate credit.

Please cite as:
Fino, E. (2026). *Designing, conducting and analysing experience sampling studies*. GitHub. [repository URL]

Third-party material is not covered by this licence and remains under its original terms:
- Content adapted from Myin-Germeys, I., & Kuppens, P. (Eds.) (2026). *The Open Handbook of Experience Sampling Methodology*. https://doi.org/10.2307/jj.29048691 
- The example dataset (`viechtbauer2026_data_esmda_example.csv`) accompanying the handbook.
- Screenshots of the PIEL Survey app (https://pielsurvey.org/) and logos of R, Quarto and Claude, which belong to their respective owners; screenshots and images from Myin-Germeys & Kuppens (2026).

## Use of AI

These materials were prepared by Dr Emanuele Fino with the assistance of Claude (Anthropic; Claude Opus 5.5). Claude was used to restructure and condense the slides, revise wording for clarity and concision, check consistency across sections, and help prepare the multilevel modelling guide, including checking the models and drafting step-by-step instructions. All content was reviewed and edited by the author, who remains responsible for it.

## Before the workshop: try the PIEL Survey app

This repository includes two control files for practice:

| File | Mode | Use |
|---|---|---|
| `control_run_once.survey` | Run-once (event- or participant-triggered) | Start here: complete it whenever you like, without waiting for notifications. |
| `control_scheduled.survey` | Scheduled (signal-contingent) | Try it next, to see how prompts arrive at set times. |

## Getting started

1. Download the PIEL Survey app from [Google Play or the Apple App Store](https://pielsurvey.org/tutorials/quick-start/install).
2. Make sure [notifications are enabled for the app](https://www.youtube.com/watch?v=7NOVzf8f2RM) on your phone.
3. Send the control file to your phone (e.g. by email), open it and import it into PIEL. You may need to tap **Share → PIEL Survey**.
4. Open the project in the app and tap **Start Survey**.
5. Enter any ID, then complete the survey once or twice to see how it works.
6. When done, email your data file from the app by tapping the blue arrow at the top right of the screen.

### Testing the scheduled version

Import `control_scheduled.survey` using the same steps. While you test it:

- **Notifications must be enabled**, or you won't receive the survey prompts.
- **When the schedule begins:** if you tap **Start** before the first scheduled time that day (9am in this file), the schedule begins that day. If that time has already passed, it begins on the next scheduled day, so you may not get a notification straight away.
- **A static screen is normal:** after you tap **Start**, the screen may look static, with no obvious next step. That's how the app looks between prompts. It's worth getting used to this and telling your own participants in advance what to expect.

We'll discuss your experience during the workshop.

