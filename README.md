# Anime Background Remover: A 6-Step PNG Edge and Transparency Checklist

<img width="1672" height="941" alt="Anime girl in a sheer lavender shawl stands between a pastel sky and a transparency checkerboard, illustrating how to fix white edges with an anime background remover." src="https://github.com/user-attachments/assets/7b6c7604-e130-40b5-ab32-e073c7a98564" />

*I tested an anime background remover on fine hair, white clothing and a sheer shawl to see where white edges and lost transparency show up.*

An anime background remover can save you hours of masking by hand, but a transparent anime PNG that looks clean on white can still hide a white edge or turn see-through fabric solid. An easy way to check is to put a solid color layer under the PNG.

If the area around the character turns that color, the file is transparent. Then view the edges on black, white, and mid-gray at 200% zoom. A white or tinted rim that shows up on dark backgrounds means leftover background color, and a sheer area that blocks the dark color has been saved as solid.

I ran into exactly that with a sheer shawl in my test. It looked fine on white, but on black its hem came back solid until I fixed it in Photopea, a free image editor that runs in your browser.

<img width="2256" height="1000" alt="Before and after crop of a sheer anime shawl hem on a black background, solid after the anime background remover and see-through after a layer mask fix in Photopea." src="https://github.com/user-attachments/assets/627a8412-63db-477f-99f1-f22d85384c7f" />

*After the anime background remover saved the shawl hem as solid, a layer mask in Photopea let the dark background show through again.*

That shawl was one of three anime illustrations I put through PixAI's Transparent BG Generator on December 7, 2026. I picked each one for a tricky edge: fine flyaway hair, a white uniform on a pale background, and a sheer shawl.

I checked every PNG in Photopea. None of them came back with a white fringe, but the tool redrew two of the faces, and the shawl was the only result I had to fix by hand.

Disclosure: *This article was created in collaboration with PixAI. It also includes my PixAI referral link. If you sign up through it and complete the qualifying steps, we both receive bonus credits, and I may earn extra credits if you top up later. It costs you nothing.*

Let's take a closer look at each result, so you can see what a background remover handles well and where it can still fall short. After that, I'll walk through how I fixed the shawl and the checks I now run on every transparent PNG before I use it.

## Testing an Anime Background Remover on Three Types of Anime Art

Before getting into what each cutout looked like, here's how I made the three test images and removed their backgrounds. I used the same model, settings, and tool for all of them, so any difference between the cutouts would come down to the art itself.

### How to Remove an Anime Background With PixAI's Transparent BG Generator

I generated each test image in PixAI with Tsubaki.3 in Pro mode, using a 3:5 aspect ratio and M resolution (768 × 1280). Quality Tag and Prompt Helper were turned off, and I left PixAI's default negative prompt in place.

Each image cost 3,000 credits, and I kept the first result every time. I also gave every character a flat, plain background so that any leftover color would be easy to trace back to where it came from.

