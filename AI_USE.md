# AI Use Log

This file documents how AI was used in this project, as required for DSC 180 (Piazza @129). It lists every prompt used to build the code and the report, and how the results were tested.

**Tool:** Claude (Anthropic), in the Claude desktop app (Session 1) and Claude Code on the web (Sessions 2 onward).
**Student:** Sahar Zahir · **Mentor:** Victor Minces

---

## Part 1: Code

Each prompt is copied exactly as I sent it. A back-and-forth on one feature is grouped under a single session.

### Session 1: First version of the harmonics app (Oct 2, 2026)
**Chat:** "Understanding vibe coding"

**Prompt 1:**
> Can you explain to me what vibe coding is

**What Claude produced:** An explanation of vibe coding: describing what you want in plain language and letting AI write the code, its benefits, its risks, and how it differs from AI-assisted coding.

**Prompt 2:**
> Perfect, I just got an assignment to vibe code this web app about sound and frequency. I can describe what my mentor told me to do and give you a picture of his vibe code, could you help me achieve this?

**Prompt 3:**
> With that set up make a web app: Set up amplitude of the fundamental frequency (f0) and harmonics
>
> * Control: fundamental frequency
> * Waveform box
> * Fourier transform box
>
> Essentially recreating what we were shown in class

**What Claude produced:** The first app, "soundLab harmonics", as a single web page. It has an f0 control (slider plus number box, 20 Hz to 2 kHz), 60 harmonic bars that work as sliders with presets (Sine, Saw, Odd/square, Triangle, Flat, Clear), a waveform window with an adjustable time window (2 to 100 ms), and a Fourier transform (spectrum) window that measures the real sound with an FFT, on a log or linear scale. It also has noise and level controls.

