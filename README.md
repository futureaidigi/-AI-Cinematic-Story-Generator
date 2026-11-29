# AI Cinematic Story Generator

An Android-friendly, open-source starter for planning consistent-character cinematic stories and preparing scene prompts for a video-generation backend.

## What works now
- Mobile-friendly story planning page.
- Creates a 3-minute / 36-scene (5 seconds each) storyboard prompt pack.
- Keeps a reusable character description across scenes.
- Exports the prompt pack as JSON.
- No API key is required for the local storyboard planner.

## Important limitation
This repository does **not yet render AI video**. Video rendering requires a compatible GPU runtime and a connected backend such as ComfyUI with a supported video model/workflow. GitHub Pages can host the planner UI, but GitHub Pages cannot run GPU inference. Free GPU availability is not guaranteed.

## Use on Android
1. Open the repository in GitHub.
2. Open `index.html` and choose **Download raw file**, or enable GitHub Pages (Settings → Pages → Deploy from branch → main → /root).
3. Open the published page in Chrome.
4. Enter story title, plot, character description and visual style.
5. Tap **Generate storyboard** and then **Download JSON**.

## Planned rendering integration
The next milestone is a user-configured ComfyUI endpoint and workflow adapter. The user must run ComfyUI on a GPU host and explicitly provide its reachable endpoint. Never put private API keys or tokens in this static page or commit them to GitHub.

## Suggested open-source video backend
- [Stable Video Infinity](https://github.com/vita-epfl/Stable-Video-Infinity)
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)

Read each project's license, model terms, hardware requirements and setup instructions before use.

## Roadmap
- [x] Mobile storyboard planner
- [x] Consistent character prompt field
- [x] 36-shot / 180-second prompt export
- [ ] ComfyUI workflow import and validation
- [ ] GPU backend connection with secure configuration
- [ ] Render queue, progress and output download
- [ ] Character-reference image conditioning

## License
MIT for the original files in this repository. Third-party models and dependencies retain their own licenses and terms.