To create each cutout, I opened [PixAI's Transparent BG Generator](https://pixai.art/ai-tools/transparent-background), an anime background remover built for illustrations, clicked Choose from task, picked the image, and pressed Generate.

Each run cost 8,000 credits, and I saved the result with the download button. The tool runs on PixAI Edit Pro, which redraws the image while it removes the background, so every cutout came back slightly larger than the original, at 971 × 1620.

<img width="2949" height="1114" alt="Two steps in PixAI's Transparent BG Generator, an anime background remover: an anime illustration loaded with the Generate button, then the cutout result with the download button." src="https://github.com/user-attachments/assets/7c909a03-206d-4c7e-8b0b-367cd50b7fbe" />

*In PixAI's Transparent BG Generator, I chose the image from my tasks, clicked Generate for 8,000 credits and downloaded the transparent PNG from the result panel.*

One thing I noticed is that the result panel shows your cutout on a plain light background rather than a checkerboard, so the preview alone can't tell you whether the background is really gone.

The file type can't tell you either. My three original images were PNGs too, and PNGs can hold transparency, but every pixel in them was solid, background included.

To be sure, I opened each cutout in Photopea. A gray-and-white checkerboard showed all around each character, right up to the outline, which is how Photopea shows empty space. That confirmed all three backgrounds had been removed.

To try it yourself, [sign in to PixAI](https://eap.pixai.art/go/abirami), run one of your own anime images through the Transparent BG Generator, download the PNG, and place it on a dark background before you use it anywhere.

### Fine Anime Hair: No White Fringe, but a Redrawn Face

My first test used long navy hair with thin flyaway strands crossing a pale pink background. Fine strands are where leftover background color tends to hide, since each one is only a few pixels wide and partly see-through.

The cutout handled them well. Even single strands floating above her head survived, and on black they stayed dark navy without a pink or white rim. The semi-transparent pixels along the edges were navy as well, which shows the tool replaced the old pink in those edge pixels with navy instead of simply fading it out.

<img width="2436" height="656" alt="Fine anime hair strands shown on pale pink, on a checkerboard, on white and on black after using an anime background remover, with no white fringe on the dark background." src="https://github.com/user-attachments/assets/ca14fc81-7e49-4a6a-ae45-e0e03920a13f" />

*The anime background remover kept the thin flyaway strands, and on black they stayed dark navy with no pink or white fringe from the old background.*

What I didn't expect was a change to her face. Since the tool redraws the image, she came back with larger eyes, heavier lashes, glossier lips, and a little less head tilt. Her hair and shirt kept their original design, but if you're working with an established character, it’s a good idea to compare the face with your original before you use the cutout.

<img width="2192" height="1080" alt="Original anime face next to the same face after an anime background remover, showing larger redrawn eyes, heavier lashes and glossier lips." src="https://github.com/user-attachments/assets/e54eb2a7-dd9e-4e62-9d01-ccc25af88674" />

*The edges came out clean, but the anime background remover also redrew her face, giving her larger eyes, heavier lashes and glossier lips than the original.*

### White Clothing on a Light Background: Fringe or Fabric Edge?

Next, I tested a white sailor uniform against a very pale blue background. On paper, this should be the hardest edge to separate, because the brightest parts of the uniform were only a few RGB levels away from the background color.

Even so, the shoulders and sleeves showed no blue rim or white halo when I checked them on black at 4× zoom. A thin ring of pale pixels did run along the edge of the uniform, but those pixels were neutral white, not blue, and only about 3% opaque, so they disappeared against black.

This is also how you can tell fringe apart from fabric. A stray rim that matches the old background color is leftover fringe, while one that matches the garment is just the clothing's own soft edge and can stay.

<img width="2436" height="1164" alt="White sailor uniform shoulder shown on pale blue, on a checkerboard, on white and on black after an anime background remover, with a 4x zoom on black showing no white edge. " src="https://github.com/user-attachments/assets/5b14b61e-69cc-4ac6-bf73-4e4ae1f98021" />

*Even with a white uniform on a pale blue background, the anime background remover left no blue rim or white halo on the shoulder when I checked it on black at 4× zoom.*

The edges passed, but the face didn't come through untouched. As with the first image, it was redrawn with a straighter head and a warmer skin tone.

### Sheer Fabric: Looks See-Through but Saved as Solid

For the third test, I used a sheer lavender chiffon shawl on a flat orange background. In the original image, the orange shows through wherever the hem hangs over the background, so the fabric looks peach in those areas.

The tool removed the orange cleanly, and on a white background the shawl still looked sheer, because her arm and body are painted into the fabric. The hems that had hung over the orange, however, came back solid. Neither the checkerboard nor the black background showed through them.

<img width="2484" height="668" alt="Sheer lavender anime shawl hem shown on orange, on a checkerboard, on white and on black after an anime background remover, with the hem saved as solid fabric." src="https://github.com/user-attachments/assets/dbadc706-54d7-46c0-b80d-e915407d17cd" />

*The anime background remover cleaned the orange off the shawl's outline, but the hem came back solid, so neither the checkerboard nor the black background shows through it.*

I didn't catch this right away on the checkerboard, but a striped background made it obvious, since stripes either show through a sheer area or stop at its edge. I'd test every sheer accessory this way before relying on it.

<img width="1942" height="1240" alt="Anime character's sheer lavender shawl from an anime background remover placed over red and white stripes, with the hem blocking the stripes like solid fabric." src="https://github.com/user-attachments/assets/5b076ceb-6d52-442b-ad2e-bbd417907ad3" />

*Over a striped background, the shawl hem from the anime background remover blocks the stripes, which shows the fabric was saved as solid even though it looks sheer on white.*

So the white edge I went looking for never appeared. The shawl, on the other hand, needed fixing before I could place it on anything darker than white.

## How to Remove White Edges and Fix Sheer Fabric in a Transparent PNG

Edge problems in a cutout generally fall into two groups. Either some of the old background color is left around the outline, or part of the character has lost transparency it should have kept. Photopea can handle both.

### How to Remove a White Edge With Defringe in Photopea

None of my cutouts had a white edge, so I didn't use this fix in my own test. If you do need to remove white edges, PixAI's guide to [making a background transparent](https://blog.pixai.art/en/how-to-make-background-transparent-white-edges/) without white edges recommends these steps in Photopea.

1. Select the PNG layer, open the Layer menu, and choose Defringe. This replaces the old background color along the edge with color from inside the shape.

2. If a rim is still visible, Ctrl-click (⌘-click on Mac) the layer thumbnail to select the character's shape.

3. Open the Select menu, go to Modify, choose Contract, and enter 1 px.

4. Open the Select menu again, choose Inverse, and press Delete.

Contracting the selection by a pixel can also remove the thinnest hair tips, so zoom in and check them afterward. If strands are missing or background color is trapped inside ribbon loops, the same guide explains how to restore those details with a mask on the original image.

### How to Make Sheer Fabric Transparent Again With a Layer Mask

The shawl needed the opposite fix. Instead of removing leftover color, I had to make part of the fabric see-through again, which took the following six steps in Photopea.

1. Open the PNG and add a black backdrop. In the Layer menu, go to New Fill Layer, choose Color Fill, set it to #000000, and drag the new layer below the character.

2. Select the character layer, then open the Layer menu, go to Raster Mask, and choose Reveal All.

3. With the Polygonal Lasso set to Add to selection, draw around the parts of the hem that hung over the background in the original image. Stay just inside the outline and away from her body.

4. Open the Select menu, go to Modify, choose Feather, and enter 2 px.

5. Click the mask thumbnail, open the Edit menu, choose Fill, and fill the selection with the custom color #B3B3B3. This makes the selected fabric about 70% solid.

6. Deselect, then open the Filter menu, go to Blur, and apply Gaussian Blur at 10 px to soften the transition.

<img width="2560" height="1442" alt="Photopea polygonal lasso selection around two anime shawl hem flaps on a layer mask, used to fix a sheer fabric cutout from an anime background remover." src="https://github.com/user-attachments/assets/0d6f1344-7c44-4588-9b03-5a7abb9540c5" />

*I used the Polygonal Lasso in Add mode to select only the parts of the shawl hem that hung over the background, staying just inside the outline and away from the body.*

The gray value and the blur radius have the biggest effect on the result. A lighter gray keeps more of the fabric visible, a darker gray lets more of the background through, and the blur hides the line where the fade starts.

<img width="2429" height="1014" alt="Photopea Fill dialog set to #B3B3B3 and Gaussian Blur set to 10 px on a layer mask, used to fix a sheer shawl after an anime background remover." src="https://github.com/user-attachments/assets/18ad5557-1d65-42fb-a5b0-462c7778cd16" />

*Filling the mask with #B3B3B3 and then blurring it by 10 px made the hem about 70% solid and faded it smoothly into the rest of the shawl.*

Getting there took a few attempts. My first fill used 50% gray (#808080) with no blur, and on black the hem looked like a muddy stain with hard edges.

My first selection also sat too far from the outline, which left a solid pink rim around the faded area. And because Photopea's Move tool had Auto-Select turned on, a stray click early on shifted the whole layer, so my first export cut off her head. I'd recommend unticking Auto-Select before you begin.

<img width="2696" height="1014" alt="Two Photopea views of an anime shawl hem on black after an anime background remover, comparing a harsh 50 percent mask fill with a softer 70 percent fill and 10 px blur." src="https://github.com/user-attachments/assets/1aac84c4-7e2a-43c3-8dfa-7cfa79cb948f" />

*My first try at 50% with no blur turned the hem into a muddy patch with hard edges, while 70% with a 10 px blur faded it into the rest of the shawl.*

### Re-Export and Recheck: What Still Looks Wrong

To finish, I opened the File menu, chose Export as, and saved the file as a PNG. Then I reopened it in a new tab and checked it on black and on stripes again.

It opened as a single layer, which confirmed the fade was saved in the PNG itself, and the stripes now showed through both hem flaps. When I compared it with the original cutout, only the hem areas had changed. The outline was still solid, and the faded fabric sat at about 70% opacity.

<img width="1954" height="620" alt="Before and after view of an anime shawl from an anime background remover over red and white stripes, with the stripes blocked before the fix and visible through the hem after." src="https://github.com/user-attachments/assets/a606a020-b10b-46b2-aeb7-1bd2967750b4" />

*After the fix, the stripes show through both hem flaps, so the shawl from the anime background remover is see-through again on a busy background.*

The result is an improvement, though it isn't perfect. The fade is even across each flap rather than following the folds, so it reads more like thinner fabric than real chiffon. On black, the hem takes on a smoky gray-mauve tint, a faint glow runs along the outline, and a soft edge is visible where the fade begins.

<img width="2560" height="1444" alt="Re-exported transparent anime PNG from an anime background remover reopened in Photopea on a black background, showing the faded shawl hems after the fix." src="https://github.com/user-attachments/assets/ab4dc0a3-a87c-4f73-ac27-1e2ea009ce61" />

*I reopened the exported PNG on black to confirm the fade was saved in the file, and it still shows a soft edge on the left hem and a smoky tint on the right.*

I'd be happy using this version on a mid-tone graphic. For a dark overlay, I'd follow the advice for sheer materials in [PixAI's white edges guide](https://blog.pixai.art/en/how-to-make-background-transparent-white-edges/) and generate the character on the background color I plan to use. That way, the fabric is drawn with that color already showing through. The guide also shows a white tulle veil keeping its transparency with this tool, so results can vary from one fabric to another.

## Check Your Transparent Anime PNG Before You Use It

Here's an overview of the six checks I now run on every cutout.

Each one comes from something my three tests turned up, from fringe in fine hair to fabric that only looks sheer on white, and you can use the same list for your own transparent anime PNG.

1. Put a solid color layer under the PNG to confirm it's really transparent.

2. Check the edges on black, white, and mid-gray (#808080) at 200% zoom.

3. Zoom in on hair tips, ribbon loops, and sheer areas.

4. Place any sheer fabric over a striped background.

5. Compare the face with your original image.

6. Export as PNG (not JPEG or WebP), reopen the file, and check it on a dark color again.

<img width="1600" height="1100" alt="Six-step checklist for testing a transparent anime PNG from an anime background remover: color layer, black white and gray at 200%, hair and sheer areas, stripe test, face check, and export recheck." src="https://github.com/user-attachments/assets/d90d110b-75fd-4c72-b641-9bfbd65842ae" />

*I ran every cutout from the anime background remover through these six checks before I used it anywhere.*

Running those checks on my three samples turned up a different result each time. The fine hair came through with no fringe on any background, but the face was redrawn, so I compared it with the original before using the file. The white uniform also showed no fringe. The faint white pixels along its edge came from the fabric itself, so I left them. Its face was redrawn too.

The sheer shawl was the only sample that needed a fix. Its hem came back solid where it had hung over the orange background, so I faded it in Photopea with a #B3B3B3 fill and a 10 px blur, then re-exported the PNG.

<img width="1800" height="1120" alt="Results table for three transparent anime PNGs. Fine hair: no fringe, face redrawn. White uniform: no fringe, faint white edge pixels from the fabric, face redrawn. Sheer shawl: hem came back solid, faded in Photopea with a #B3B3B3 fill and 10 px blur." src="https://github.com/user-attachments/assets/f62fded8-1f4d-4518-9bde-78470268a832" />

*Each sample from the anime background remover passed or failed a different check, and the shawl was the only one I had to fix.*

As a final test, I placed the fixed shawl on a 1920 × 1080 "Starting soon" stream screen. On the mid-tone background, the faded hems pick up the color behind them, and the shawl reads as sheer again. The same checks apply whether you're making a stream overlay, a sticker, or a transparent character sprite.

<img width="1920" height="1080" alt="Transparent anime PNG from an anime background remover placed on a violet and teal stream starting soon screen, with the background visible through the sheer shawl hem." src="https://github.com/user-attachments/assets/a0a906e4-bc02-482e-a4d2-3e37150ecae9" />

*On a mid-tone stream screen, the fixed PNG from the anime background remover lets the background color show through the shawl hem, which is the setting it was meant for.*

If you'd like to run the same test on your own art, PixAI's anime background remover is a good place to start. If you're new to PixAI, you can sign up through [my invitation link](https://pixai.art/referral?refCode=QCZS8EZS&utm_source=referral&ref_entry=bonus_quest&ref_platform=web).

Verify your email if you registered with one, claim the Daily Reward on two separate days, and generate at least one image or video. We'll each receive 50,000 credits within 24 hours of you completing the last step, and I earn credits as the inviter too. You can read the [full referral terms](https://blog.pixai.art/en/pixai-referral-program/) before signing up.

## Transparent Anime PNG FAQ

Here are short answers to a few questions you might still have about using an anime background remover and checking your transparent PNG afterward.

### Why Does My Transparent PNG Have a White Outline?

It usually means some of the old background color is still mixed into the soft pixels along the outline. The rim is easy to miss on white and obvious on dark backgrounds. If its tint matches the old background, it's fringe, and Photopea's Defringe command removes most of it.

### How Can I Tell if a PNG Is Actually Transparent?

Put a solid color layer under it in an editor such as Photopea. If the area around the character turns that color, the PNG is transparent. The file type alone won't tell you, since all three of my original images were PNGs without a single transparent pixel.

### What Should I Check if Background Removal Erases Fine Hair or Changes Sheer Fabric?

Compare the hair tips with your original image, and place any sheer fabric over stripes to see whether the background shows through. Lost detail can be restored with a mask, and solid fabric can be faded back to sheer the way I did here. If the asset is headed somewhere dark, such as a stream overlay or a transparent character sprite in a dark scene, generating the character on that background can give a cleaner result.
