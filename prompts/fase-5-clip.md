# Fase 5 — Le clip

Il film si genera in clip separate, senza il video grigio: camera, tempi e posizioni vengono descritti a parole. Scegli una delle due strutture e scrivila nella prima riga del prompt.

- **Riprese lunghe** — `3 long unbroken takes of 7 to 10 seconds each`. Adatta a un'azione continua, come una corsa o un inseguimento.
- **Scene brevi** — `7 short scenes of 3 to 6 seconds each, with 1 to 3 shots per scene`. Adatta a una storia fatta di molti momenti distinti.

```text
Divide this film into {{STRUTTURA SCELTA}}, without changing the overall length.
In the finished clips the motion has to flow: energetic, rich, worthy of a cinema film,
with no jerks and nothing that recalls a marionette.

Working rules:
- Leave the previsualisation out of the references. Put framing, camera path, rhythm and positions into words.
- Give each clip only the images it really uses, renumbered from @image1 in that clip's prompt.
- Each clip picks up from the pose and position in which the previous one finished.

Every clip gets its own prompt, made of these nine blocks:
1. STORY BEAT: the event in two or three sentences, the duration, and the form: a single continuous take,
   or the number of shots separated by straight cuts.
2. IMAGES: a line for each one, saying what to take from it. From the photos of places, take only
   materials, colours and light. The framing is decided by the text.
3. CONSTANTS: cast, clothing, true dimensions, the single light source. For each object in someone's hands,
   specify the hand, the moment it is picked up and the moment it is let go. Its shape stays identical and it is always accounted for.
4. TURNING POINT, where the clip has one: the picture before, the instant of the change, the picture after.
   No early hints.
5. BODY AND CAMERA: adapt the paragraph given below to this character and this action.
6. TIMELINE: progress by seconds. Open with the camera, continue with the physical action.
   Every gesture has a reason.
7. PHOTOGRAPHY: live action with real actors in real locations, plus lenses, light and weather.
8. AUDIO: a simple list of noises. Neither music nor speech.
9. AVOID: the list given below, plus the likely mistakes of this clip.

Paragraph for BODY AND CAMERA:
The action is one continuous current: it does not halt, begin again or loop. Each movement is born in the body's
centre of mass and reaches the arms and legs afterwards: the hips push, the shoulders turn the opposite way,
hair and fabric arrive last. Nobody ever turns into a statue: during a pause the balance still shifts, the lungs fill,
the clothes drop back into place. Massive things need time to accelerate and time to stop. Gravity is true to life:
whatever is thrown or jumps loses speed at the top, then drops quicker and quicker, without hovering.
Fast action leaves the soft blur of a film camera. The camera rides on a stabilised support: gentle start,
constant travel alongside the character, gentle finish, free of vibration and zooming. Real-time speed, 24 fps.

List for AVOID:
statue-like pauses, slow motion, abrupt accelerations, feet gliding over the ground, marionette gestures,
trembling camera, objects that pop up, disappear, hover or deform, writing of any kind.

Store each prompt in its own .txt file. After that, point out the most difficult clip and give me the price
of a 480p test of it alone. Nothing gets generated before my OK.
```

---

[← Fase 4](./fase-4-prompt-completo.md) · [Indice](../README.md)
