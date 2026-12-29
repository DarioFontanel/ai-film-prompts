# Fase 3 — Le immagini di riferimento

```text
Create the visual references for this film on Higgsfield with GPT-Image-2.5 Sunburst.
Later we will feed them to Happy Wan, the video model.
First give me the total price in credits. Then generate the images one by one,
and wait for my OK on each of them before starting the next.

1. CHARACTER SHEETS
One sheet per character or creature: [CHARACTERS AND CREATURES].
Three views side by side: [WHOLE BODY FROM THE FRONT, WHOLE BODY FROM BEHIND, FACE IN CLOSE-UP].
Appearance: [AGE, BUILD, FEATURES, CLOTHING].
Backdrop: neutral medium grey, lit softly and uniformly from every side.
The result has to pass for real photos of a living [PERSON / ANIMAL], never for CGI or a figurine.

2. LOCATIONS
One photo for every viewpoint listed in the shot table. It shows the location alone: nobody in it, nothing happening.
Respect the previsualisation: camera in the same spot, same focal length, every element on the same side of the picture.
Describe each location in words, starting from zero. Previsualisation frames must not be used as a base to paint on.

3. LIGHT
A single source, identical for all the locations: [SOURCE AND DIRECTION].
Surfaces turned the other way fall into darkness.

4. PHOTOGRAPHIC STYLE
Each prompt describes an everyday photograph: slight underexposure, gentle contrast, subdued colours,
focus that is not perfectly sharp, grain in the dark areas.
Avoid terms such as cinematic, epic, 8K or hyper-detailed.

5. FILES
Put everything in refs/. Next to each image, save a .txt with the same name and the exact prompt used.
Where a square bracket is still empty, complete it yourself from the story.
```

Se un personaggio tiene in mano un oggetto importante, serve una scheda anche per quello. Senza un riferimento il modello ne cambia forma e dimensioni da una clip all'altra.

```text
Now make an object sheet for {{OGGETTO, ad esempio la sua ascia}}, with the same backdrop, lighting and photographic style as the character sheets.
Views: [THE OBJECT BY ITSELF, WHOLE, FROM THE SIDE], [THE CHARACTER HOLDING IT, HEAD TO FEET].
Take the person from the character sheet already approved.
In the prompt, specify real dimensions, material, signs of use, and the hand that holds it.
Shape and size must match in all the views.
Give me the price in credits first, and make sure the hands are right before you show me the result.
```

---

[← Fase 2](./fase-2-animatic.md) · [Indice](../README.md) · [Fase 4 →](./fase-4-prompt-completo.md)
