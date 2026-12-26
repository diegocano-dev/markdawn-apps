# Noise removal network for MarkDawn Voice

`rescate-1.bin` is downloaded by MarkDawn Voice the first time the Rescue option is used. It runs in the browser: no audio is uploaded.

It contains two things, both third-party work, without changes to the model or the library:

- The **DeepFilterNet 3** model by Hendrik Schröter ([DeepFilterNet](https://github.com/Rikorose/DeepFilterNet), version 0.5.6).
- The `deep_filter` library from the same project, compiled to WebAssembly, together with its dependencies (mainly [tract](https://github.com/sonos/tract)) and a few lines of code to call it from the page.

These files are under the MIT or Apache 2.0 licence, at your choice (see `LICENSE-MIT` and `LICENSE-APACHE`), not under the licence of the rest of this repository.

---

`rescate-1.bin` lo descarga MarkDawn Voice la primera vez que se usa la opción Rescate. Funciona en el navegador: no se envía ningún audio. Contiene el modelo DeepFilterNet 3 y su biblioteca compilada, sin cambios, con licencia MIT o Apache 2.0.
