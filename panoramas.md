# Photo panoramas for each course (Higgsfield)

Each course can show a photorealistic wide panorama of its location wrapped around the horizon. The game already supports it: add the generated file name to `PANO.files` in `index.html` (search for `const PANO=`), keyed by the course key below. Courses without a file keep the painted ridgelines.

**Settings:** model `gpt_image_2_6`, aspect ratio **21:9**, quality **high**, resolution **4k** (about 3.25 credits each, 39 credits for all 12).

**Every prompt must keep:** the horizon at about 42% up from the bottom of the frame, no road, no cars, no people, no text, no watermark, no vignette, and both left and right edges similar in colour and content so the mirrored halves join cleanly.

| Key | Prompt |
|---|---|
| PACIFIC | Ultra-wide cylindrical panoramic photograph of the Big Sur coastline in California at golden-hour sunrise, rugged green cliffs dropping into a calm blue Pacific, soft peach sky with thin high clouds, distant headlands fading into sea haze, photorealistic, natural colour, horizon at 42% from the bottom, no road, no people, no text |
| REDWOOD | Ultra-wide panoramic photograph from a clearing in a Northern California redwood forest, towering redwood trunks receding into soft morning fog, ferns on the ground, cool green-grey light, distant forested hills, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| MOJAVE | Ultra-wide panoramic photograph of the open Mojave Desert at midday, flat creosote-dotted desert floor, distant jagged brown mountain ranges, deep blue sky with a few cumulus clouds, heat haze on the horizon, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| MONUMENT | Ultra-wide panoramic photograph of Monument Valley at sunset, red sandstone buttes and mesas in the middle distance, warm orange light raking across the rock, red sand and sagebrush, gradient sky from blue to apricot, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| ROCKIES | Ultra-wide panoramic photograph of the Colorado Rocky Mountains in summer, snow-capped granite peaks above dark pine forest and alpine meadows, crisp blue sky with scattered clouds, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| PLAINS | Ultra-wide panoramic photograph of the Great Plains of Nebraska, endless golden wheat and green prairie under a huge sky with towering white cumulus clouds, a distant farm and grain silo, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| CHICAGO | Ultra-wide panoramic photograph of the Chicago skyline across Lake Michigan at dusk, glowing skyscraper windows, purple and orange sunset sky, calm lake reflecting the city lights, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| APPALACHIA | Ultra-wide panoramic photograph from the Blue Ridge Mountains in peak autumn, layered blue ridgelines fading into haze, forests of red, orange and yellow trees in the foreground hills, warm late-afternoon light, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| MIAMI | Ultra-wide panoramic photograph of Miami Beach at sunset, turquoise ocean and white sand, palm trees, pastel Art Deco hotels and high-rises along the shore, pink and violet sky, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| BAYOU | Ultra-wide panoramic photograph of the Atchafalaya Basin swamp in Louisiana at dusk, bald cypress trees with hanging Spanish moss standing in still dark water, low mist, muted green and grey light, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| NEW YORK | Ultra-wide panoramic night photograph of the Manhattan skyline from the East River, illuminated skyscrapers and bridges, deep blue night sky, city lights reflecting on the water, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
| ALASKA | Ultra-wide panoramic night photograph of the Brooks Range in Alaska under green aurora borealis, snow-covered mountains and tundra, scattered spruce, starry sky, photorealistic, horizon at 42% from the bottom, no road, no people, no text |
