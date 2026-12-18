# Ishaara

**A real-time, limited-vocabulary sign recognition and translation
prototype for Zoom Web.**

Ishaara is a Chrome extension concept that recognizes selected American
Sign Language (ASL) and Indian Sign Language (ISL) signs from a
permitted camera/video source, then displays translated subtitles and
optionally speaks them in a recipient's preferred language.

## MVP objective

Demonstrate an end-to-end workflow: 1. Select ASL or ISL. 2. Access a
permitted camera/video source. 3. Recognize signs from a deliberately
limited vocabulary. 4. Apply confidence filtering and unknown-sign
handling. 5. Translate accepted recognized text into English, Hindi or
Marathi. 6. Display captions and optionally play speech.

**Ishaara MVP is not a full sign-language interpreter.** Initial models
classify isolated signs from fixed vocabularies. They do not understand
unrestricted signed conversations, grammar, spatial references or all
facial/non-manual signals.

## Recommended pretrained starting points

### ISL

-   **VSRS V1:** https://huggingface.co/YojitArora/VSRS-V1-Models
    -   Model card describes 11 isolated signs.
    -   Uses MediaPipe HandLandmarker and a two-hand feature vector.
    -   Community model; independently validate performance and confirm
        model-artifact terms.
-   **AI4Bharat INCLUDE:** https://github.com/AI4Bharat/INCLUDE
    -   Research implementation with pretrained model references and
        evaluation scripts.
    -   Check dataset and checkpoint terms separately.
-   **OpenHands:** https://github.com/AI4Bharat/OpenHands
    -   Apache-2.0 codebase for pose-based sign recognition/pretraining.
        Code license does not override dataset terms.

### ASL

-   **WLASL Pose-TGCN:** https://github.com/dxli94/WLASL
    -   Repository documents pretrained weights and test scripts.
    -   WLASL terms restrict use to academic/computational purposes and
        prohibit commercial use.
-   **SPOBET:** https://github.com/Kojk-AI/spobet
    -   Repository reports ASL100 pretrained weights and evaluation
        metrics.
    -   Its README states WLASL-derived restrictions extend to weights
        and derivatives.
-   **PoET:** https://github.com/chevalierNoir/PoET
    -   Research option; verify checkpoint availability, preprocessing
        and license before selecting.

**Practical first experiment:** run VSRS V1 for ISL and evaluate WLASL
Pose-TGCN or SPOBET for ASL. These are not drop-in interchangeable
models; each requires its own preprocessing, frame sampling, label map
and runtime.

## Documentation index

-   [PRD](docs/PRD.md)
-   [TRD](docs/TRD.md)
-   [Database Schema](docs/DATABASE_SCHEMA.md)
-   [API Specification](docs/API_SPECIFICATION.md)
-   [File Structure](docs/FILE_STRUCTURE.md)
-   [MVP Plan](docs/MVP_PLAN.md)
-   [Model Evaluation](docs/MODEL_EVALUATION.md)

## Critical integration risk

A Chrome extension cannot automatically access every participant's video
stream in every Zoom Web configuration. Validate camera/source access
early. Keep a standalone webcam demo fallback. A browser extension
should not be represented as supporting the Zoom desktop client.

## Privacy baseline

-   Do not upload or persist raw meeting video by default.
-   Process frames locally where practical.
-   Make processing visible and controllable.
-   Obtain participant consent.
-   Keep API keys server-side.
-   Avoid logging raw frames, face images or unnecessary personal data.