**How I tested it:**
Me: [e.g., Opened it in the desktop app. Pressed Start audio and listened. Clicked Saw and then Odd (square) and checked that the waveform changed from a ramp to a blocky shape and every other spectrum peak disappeared. Compared it against my mentor's version from class.]

**Prompt 4:**
> here are some extra messages from my mentor, does this have everything he is asking for?
>
> [pasted Victor Minces's Sep 29 email: set up Claude Code; create a web app with sliders for the fundamental frequency and harmonics; a control for the fundamental frequency; a window showing the waveform; a window showing the Fourier transform]

**What Claude produced:** A check of the app against each requirement in the email: all the web app requirements were covered. It noted that the one item not covered was setting up Claude Code, which I had to do on my own computer.

**Prompt 5:**
> So I am in the desktop app right now can you detect that?

**What Claude produced:** An explanation that this was a regular chat, not Claude Code, and how to find the Code tab in the desktop app.

### Session 2: Partials Lab, the first build (Oct 13, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> -Make an app that allows you to add frequencies and amplitudes by typing. Make sure you can see the waveform and hear the sound.
> Play with it.
> Add 'random' frequencies.
> Add a frequency and its multiples e.g. 100, 200, 300,...
> Compare how they sound. Compare how they look.
> For the waveform window, make sure that you can change the scale. See many seconds, 100 ms, etc.
>
> -Get creative, control sound (e.g. fundamental, number of harmonics, you name it) with some gesture (body positions from the camera, accelerometer, maybe something else....)
>
> make the colors follow a neutral color palette browns and desert tones

**What Claude produced:** Claude rebuilt the app as "Partials Lab", a single web page. It has two sounds, A and B, each a list of frequency/amplitude rows I can type, or enter as a list like "100, 200:0.5, 300". A note under each list says whether the sound is harmonic, periodic or inharmonic, and how often its waveform repeats. A Generate panel makes a frequency and its multiples (with equal, 1/n, 1/n² or odd-only amplitudes), random frequencies, and side-by-side comparisons (multiples vs random, multiples vs detuned ±3%, missing fundamental). The waveform view's time window goes from 1 ms to 20 s (preset buttons, a slider, mouse-wheel zoom), with height controls and a "scroll in time" mode. The spectrum view shows one line per frequency on a log scale, in dB or linear. Hear A / B / A⇄B compares the sounds by ear. A gesture synth controls the fundamental, number of harmonics, brightness and stretch with sliders, a touch pad, phone tilt/shake, or camera body tracking. Colours use a brown/desert palette.

**How I tested it:**
Me: [e.g., opened it, pressed Sound on, compared "multiples vs random" by ear and by looking at the waveform at 10 ms and 10 s, tried the touch pad.]
Claude's checks: ran the page in a headless Chrome browser at desktop and phone widths, in light and dark mode. Typed a list, generated multiples and random sets, and used the touch pad, checking for errors. Took screenshots and fixed what they showed: frequency boxes that cut off long numbers, a wrapping column header, and overlapping labels on the pad and spectrum.

### Session 3: Hosting and sharing (Oct 13, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> Is this under a git repo on my account?

**Prompt 2:**
> Ok so I need to publish the website?

**Prompt 3:**
> Yeah I would like a private link how do I do that

**Prompt 4:**
> perfect now lets launch it as a public link

**What Claude produced:** Confirmed the code was in my GitHub repo saharzahir/VibeCode-Practice on the branch claude/zen-rubin-1d17o3. Explained when a web address is needed (phone tilt, and the camera in some browsers). Published a private claude.ai link to the app. For a public link, explained the two options: the Share menu on the claude.ai page, or GitHub Pages (Settings > Pages > pick the branch).

**How I tested it:**
Me: [e.g., opened the private link; set up / tried GitHub Pages.]
Claude's checks: confirmed the branch on GitHub and the published link.

### Session 4: Redesign (Oct 13, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1** (with two reference images: a desert dune colour palette and the "KIMI Aviation" website):
> can we make the website look more modern and follow these color patterns it looks so dingy right now.

**What Claude produced:** A new look built on the dune palette (#D2D9D8, #D9C3A9, #BF9B7A, #A67458, #734B34). A rounded header shows a hazy sky over three dune layers, with a thin, wide-spaced "PARTIALS / LAB" title like the KIMI site. Panels are frosted "glass", buttons and switches are pill-shaped, and sliders are thin and fill up to the handle. New fonts (Jost and Manrope). A light "day" theme and a dark "dusk" theme follow the device setting.

**How I tested it:**
Me: [e.g., opened the updated link and compared it with the reference images.]
Claude's checks: screenshots in light and dark mode. Fixed one problem: the Hear switch looked washed out in the dark header.

### Session 5: Understanding the app (Oct 13 to Oct 19, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1** (Oct 13):
> what does the stretch refer to woth the head tild in the camera setting

**Prompt 2** (Oct 19):
> Can you give me in depth writing about what this webpage does

**What Claude produced:** An explanation of "stretch": the harmonics are pushed off exact whole-number multiples (harmonic n plays at f0 × n^(1+stretch)), and the more the head tilts, the more stretch is applied. Then a document, "Partials Lab: How It Works", covering the acoustics ideas behind the app, a tour of every panel, the gesture controls, how the app is built (with a diagram), experiments to try, and the app's limits.

**How I tested it:**
Me: [e.g., read the document and checked it against the app.]

### Session 6: Voice recording and vowel synthesis (Oct 28, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> theres a few things we need to add:
>
> 1-Add a microphone button. It activates the microphone. Through the app you can visualize the 'waveform' and the spectrum.
> 2-pick a few vowels (match the tone), make sure the fundamental is the same. Tinker withe the harmonics (sliders) so you recreate your vowels. Save the original sound and the  synthesized sound so you share it with the class. Try the same vowels with a different pitch. Note the differences. Send a video by Monday afternoon. Less than 3 minutes.
> 3-Find an automatic way of synthesizing your vowels. That means finding the fundamental frequency and the harmonics and playing stuff back. (this might be difficult). You can fail.
> Let me know anytime if you have any questions.
>  we need to discuss back and forth how to approach 3

**What Claude produced:** For parts 1 and 2, a Voice panel with a microphone button and level meter, a live waveform and spectrum of my voice, pitch detection, recording up to 10 s, Hear "Voice" and "Voice⇄A" to compare my recording with Sound A, a spectrum hover that reads my voice's level at any frequency as an amplitude to type in, "Use as base frequency", and saving the original and the synthesized sounds as .wav files. For part 3, Claude first laid out the options (copy the harmonics exactly vs copy the vowel's overall shape; one snapshot vs following changes over time) and asked me four questions: where it should live, whether it needs to change pitch, whether my teacher named a method, and how high my voice is.

**Prompt 2:**
> lets do it as a button, change-pitch so its inclusive, no method mentioned and I have a fairly high voice

**What Claude produced:** A "Synthesize from recording" button that measures each harmonic of my recording and rebuilds it in Sound A. A "Change pitch" slider (±12 semitones) rebuilds the vowel at a new pitch from its shape: a line through the harmonic peaks, chosen because it works better for a high voice. An option puts a "plain copy" in Sound B, so I can hear why keeping the shape matters. The vowel shape is drawn as a dashed line on the spectrum.

**How I tested it:**
Me: [e.g., recorded my own vowels, tried Use as base frequency, copied amplitudes by hand, used Synthesize from recording and Change pitch, compared Voice⇄A and A⇄B, saved the .wav files.]
Claude's checks: fed a fake microphone into a headless browser, using synthetic "ah" vowels with known resonances (150 Hz and a high 330 Hz voice, with slight vibrato and breath noise). Pitch was detected exactly. Recording and saving produced the expected .wav files. After shifting the pitch, Sound A stayed within about 2 to 5 dB of the true vowel shape, while the plain copy in B drifted 6 to 11 dB away.

**Follow-up questions in this session** (explanations, no code changes):
> What am i supposed to do

> is this right

(sent with a screenshot of the merged pull request on GitHub)

> please explain to me as if I were a 5 yr old what each thing does and why we have different harmonics

> How does the mic work

**What Claude produced:** A step-by-step plan for the assignment and the video. Confirmation that my merge was correct, plus the GitHub Pages link. A simple explanation of sound, harmonics and every part of the app. An explanation of how the microphone is sampled, drawn, analysed for pitch, and recorded.

**How I tested it:**
Me: merged the pull request on GitHub and checked it with Claude [add anything else you did].

### Session 7: Filter and Morph Lab (Nov 2 to Nov 3, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1** (Nov 2):
> add these additions to the website:
>
> 1 - Incorporate a filter
> 2 - replicate the vowels by maxing all the harmonics and fundamental, and applying a filter. (send me a video, 1 minute)
> Add 1 and two to the sound lab application.
>
> 3 - Record two sounds, add a slider that goes between those two sounds, when the slider is all the way to one end, you will hear one sound, when it is all the way to the other end, you will hear the other sound. When is allong the path it will 'interpolate the sounds'.
> 4 - Generalize 3, to two dimensions. Make a square (2 dimensional space), make it so you can record sounds and assign them to 'dots' in that square. Then when you click on the square, you will generate a sound such that if you click on one of the recorded sounds you will hear the recorded sound.
> (3 and 4 are an app on their own)
>
>
> also review this part we added:
> 1-Add a microphone button. It activates the microphone. Through the app you can visualize the 'waveform' and the spectrum.
> 2-pick a few vowels (match the tone), make sure the fundamental is the same. Tinker withe the harmonics (sliders) so you recreate your vowels. Save the original sound and the  synthesized sound so you share it with the class. Try the same vowels with a different pitch. Note the differences. Send a video by Monday afternoon. Less than 3 minutes.
> 3-Find an automatic way of synthesizing your vowels. That means finding the fundamental frequency and the harmonics and playing stuff back. (this might be difficult). You can fail.

**What Claude produced:** For parts 1 and 2, a Filter panel in Partials Lab. It has up to 6 bands (band-pass, low-pass, high-pass, peak), each with frequency, width (Q) and level, plus Filter A / Filter B switches. Presets cover low-, high- and band-pass and the vowels ah, ee, oo, eh. "Fill A with a flat source" sets every harmonic to amplitude 1 ("maxing all the harmonics"), and "Fit to my recording" finds my vowel's resonances and turns them into bands. The filter affects the sound, the waveform, the spectrum and the saved files. For parts 3 and 4, a new app, Morph Lab. It records up to 8 sounds (four example vowels are included). A Line slider moves between two sounds (part 3). In a Square, each sound is a dot, and pressing anywhere blends the sounds by distance (part 4); an Arrange mode moves the dots. The blend mixes pitch and vowel shape, and on a dot it plays the real recording. A Crossfade mode is included for comparison. Both apps also got a built-in "How to do the assignments" guide, and Claude wrote a step-by-step tutorial for the previous week's features.

**How I tested it:**
Me: merged the pull request on GitHub and opened the live site [add what you tried: presets, Fit to my recording, the line slider, the square].
Claude's checks: the filter maths matched the browser's own filter exactly (0.0000 dB difference) for every filter type. "Fit to my recording" found resonances at 712, 1166 and 2601 Hz on a test vowel whose true values were 700, 1200 and 2600 Hz. In Morph Lab, halfway between a 220 Hz and a 330 Hz sound gave 269.5 Hz (the musical midpoint), the centre of the square gave 25% of each of four sounds, and pressing on a dot gave 100% of that sound. Recording a new sound with a fake microphone worked. Also checked at phone width and in dark mode.

**Follow-up questions in this session** (Nov 3; explanations, no code changes):
> How do I reset a recording if I dont like how it came out

> So does the partials lab section where I'm recording my own voice just allow me to study the different components of my voice and thats its purpose? Just to study the frequency and wavelengths of my voice making vowel noises?

> how does part 1 rebuild my voice? How do I use the instrument to do that?

> where do I set the count?

> where is the filter?

> is it on there now?

> what does the generate and filter panel do because it seems like nothing

**What Claude produced:** How to redo a recording in each app. The purpose of the Voice panel: measure, rebuild, compare, change. A worked example of rebuilding a vowel by hand. Where the Count box is. That the Filter panel was missing from my live site because the second pull request hadn't been merged yet; after I merged it, Claude confirmed it was live. A one-minute test to clearly hear what Generate and Filter do.

**How I tested it:**
Me: merged the second pull request and reloaded the live site; [add what you tried after the one-minute test].

### Session 8: Help filling in this AI-use log (Nov 7, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> would you be able to fill in something based on the work we've done, this doesn't have to do with changes to the application.

**Prompt 2:**
> Can you give me this in a copy paste ready format

**What Claude produced:** A filled-in version of this log's template from the chat history: each prompt copied exactly, grouped into sessions, with what Claude produced and what Claude tested, and placeholders where only I knew what I had done. Then the same text as plain text, ready to paste into a document.

**How I tested it:**
Me: [e.g., read it against what I remembered doing and filled in the placeholders.]

### Session 9: A simpler three-tab app, noise and fricatives, and a glass look (Nov 9, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> We have some additions to the website!
>
> Make your 2d vowel reconstruction to work as expected. You record vowels and attach them to a position, you reconstruct those vowels digitally in terms of their fundamental and harmonics, then you make it so when you click on a new position, the code interpolates the fundamental and harmonics based on the distance to the vowels you recorded.
> Also, incorporate noise and a filter (in case you didn't) on your soundlab app (the first one we did). Then play by hand with the filter to try to recreate fricatives (shh, fff, jjj, sss).
>
> Do you have any questions before we move forward?

**What Claude produced:** Before building, Claude asked five questions: what had not worked as expected, what to play exactly on a recorded vowel, whether to blend the harmonics by number or by the vowel's shape, what "jjj" meant, and whether to add fricative presets or leave them to be found by hand.

**Prompt 2:**
> 1. Go with the suggested
> 2.  the jjj sound is supposed to be like a buzzing shhh and for the filters here maybe add a filter to the morph page too so its there for utilization. Also no preset
> 3. I will make the video
>
>
> Before we move forward I'm getting a little confused with the interface of the app. Is there any possible way we can start from scratch with the foundation we've built here and keep everything very simple, modern, and user friendly. This would require a new repository I assume. I still want to keep everything we've built so far but there is so much going on and to the naked eye it is very overwhelming. I also don't understand the "A" and "B" sections and why those are necessary. I want this application to be as simple as possible to use and clean to look at without being overwhelming.

**What Claude produced:** An explanation of why sounds A and B existed (to compare two sounds) and a plan for a simpler app in the same repository: three tabs (Build, Voice, Morph), one sound at a time, and a "My sounds" shelf instead of A and B. Claude asked whether to keep the old version, whether the plan made sense, and whether to keep the gesture controls.

**Prompt 3:**
> Lets do it in the same repo, do the 3 tabs, but still keep the gesture controls because that is an important component of what we're building

**What Claude produced:** The app rebuilt as a new main page, with the previous version kept unchanged in a `classic/` folder. It has three tabs. Build has the pitch, harmonic bars drawn by hand (with marks showing a recording's harmonics), a mode for typing any frequencies, noise (white or pink) sent through the filter for the fricatives (no presets), and the gesture controls (touch pad, phone tilt, camera). Voice records, rebuilds the recording from its pitch and harmonics automatically, compares Original / Rebuilt / Switch, changes pitch and downloads. Morph shows saved sounds as dots, each rebuilt digitally; clicking a new position blends pitch and harmonics by distance (by harmonic number by default, or by vowel shape), and noise and filter are also on this tab. A built-in "How to" guide covers every assignment.

**Prompt 4:**
> what can we do to make the app look more modern, or have a glass like look? It feels very cartoonish now

**What Claude produced:** Two mock-ups of a glass look on the real app (light and dark), with the current look for comparison.

**Prompt 5:**
> both

**What Claude produced:** The glass look in both themes, following the device's light or dark setting: a soft blurred background in the palette's colours instead of the drawn dunes, frosted see-through panels with a thin bright edge, frosted selected buttons, and harmonic bars and spectrum lines drawn with soft gradients and a glow.

**Prompt 6:**
> Ok we have an issue, I accidentally deleted two of the default sounds and they aren't coming back when I refresh. Also am I just supposed to record the fricatives in the voice section too?

**What Claude produced:** A "Restore examples" button that appears whenever an example sound was deleted, and an Undo link after deleting any sound. Recording a sound with no clear pitch (like "shh") no longer switches off the noise and filter. Steps for recreating fricatives: record them in Voice, then shape noise with the filter in Build until it matches the recording's curve.

**How I tested it:**
Me: [e.g., merged the pull requests, tried the three tabs, recreated shh / fff / sss / jjj with noise and the filter, restored the examples.]
Claude's checks: ran each version in a headless browser with a fake microphone playing synthetic test sounds, at desktop and phone widths, in light and dark mode. A 330 Hz test vowel was rebuilt at exactly 330 Hz. "Fit to my recording" found resonances at 712, 1170 and 2600 Hz on a test vowel whose true values were 700, 1200 and 2600 Hz. Pressing on a dot in Morph gave 100% of that sound. Deleted examples came back with Restore examples, Undo restored a deleted sound, and recording a synthetic "shh" kept the noise and filter settings.

### Session 10: The sound map: drawing, my real voice, and the Rebuild tab (Nov 16, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> There are some additions we need to make to our app:
>
> I would like a 2d xy plane where I can record a sound and arbitrarily place a point for that sound. I want to be able to put points on different parts of the plane and have effective interpellation between the different sounds placed and recorded. I also want it to be able to have a full drawing feature where I can draw something such as a line and associate a recorded sound with it does that make sense?

**What Claude produced:** Three ways a line could hold a sound (A: the line is the sound's area; B: the line blends between two sounds; C: the line is a path to play) and a question about where it should live.

**Prompt 2:**
> lets upgrade morph and use A + C

**What Claude produced:** Morph upgraded into a sound map: sounds placed as points or drawn lines, a path that can be played, tools to move and erase, undo, and a sharp/smooth blend slider. The map is saved in the browser.

**Prompt 3:**
> The interface is too confusing for users to use. I need this to be super simple and straight forward, there should be one xy plane present, a drawing icon tool that I can click on to use an eraser icon to use do you know understand what I'm getting at? You are making things too complicated. This should be easy enough for a 10 yr old to use and understand

**What Claude produced:** A plan for one plane and a row of tool buttons, with two questions: simplify only Morph or the whole app, and whether to keep the path.

**Prompt 4:**
> I hate the emoji's thats so ugly, please use simple clean icons. Only simplify the morph page and keep play the path

**What Claude produced:** The Morph page reduced to one plane and six buttons with simple line icons and one-word labels (Listen, Record, Draw, Path, Play, Erase), and one plain hint under the plane. The other controls were removed from this page.

**Prompt 5:**
> I want it to use my actual voice under the recording, why are you using an artificially manufactured version of the audio I record?

**What Claude produced:** An explanation: the assignment asked for the vowels to be reconstructed from their fundamental and harmonics, which is why the sound was rebuilt with sine waves. Claude proposed playing the real recordings instead, pitch-shifted to meet between sounds, with a switch to keep the rebuilt version.

**Prompt 6:**
> yes please

**What Claude produced:** Morph now plays the real recordings. On a dot or line, the recording plays unchanged. In between, the recordings play together, each sped up or slowed down to reach the blended pitch, and mixed by distance. Recordings are saved in the browser so they survive a refresh, and Morph stopped picking up Build's noise and filter settings.

**Prompt 7:**
> Its still not quite where we cant it to be. First of all the audio is still artificial and preset? Even when I try to record other audios it only picks them up as the ah sound. I want it to be able to work on my pure voice audio only and be able to interpolate and then regenerate artificially in another tab

**What Claude produced:** Claude found that the real-voice update had not been merged yet, so the live site was still the rebuilt version, and that the made-up example vowels on the plane were being blended with my recordings. Morph now uses only my own recordings, and a new **Rebuild** tab plays the same map regenerated artificially from pitch and harmonics.

**Prompt 8:**
> ok plain, simple, basic:
> I start drawing, my audio gets records and is put in that respective area of the plane. If I draw a dot the audio stays as the date, if I draw a line the audio goes through that line or sine wave I draw. Basically the audio should not record unless I am drawing and the audio should only be associated with my voice. Does that make sense? Different audios on different parts of the plane get interpolated.

**What Claude produced:** A short restatement of the design and two questions: whether a line's recording runs from start to stop, and whether to keep the path.

**Prompt 9:**
> I meant from where it starts to where it stops yes and just make it as simple as possible, you tend to overcomplicate

**What Claude produced:** The Morph page with three buttons: **Draw** records only while I press and draw (a tap makes a dot; a drag makes a line with the recording laid along it from where I started to where I stopped), **Listen** plays a dot's recording or, on a line, the part recorded at that spot, with recordings mixing in between, and **Erase**.

**How I tested it:**
Me: [e.g., merged the pull requests, drew dots and lines while saying different vowels, listened along the lines and between them, tried the Rebuild tab.]
Claude's checks: in a headless browser with a fake microphone, Claude watched the audio players directly. My recording played at its original speed (rate 1.000) on its own dot, and Rebuild used no recordings at all. With two recordings (an "ah" found at 330 Hz and an "ee" found at 240 Hz), halfway between them both shifted to meet at 281 Hz, 50/50. On a drawn line, its start, middle and end played 0.00 s, 1.28 s and 2.67 s of its 2.79-second recording. Nothing was recorded unless Draw was pressed, and drawings and recordings survived a refresh.

### Session 11: Steering the map with my hand (Nov 16 to Nov 17, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> Ok we have one more thing we have to work on, this is the prompt I received from my mentor, please ask me questions to help you clairfiy:
>
> "3-Go from the 2d xy map to a map that uses sensors (the camera or the phone accelerometer), pick two dimensions of those sensors. For example the angles of two joints or two angles of the accelerometer. Try not to pick xy for the camera work. "

**What Claude produced:** Four questions: which sensor, which two angles, how sounds get placed, and where the feature should live.

**Prompt 2:**
> What if we did just our hand straight up and bending at the kuncles being a second angle?

**What Claude produced:** A definition of the two angles: the hand's tilt from straight up (left to right), and the bend at the knuckles from an open hand to a fist (up and down).

**Prompt 3:**
> Yes lets build!

**What Claude produced:** A Finger / Hand switch on the Morph page. In Hand mode the camera tracks one hand and a small preview shows the tracked joints and both angles. To add a sound, I hold a pose and press Record (or the space bar) and sing; holding still makes a dot and moving my hand makes a line. In Listen, the sound follows my hand.

**How I tested it:**
Me: [e.g., merged the pull request, switched to Hand, recorded sounds at different hand poses and listened by moving my hand.]
Claude's checks: the angle maths was tested with made-up hand shapes (straight up and open, leaning right 30°, leaning left 45°, a fist, half bent), and each landed where expected on the plane. The whole flow was tested by feeding hand positions directly into the app with a fake microphone: a dot recorded with the Record button, a line with the space bar, and listening on the dot played that recording unchanged. The live hand tracker could not be tested in Claude's sandbox (no internet access to it and no real hand); Claude confirmed the tracker file exists online.

**Follow-up questions in this session** (Nov 17; explanations, no code changes):
> what is the x and y axis is one pitch and the other frequency?

> so the hand motion it self doesnt record sound or it does?

**What Claude produced:** Explanations: neither axis is pitch or frequency; in Finger mode the axes are only positions, and in Hand mode they are the two hand angles. Pitch comes from the recordings placed on the plane. Moving the hand never records on its own: the voice is recorded only between Record and Stop, and the camera image is never saved.

**How I tested it:**
Me: [add anything you checked after these answers].

### Session 12: Axes on the plane, and how pitch works (Nov 23, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> can you make sure the 2d maps have an xy axis

**What Claude produced:** An x axis along the bottom and a y axis up the left of the plane (on Morph and Rebuild), with arrows, tick marks and values, and y increasing upward. In Finger mode both axes go from 0 to 100. In Hand mode x is hand tilt from −45° to +45° and y is knuckle bend from 0° (open hand) to 80° (fist), so an open hand now sits at the bottom and a fist at the top.

**How I tested it:**
Me: [e.g., merged the pull request and checked the axes in Finger and Hand mode.]
Claude's checks: clicks and drawings still landed exactly where placed with the new layout, recording and listening worked as before, and the axes fit at phone width and in dark mode.

**Follow-up questions in this session** (explanations, no code changes):
> How does work with pitch

**What Claude produced:** An explanation of pitch on the map: each recording's pitch is measured when it is made, and in between recordings the pitches are blended on a musical scale (for example, halfway between 330 Hz and 240 Hz is about 281 Hz). Morph reaches that pitch by playing each recording slightly faster or slower; Rebuild makes it with sine waves at that pitch and its multiples. Sounds with no pitch, like "shh", do not change the pitch.

**How I tested it:**
Me: [add anything you checked after this answer].

### Session 13: Planning the next steps (Dec 1, 2026)
**Chat:** "Frequency waveform synthesizer"

**Prompt 1:**
> what do the numbers on the axis even refer to? also I wan't on option to add my own recording to the plane but also the ultimate goal is for my hand gesture to create the sound do you understand where I am coming from? So a feature where I can record and associate a sound with my recording and then a feature where based on tilt and angle of my hand we associate those with sounds and can create a sound through that

**Prompt 2:**
> ok the next thing we need to go into actually is sound from facial movement lets discuss this

**What Claude produced:** No code changes. An explanation of the axis numbers (positions in Finger mode, angles in degrees in Hand mode), and a proposal to rebuild the Morph page around two steps: Teach (hold a hand pose and record, or attach a recording I already have) and Play (move my hand to create the sound), with two questions. For facial movement, three ideas: the face steering the map like the hand, the mouth shape setting the vowel live (jaw open and lip rounding) with eyebrows setting pitch, or the face as a simple instrument controller, with questions about my mentor's prompt and where it should live.

**How I tested it:**
Me: [e.g., read the proposals and chose what to build next.]

---

## Part 2: Written report

**Chat:** [Capstone Log] (Nov 4–6, 2026)

| Report part | What AI did | What I did |
|---|---|---|
| Abstract | Fixed spelling and grammar, corrected the order of the history (gesture before speech), and suggested adding a sentence on what I built and toning down "revolutionize." | Wrote the original abstract and chose which suggestions to accept. |
| Introduction paragraph | Revised the wording and checked that it was accurate. | Drafted my description of the project. |
| Literature review | Found and checked sources with web search, and edited the paragraphs. | Chose and removed sources, opened every link to confirm it, and drafted the text. |
| Data description | Drafted a description of the app's data. | Rewrote it in my own words and added what I recorded. |
| Fourier transform paragraph |[Edited it.] | Drafted it.|
| LaTeX | Converted the text into the DSC 180 Overleaf template and wrote the BibTeX references. | Pasted it into Overleaf, compiled it and fixed errors. |

