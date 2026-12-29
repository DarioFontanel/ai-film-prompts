# Fase 4 — Il prompt completo del film

Claude compila il template con i dati raccolti nelle fasi precedenti e ottiene la descrizione dell'intero film, da cui nascono le clip della fase 5.

In questa fase ci si ferma al testo. Quando riceve il video grigio come guida, Happy Wan copia anche le pose rigide dei manichini e i movimenti risultano a scatti: per questo le clip si generano nella fase 5.

```text
Fill in the template below for our film and save the result as film-prompt.txt.

- Take the facts from the shot table, BRIEF.md, NOTES.md and the images in refs/.
- Replace every [SQUARE BRACKET] with concrete, visible details. Delete the lines that do not apply.
- Use plain physical descriptions: what moves, what it touches, what happens as a result, at which second.
- Write 90 to 170 words for each shot, and up to 280 for the final reveal. Keep the whole prompt under 25,000 characters.
- Put into words everything the previsualisation could not show.
- Write it in English. Do not generate any video.

=== TEMPLATE ===

1. THE FILM
[WHO] in [PLACE AND SITUATION] discovers [THE THREAT, AND THE MOMENT IT IS REVEALED].
[WHAT THE THREAT DOES, AND HOW THE PROTAGONIST ANSWERS].
[WHAT THE PROTAGONIST BELIEVES AT THE END, AND WHAT THE LAST IMAGE REVEALS].
Live action, 16:9, 24 frames per second, [TOTAL] seconds, [NUMBER] shots, straight cuts at [LIST OF SECONDS] and nowhere else.

2. THE REFERENCES
@video1 is the previsualisation. It decides cuts, camera, rhythm, positions and proportions. It says nothing about appearance: every block becomes [REAL PEOPLE, MATERIALS, ANIMALS OF THIS FILM].
Colour code of @video1:
- [COLOUR AND SHAPE] = [CHARACTER, with @image number]
- [COLOUR AND SHAPE] = [THREAT, with @image number]
- [COLOUR AND SHAPE] = [OBJECT: material, real size]
- [COLOUR AND SHAPE] = [NATURAL ELEMENT: water, fire, smoke, dust. Say also what it must not be mistaken for]
Images of characters and creatures:
- @image1 is [PROTAGONIST]: [FACE, HAIR, CLOTHES, DISTINCTIVE MARK].
- @image2 is [SECONDARY CHARACTERS]: [WHAT THEY SHARE, AND HOW EACH ONE DIFFERS].
- @image3 is [THREAT]: [SKIN OR SURFACE, COLOUR, HEAD, EYES]. Shots [FROM-TO].
Images of places:
- @image[N] is the place for shot [N]: [WHAT IT SHOWS].
Places lend their materials, light and colour. They were photographed empty: in the film, people and action are always there. If a photo and @video1 disagree on framing or size, follow @video1.

3. CONSTANTS
Cast: [HOW MANY OF EACH, WHO IS UNIQUE, WHO IS ALONE IN WHICH SHOTS].
Main light: [THE ONE SOURCE, ITS POSITION IN THE PLACE, ITS COLOUR]. [WHAT IT DOES TO THE SIDES THAT FACE IT, AND TO THE OTHERS].
Brief exceptions: [FLASHES, FIRE], at [SECONDS], lighting only [WHAT].
Weather: [WIND, RAIN, AIR, HOW WET OR DIRTY EVERYTHING IS]. [IF IT CHANGES: from which shot, and how].
Measurements: [PROTAGONIST] is [HEIGHT]. [MAIN PLACE OR VEHICLE] is [LENGTH, WIDTH, HEIGHT]. [THREAT] is [SIZE], that is [COMPARISON WITH AN OBJECT IN THE SHOT]. In doubt, make [PEOPLE AND HUMAN OBJECTS] smaller.
Weight: [HOW THE THREAT'S BODY REACTS WHEN IT MOVES].
Damage: [WHAT IS WHOLE] until [SECOND]. From then on [WHAT STAYS BROKEN, AND HOW].

4. SHOT BY SHOT
Repeat this block for each shot:
Shot [N] ([START] to [END] s). Camera [WHERE IT IS, AT WHICH HEIGHT], [FOCAL LENGTH] lens, [SUPPORT], [MOVEMENT, WITH DIRECTION AND DISTANCE]. [WHO IS IN FRAME, ON WHICH SIDE, FROM WHERE TO WHERE THE BODY IS VISIBLE]. [WHAT IS CLOSE TO THE LENS, WHAT IS IN THE BACKGROUND]. At [SECOND], [EVENT: what starts it, the point of contact, the consequence on objects, bodies and camera]. [THE CHARACTER'S REACTION, TOLD THROUGH EYES, HANDS AND BREATH]. [THE LAST THING WE SEE].

Give each kind of shot what it needs:
- Opening: the place in motion, the protagonist's world still intact, one first sign that something is wrong.
- Growing threat: show it through the people who see it. Give the exact second when it does something nature would not do.
- Reveal: what it seems to be before [SECOND], what triggers the change, what it turns out to be, in the same position and at the same size.
- Impact: contact, resistance, break. Materials bend before they give way, and the people are thrown by the blow.
- Decision: a tighter frame on the protagonist. One gesture, one object, one consequence. End on what they look at next.
- Chase or climb: a single direction across the frame, obstacles met on the way, the place falling behind.
- Climax: approach, the threat's reaction, contact at [SECOND], what fills the frame straight afterwards.
- Quiet after: new light, slow gestures, a detail left over from the fight. The protagonist believes it is over.
- Final reveal: one continuous movement, from the protagonist to the whole place. Nothing gives it away before [SECOND]. Then [SIGNS IN ORDER, EACH WITH ITS SECOND]. The protagonist stays visible to the end.

5. APPEARANCE
Footage: [WHO SEEMS TO HAVE FILMED IT, AND IN WHICH CONDITIONS]. Exposure [LEVEL], contrast [LEVEL], colours [PALETTE]. The only strong colour is [COLOUR], on [WHAT].
Picture: full 16:9 frame, no black bars. Focus [DEEP OR SHALLOW]. Distance is suggested by [RAIN, SMOKE, HAZE, DUST].
Camera handling: [HOW IT BEHAVES IN EACH PLACE, AND IN WHICH SHOTS IT IS PERFECTLY STEADY].
Weight and speed: [HOW THE THREAT MOVES], [HOW MATERIALS GIVE WAY], [HOW WATER, FABRIC OR DEBRIS FALL], [HOW PEOPLE MOVE].
Surfaces: [SKIN], [CLOTHES], [OBJECTS], with their signs of age and use.

6. AUDIO
One line per sound, in the order of the film:
[CONSTANT BACKGROUND]
[SOUNDS OF THE PLACE AND THE PEOPLE]
[SOUND OF THE THREAT]
[SOUND OF EACH KEY EVENT: material + action]
[SILENCE, AND WHEN IT FALLS]
[SOUND OF THE FINAL REVEAL]
Neither music nor speech.

7. TO KEEP OUT
From the previsualisation: [BLOCKS, FLAT COLOURS, PUPPETS, SHAPES USED FOR FIRE AND WATER].
From the sheets: the grey backdrop, the side-by-side views, any person or animal shown twice.
Light: any source not listed in section 3. [LIKELY MISTAKES FOR THIS STORY].
Writing: titles, captions, logos, watermarks.
People and objects: [CLICHÉS AND EXTRAS THE MODEL MIGHT ADD].
Threat: [BODY PARTS IT DOES NOT HAVE, WHAT IS NEVER SHOWN WHOLE].
Spoilers: [WHAT CANNOT BE SEEN BEFORE WHICH SECOND].
Editing: additional cuts, slow motion, fades.
```

