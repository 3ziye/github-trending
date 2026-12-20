<p align="center">
  <img src="assets/vidu-s3-orca.png" alt="Vidu S orca poster" width="100%">
</p>

# Vidu S3

<p align="center">
  <a href="https://arxiv.org/abs/2612.05429"><img src="https://img.shields.io/badge/Technical%20Report-arXiv-c34545?style=flat" height="20" alt="Vidu S3 technical report on arXiv"></a>
  <a href="https://huggingface.co/GensPI/Vidu-S3"><img src="https://img.shields.io/badge/Model-Hugging%20Face-d6a900?style=flat&amp;logo=huggingface" height="20" alt="Vidu S3 models on Hugging Face"></a>
  <a href="https://modelscope.cn/models/GensPI/Vidu-S3"><img src="https://img.shields.io/badge/Model-ModelScope-87249a?style=flat&amp;logo=modelscope" height="20" alt="Vidu S3 models on ModelScope"></a>
  <br>
  <a href="https://www.vidu.com/vidu-stream/avatar"><img src="https://img.shields.io/badge/Avatar-Website-087db7?style=flat" height="20" alt="Vidu Avatar official website"></a>
  <a href="https://www.vidu.com/vidu-stream/editing"><img src="https://img.shields.io/badge/Editing-Website-087db7?style=flat" height="20" alt="Vidu Editing official website"></a>
  <a href="https://platform.vidu.com/vidu-stream/doc/s3-avatar/realtime/quick-start"><img src="https://img.shields.io/badge/Avatar-API-237a73?style=flat" height="20" alt="Vidu Avatar API documentation"></a>
  <a href="https://platform.vidu.com/vidu-stream/doc/s3-editing/quick-start"><img src="https://img.shields.io/badge/Editing-API-237a73?style=flat" height="20" alt="Vidu Editing API documentation"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Vidu%20S3-72a728?style=flat" height="20" alt="Vidu S3 Community Model License Agreement"></a>
</p>

![Avatar follows spoken directions to read, take a red fan, and dance. Editing uses a reference blazer and a text prompt to change the speaker’s outfit, replace her microphone with a sunflower, and add a cracked-ice effect.](assets/vidu-s3-overview.png)

## Key Features

Avatar and Editing each come with Pro and Mini backbones and a task-specific refiner.

- **Avatar** animates a portrait with lip sync and body movement. Talk to the character or ask it to pick up a prop while it speaks.
- **Editing** transforms live camera feeds or recorded videos in real time using text prompts, reference images, or both to alter appearance, props, or surroundings.
- **Real-time 1080p.** Avatar and Editing can stream 1080p video on multiple consumer GPUs. See the [technical report](https://arxiv.org/abs/2612.05429) for the inference setup and the [quick start](#quick-start) for the hardware used by Studio and the offline CLI.

The repository includes inference code, a direction service, a browser client, example configurations and sample inputs for Avatar and Editing. The runtime fetches model checkpoints separately.

## Official website and API documentation

| Model | Official website | Open source models | Hosted API documentation |
| --- | --- | --- | --- |
| **Avatar** | [Vidu Stream](https://www.vidu.com/vidu-stream/avatar) | [Hugging Face](https://huggingface.co/GensPI/Vidu-S3) | [Live avatar quickstart](https://platform.vidu.com/vidu-stream/doc/s3-avatar/realtime/quick-start) · [Avatar component](https://platform.vidu.com/vidu-stream/doc/s3-avatar/component/introduction) · [Offline avatar quickstart](https://platform.vidu.com/vidu-stream/doc/s3-avatar/async/introduction) |
| **Editing** | [Vidu Stream](https://www.vidu.com/vidu-stream/editing) | [Hugging Face](https://huggingface.co/GensPI/Vidu-S3) | [Video editing quickstart](https://platform.vidu.com/vidu-stream/doc/s3-editing/quick-start) · [Offline editing quickstart](https://platform.vidu.com/vidu-stream/doc/s3-editing/async/introduction) |

## Model components

| Component | Role |
| --- | --- |
| [S3-Director](director/) | Real-time direction and media relay between S3-Studio and S3-Engine. For **Avatar**, it tracks the character's visual baseline across turns and uses an audio model to process viewer speech, returning spoken replies and staged English Recap prompts (I2V/R2V). For **Editing**, it uses a VLM to generate edit captions from text and reference images while relaying video streams. |
| [S3-Engine](engine/) | Video inference and H.264 streaming engine running Pro/Mini backbones and refiners (animating the Avatar portrait with lip sync, camera motion, and body movement, or streaming edited video). |
| [S3-Studio](#stream-in-real-time-with-s3-studio) | Browser client for Avatar and Editing workspaces, model switching, and live playback. |

## Model specifications

| Video model | Inputs in Studio | Inputs for offline inference |
| --- | --- | --- |
| Avatar | A default or uploaded first frame. Guide the character with speech or text and optionally add reference images during the session. | Initial portrait, driving audio, and a video prompt or prompt timeline. Optionally provide reference images and specify when each one takes effect in the video. |
| Editing | Camera feed or uploaded video. Guide the edit with text, one