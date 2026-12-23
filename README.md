# Koicha

![A blue porcelain teapot turns in the afternoon light](preview.gif)

[Film with sound](demo.mp4) · [Still](example.png) · [中文](README.zh-CN.md) · [Art direction](prompts.md)

A carp swims out of sight. Follow the line of gold around the lid until another fish appears on the far side. Studio and Reverse mark the two views.

### Paint a matching set

* **Cutout** saves the current teapot with a transparent background, free of steam and petals. Pause on the blue carp for a clean reference.
* **OBJ mesh** saves the rotating study's source geometry in its rest pose, Y up. **Glaze map** saves the painted color atlas. Import the OBJ and assign koicha.png as base color using the included UVs. The two narrow top bands wrap the grip and spout.
* For a separate experiment with [the upstream pipeline](https://github.com/studie-tech/GameAsset-Tex-4B), use the mesh and a single transparent view, converting to the input format of your chosen loader as needed. Inspect seams and the hidden side in a turntable. This is a display mesh with intersecting parts and open ends. It has no material library or print preparation. The browser shader adds its own highlights.

### Play and compare

Save the raw [index.html](index.html) and open it in a modern desktop or mobile browser. No server or dependencies. Tap the picture to pause, scrub or focus the slider and step with the arrow keys. Sound is optional. Press Play if you prefer reduced motion. Save PNG captures the displayed frame.

Load the [opening](before.png) and [second view](after.png) into [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=koicha&utm_campaign=before-after-studio&utm_content=before-after-studio). Choose **Side by side**, adjust the individual images to fit without cropping, then export the comparison as PNG. Only the comparison uses the website. The artwork, motion and music run locally.

Independent, hand-coded study for [GameAsset-Tex-4B](https://huggingface.co/GameAsset-dev/GameAsset-Tex-4B). All imagery here comes from this program. No model inference, accounts or API keys are needed. [MIT](LICENSE) covers the original files here. External models and services have their own terms.