## Esempio compilato: la vichinga e il serpente marino

Il template applicato alla storia d'esempio della fase 1. Mostra il livello di dettaglio da raggiungere in ogni sezione.

Il film finale, generato dividendo la storia in riprese come nella fase 5:

https://github.com/user-attachments/assets/19977d36-8a3b-4850-9941-5f20d251505f

[Scarica il film in qualità originale](https://github.com/DarioFontanel/ai-film-prompts/releases/download/v1.0/vichinga-serpente-1080p.mp4) — 1080p, 29 secondi, 55 MB.

<details>
<summary><strong>Apri il prompt completo</strong></summary>

```text
1. THE FILM
A Viking chief at the tiller of her longship sees a wave rise beside her that does not break: a lightning flash shows that it is the side of a giant sea serpent. The serpent crushes the ship, and she sets fire to the fallen sail, runs up the broken mast and leaps at the animal's eye with her axe. She wakes on a quiet island and believes she is safe, until the view widens and the island turns out to be the back of something far bigger.
Live action, 16:9, 24 frames per second, 25 seconds, twelve shots, straight cuts at 2.5, 4, 6.5, 8.5, 10, 11.5, 13.5, 15.5, 17, 18.5 and 20.5 seconds and nowhere else.

2. THE REFERENCES
@video1 is the previsualisation. It decides cuts, camera, rhythm, positions and proportions. It says nothing about appearance: every plain block becomes a real person, real wood, real water or a real animal, and every stiff movement becomes a natural one.
Colour code of @video1:
- Bright red figure with a yellow braid = the chief of @image1.
- Grey jointed figures = the oarsmen, living men dressed like @image2.
- Dark blue surface = the sea. The dark blue hill beside the ship in shots 1 to 3 = a real wall of sea water.
- Green faceted wall and tubes = the body of the serpent of @image3. Lime green spiky lump = its head. Yellow ball with a black slit = its eye.
- Purple shapes in the water in shot 12 = the skin, flippers, tail, neck and head of the creature of @image4.
- Brown and beige boards = the ship's old tarred oak. Pale posts = the mast, the yard, the oars and the tiller. Off-white sheet = the wool sail. Blue discs = the round shields.
- Cyan axe = her axe: a plain iron bearded axe, 80 centimetres long, with an ash handle. Dark teal axe on the beach = the same axe, scorched black.
- Purple ball with an orange cone = a small clay oil lamp with a lit wick.
- Orange cones = real fire on wool and wood. Orange dots = small embers blown away by the wind.
- White balls = sea spray and thrown water, never hail, stones or snow. Thin pale lines = rain.
- Green cones and grey spikes on land = spruce trees and pointed rocks.
@image1 is the chief: her face, scarred eyebrow, blonde braid, faded red tunic, belt, wrapped leggings and shoes.
@image2 is the model for all the oarsmen: grey wool clothes, rope belt, wool cap. Sixteen different men with different faces, ages, beards and builds, never the same man twice.
@image3 is the serpent: its skin, overlapping diamond scales, colour, heavy brow and yellow eye. Shots 4 to 10.
@image4 is the creature that carries the island: grey-violet wrinkled skin, flippers, tail, long neck and head. Shot 12 only.
@image5 is the place for shot 1, the ship seen from another boat.
@image6 is the place for shot 2, the tiller and the hull seen from within, at the stern.
@image7 is the place for shot 3, the left-hand rail.
@image8 is the place for the end of shot 4, looking to the bow.
@image9 is the place for shot 5, the deck and the far rail before the impact.
@image10 is the place for shot 6, once the mast has fallen.
@image11 is the place for shot 7, under the fallen mast.
@image12 is the place for shot 8, the mast as a ramp.
@image13 is the place for shot 9, from the crane.
@image14 is the place for shot 10, the open sea and sky.
@image15 is the place for shot 11, the beach.
@image16 is the place for shot 12, the island from the air.
Images 5 to 16 lend their materials, light and colour. They were photographed with nobody around: in the film, people, serpent, wave, fire and action are always there. Images 5 to 13 show one and the same ship. Where an image and @video1 disagree about position, size or framing, @video1 wins.

3. CONSTANTS
Cast: one chief, sixteen oarsmen, one serpent, one island creature. She is the only woman and the only person in red. In shots 11 and 12 she is alone.
Main light: a single source, a low, pale gap where the storm clouds open just above the horizon, ahead of the ship and to its left. In shots 1 to 10 it is the last dark before dawn: almost night, but every shape can be read. In shots 11 and 12 it is an overcast early morning, brighter, with the light still low and from one side. The sides turned to the gap take a cold, whitish light; the opposite sides sink into shadow until their features can hardly be made out. Brief exceptions: lightning, which turns the whole frame pale for a few frames at 1.0, 6.75, 7.2 and 17.9 seconds, and the burning sail in shots 7 to 10, which lights only the nearest wood, scales and skin.
Weather: shots 1 to 10, a storm, with hard wind, slanting rain, spray and heavy grey cloud. Everybody and everything is soaked. Shots 11 and 12, the storm has gone: no rain, little wind, a calm grey sea.
Measurements: she is 1.70 metres tall. The ship is 28 metres long and 5 wide, with a mast 12 metres high and shields 90 centimetres across. The wave grows from 10 to 20 metres. The serpent's body is 6 metres thick, thicker than the ship is wide, and each of its scales is almost twice as wide as a shield. Its head is 10 metres long and its eye is as big as a shield. The island is 124 metres long, its trees 3 to 6 metres tall; the creature under it has flippers 28 metres long and a head 27 metres long. In doubt, make people and ship smaller.
The serpent and the creature are heavy living animals: muscle moves under the skin, folds open and close at every bend, water runs off them for seconds.
The ship is whole until 8.7 seconds. After that its left side stays crushed, and after 10.2 seconds the mast stays broken.

4. SHOT BY SHOT
Shot 1 (0 to 2.5 s). Camera on a small boat 1 metre above the water, 24mm lens, moving forward through the troughs from 43 to 21 metres from the ship, rolling with the sea. Dark swells pass close in front of the lens and hide the ship to its rail, then drop and show it again, pointing right, sail full, oars pulling. At 1.0 second lightning turns the sky pale for an instant. The bow climbs, hangs, and slams down into the next sea, and white water bursts over it and falls back in heavy sheets. Behind the ship, slowly, the water rises into a dark hill, higher than its rail and still growing.

Shot 2 (2.5 to 4 s). Camera on the stern deck, chest height, 35mm lens, handheld, 2 metres from her and edging closer, tilting with the ship. She is on the right, waist up, both hands closed hard round the wooden tiller, leaning her whole weight against it. The tiller kicks and drags her arms. Two loads of spray come over the rail and hit her; she blinks the water out of her eyes. Her wet braid whips to the right. She turns her head towards us, then something above and behind the camera makes her stop. Her eyes climb, her chin lifts, her mouth opens slightly.

Shot 3 (4 to 6.5 s). Camera on the deck behind her, 24mm lens, handheld, following her two steps, then sinking to knee height and tilting up. Seen from behind, she lets go of the tiller, crosses to the left-hand rail and grips it. Along the ship the oarsmen lose their rhythm and turn their heads one after another towards the sea. Beyond the rail a wall of black water climbs out of the frame, twenty metres high, foam sliding up its face the wrong way. She leans back and takes half a step away. From 5.75 seconds the wave simply stops: it hangs over the ship, does not curl and does not break. Only the rain keeps moving.

Shot 4 (6.5 to 8.5 s). Camera on the deck beside the mast, eye height, 28mm lens, starting on the wall of water straight across the left-hand rail, then a slow pan right to the bow. The mast is a dark post at the left edge, the tops of the shields run along the bottom. For a moment it is still only dark water. At 6.75 seconds lightning hits, the camera jolts, and in that pale light the water is skin: rows of wet, dark green diamond scales, each wider than a shield, sliding sideways past the ship in four thick coils stacked one on another. A second flash at 7.2 seconds. The camera pans along the moving body as it curves round in front of the stem post, higher than the frame. In the lower part of the picture the oarsmen shrink back on their chests, faces turned up. Nothing roars. It just keeps passing.

Shot 5 (8.5 to 10 s). Camera at the right-hand rail, chest height, 35mm lens, handheld, looking across the deck at the oarsmen on the far side. The dark scaled body fills everything behind them. At 8.7 seconds it leans in and hits the ship. The deck jumps, the camera is thrown and tips. The far rail bends inwards, holds for an instant, then splits from left to right: planks tear along the grain, shields crack in half and fly, oars snap and kick up. The men are thrown off their chests towards us one after another, arms up, the nearest landing in the bottom left corner of the picture. Cold spray bursts through the gaps. The mast on the right shudders but stands.

Shot 6 (10 to 11.5 s). Camera low on the stern deck, knee height, 28mm lens, handheld, looking forward along the ship and moving after her. The coil lies over the crushed left side like a wall, squeezing. She crouches in the middle of the deck with her back to us, the axe in her right hand. At 10.2 seconds the mast in front of her cracks a metre above the deck, throws splinters, leans and falls away from us, forward and to the left, dragging the sail down; ropes whip through the air and she throws her left arm over her head. At 11.0 seconds the top of the mast lands on the serpent's back, bounces once and stays there as a ramp. She is already up and sprinting towards it, tunic slapping her legs, past men crawling along the right-hand rail.

Shot 7 (11.5 to 13.5 s). Camera on the deck 2 metres from her, chest height, 40mm lens, handheld, very slow push in. Waist up, in profile, facing right. The fallen mast crosses the frame above her, the soaked sail hangs from it on the right, and behind her there are only scales, dark and close, slowly sliding. Her axe hangs in her right hand. In her left hand she holds the lit oil lamp, the little flame flattened by the wind. She draws the arm back, twists her shoulders and at 12.0 seconds throws. The clay breaks on the sail; oil runs down the wool and the fire climbs after it, low and blue at first, then with a heavy orange rush up the whole cloth. She jerks back and shields her face with her open left hand, eyes narrowed against the heat. Firelight slides over the wet scales behind her. She lowers the hand a little, and looks up along the mast.

Shot 8 (13.5 to 15.5 s). Camera standing at the right-hand rail, eye height, 35mm lens, handheld, following her with a pan to the right and a tilt up, always a little late. It starts looking back along the deck, with the stern post on the left and the foot of the broken mast on the right. Men crouch and crawl on the left with their arms over their heads. She comes straight through them, one foot on a chest, one on the broken stump, and up onto the mast. She runs up the sloping trunk from left to right, leaning forward, left arm out for balance, axe in her right hand, short quick steps that slip and recover on the wet wood. The sail burns under and behind her, flames bent over by the wind, black smoke and embers streaming away. The fire stays clear of her body and her face stays visible. She gets smaller as she climbs above the serpent's back into the dark sky.

Shot 9 (15.5 to 17 s). Camera on a crane, 7 metres above the water, 50mm lens, rising with her and drifting right. The great curve of the serpent's back fills the lower half of the frame, another coil behind it, rain running down the scales. She is a small red figure at the left. She takes her last three steps on the end of the mast and at 16.0 seconds jumps, both hands on the axe, arms going up over her head, body stretched in the air, braid flying out behind her. From the lower right the serpent's head pushes slowly into the frame, only partly seen: olive, rough, a heavy ridge of brow, and under it a closed lid. At 16.5 seconds the wrinkled lid slides open on a big wet yellow eye.

Shot 10 (17 to 18.5 s). Same crane, 85mm lens, slow push in. She falls through the rain from the upper left towards the head at the lower right, knees drawn up, the axe held high behind her head. The black slit of the eye tightens to a thread as it finds her. She does not look away. She lands with one foot on the thick brow, and with her whole back she brings the axe down: at 17.9 seconds the blade bites into the brow above the eye, and in the same instant lightning strikes the iron. The frame blows out. From 18.0 to 18.5 seconds it is pure white, with nothing in it.

Shot 11 (18.5 to 20.5 s). Cut from white to a quiet, pale morning. Camera on the beach, half a metre above the sand, 32mm lens, 2 metres from her, handheld and calm, rising gently as she rises. She drags herself out of the shallow water at the left on her hands and knees, soaked, sand stuck to her arms, coughing up water, the scorched axe lying beside her knee. Her hands sink into the wet sand. A blue shield and a broken plank lie behind her. She stops, drops back onto her heels, breathes in, and slowly lifts her face to the right. She sees grass, spruces, tall rocks, solid ground. Her shoulders drop. She believes it.

Shot 12 (20.5 to 25 s). Camera in a helicopter about 70 metres up, one single continuous zoom out from a 420mm lens to 27mm, smooth and steady, with no cut, finishing at 23.6 seconds. It begins with her alone on the sand, small, seen from above and behind, kneeling, opening her arms and tipping her head back to the sky, with the shield, the axe, a plank and an oar near her. The view widens: beach, boulders, grass, trees, the line of pointed rocks. By 22.5 seconds almost the whole island is in frame, low, green and peaceful in an empty grey sea, and she is a red dot on its near shore. Until then nothing gives it away. Then the water round the island darkens from below. At 22.6 seconds a huge flipper shows at the surface near the left end, then the other three, each pushing once, slowly, and a long ridged tail rolls up at the left end. The whole island lifts by two metres; water pours off its edge and uncovers grey-violet skin below the sand, and the trees sway together. From 23.2 seconds, beyond the right end of the island, a long neck breaks the surface and curves round towards the near shore, and a head as long as the ship comes up, seawater falling from it in slow white sheets, its heavy jaw dropping open a little. The camera only holds. At 24.1 seconds the wrinkled eyelid opens on a dull yellow eye, turned towards the beach where she kneels, and a tall column of breath mist blows up from the far side of the neck. The picture stays there until the last frame. She is still there, tiny.

5. APPEARANCE
Footage: it seems filmed by members of the crew, struggling to keep the camera up. Exposure slightly low, gentle contrast, subdued colours, focus never razor-sharp, grain in the dark areas. Dull slate, tar brown and wet green; her faded red is the only strong colour. Lightning and fire blow out to white. Full 16:9 frame in every shot, no black bars.
Lenses as given in each shot, mostly wide and normal, with nearly everything in focus. Distance is suggested by rain, spray and haze; the background stays readable. Some drops of water on the lens in shots 1 to 6.
On the ship the operator works handheld, on the same moving deck: the camera rolls with it, jumps at every impact and catches up with fast action after an instant, with natural motion blur. The crane, the beach and the helicopter are steadier. In shot 12 the camera does not shake at all.
Heavy things move slowly and do not stop at once. The serpent slides without hurry and its weight bends the ship before it breaks it. Oak creaks, bends, then tears in long splinters. Wet wool hangs and drags. Falling water takes seconds to come down from a great height. People are quick, clumsy and off balance.
Skin has pores, salt and broken veins. Wood, wool and iron are old, worn and plain.

6. AUDIO
Hard wind and rain on wood and cloth.
Waves slapping the hull, oars knocking, men breathing with the stroke.
One roll of thunder after each flash.
A long, low, wet scraping: scales passing along the hull.
Planks groaning, then splitting; shields cracking; men shouting without words.
The mast snapping like a gunshot, ropes whipping, the heavy thud as it lands.
A clay lamp breaking, then the deep rush of fire.
Her feet on wet wood and her breath, short and fast.
An axe hitting bone, one huge crack of lightning, then complete silence during the white.
Small waves on sand, a cough, her breathing, wind in the trees.
At the end, a very low groan that comes from under the water, then tons of sea crashing down from the creature's sides.
Neither music nor speech.

7. TO KEEP OUT
From the previsualisation: no grey or coloured blocks, no faceted surfaces, no plastic figures, no jointed dolls, no cones for fire, no balls for water, no flat empty sky.
From the sheets in @image1 to @image4: no mid-grey backdrop, no studio floor, no panels, no person or animal shown twice.
Light: any source other than the pale gap, the lightning and the fire described above. No sun disc, no moon, no lamps other than the one she throws, no studio lighting, no glow round the animals, no light coming from their eyes.
No text, titles, captions, subtitles, logos or watermarks.
No horned helmets, no armour, no fur, no extra women, no other ships, no people on the island except her.
No horns, wings, legs or fins on the serpent. Its whole length is never visible in one shot, and its mouth stays closed.
No blood and no wounds on the oarsmen.
No flippers, tail, neck or eye of the island creature before 22.5 seconds, and nothing strange about the island before then.
No extra cuts, no slow motion, no fades. The only white frame is the one from 18.0 to 18.5 seconds.
```

</details>

---

[← Fase 3](./fase-3-immagini.md) · [Indice](../README.md) · [Fase 5 →](./fase-5-clip.md)
