# AI Video Tool

This project implements an automated workflow for generating short motivational
videos using simple AI techniques and posting them to social media platforms.
The primary goal of the tool is to allow you to create engaging clips from
randomly selected topics, overlay them on a visual background with a generic
avatar and background music, and then upload them to your configured
Facebook pages.  Future stubs are provided for YouTube and TikTok uploads.

## Features

- **Randomised content pools**: A list of topics, scripts and
  background‑music styles is included in `main.py`.  Each run will pick a
  random combination to keep your posts fresh.
- **Avatar support**: A default abstract avatar image (generated in the
  repository under `assets/avatar.png`) is used as the main visual.  You can
  replace this image with any picture of your choice by updating the file
  in the `assets` directory.
- **Audio synthesis**: A simple sine‑wave based background track is
  synthesised on the fly using pure Python.  You can customise the
  frequencies or replace the generated audio with your own MP3 file.
- **Video creation**: The script uses [`moviepy`](https://zulko.github.io/moviepy/)
  to assemble the avatar image, overlay the script text and attach the
  background music into a final MP4 file.  Each line of the script is
  animated onto the screen with a fade‑in/out effect.
- **Facebook upload**: A helper function allows you to upload the finished
  video to one or more Facebook pages via the Graph API.  Tokens and page IDs
  are read from environment variables to keep credentials out of your code.
- **CLI interface**: Run `python main.py --generate` to create a new video,
  or `python main.py --generate --upload` to generate a video and upload it
  to all configured Facebook pages.  Additional subcommands allow you to
  validate tokens or preview the randomly selected content without generating
  a video.

## Getting Started

1. **Install dependencies**

   This project relies on Python 3.8+ and a handful of third‑party
   libraries.  Install them via pip:

   ```bash
   pip install -r requirements.txt
   ```

2. **Populate your environment**

   The tool reads configuration from environment variables, typically stored
   in a `.env` file at the project root.  Copy `env.example` to `.env` and
   fill in your Facebook page IDs and access tokens.  If you have multiple
   pages, increment the suffix (e.g. `PAGE_ID_1`, `FACEBOOK_ACCESS_TOKEN_1`,
   `PAGE_ID_2`, `FACEBOOK_ACCESS_TOKEN_2`, and so on).

   If you plan to upload to YouTube or TikTok, you will also need to
   provide API credentials for those services.  See the comments in
   `main.py` for more details.

3. **Generate and upload a video**

   To create a video without uploading it, run:

   ```bash
   python ai_video_tool/main.py --generate
   ```

   To generate a video and upload it to all configured Facebook pages:

   ```bash
   python ai_video_tool/main.py --generate --upload
   ```

4. **Preview random selections**

   You can see which topic, script and template would be chosen without
   actually making a video:

   ```bash
   python ai_video_tool/main.py --preview
   ```

5. **Validate Facebook tokens**

   To check whether your configured Facebook tokens are still valid:

   ```bash
   python ai_video_tool/main.py --validate-tokens
   ```

## Notes

This repository does not include any proprietary or third‑party assets.
The default avatar image in `assets/avatar.png` was generated using a
text‑to‑image model and depicts an abstract silhouette; it does not
represent any real person.  Feel free to replace it with your own artwork.

The YouTube and TikTok upload functions in `main.py` are placeholders only.
They illustrate where and how you might integrate those APIs but do not
perform any network calls.  Implementing full support for those platforms
requires API credentials and is beyond the scope of this sample.
